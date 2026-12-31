---
name: blood-gemini
description: Call Gemini models from Blood programs with the `interactions` package (Gemini Interactions API). Use when a `.blood` file uses `interactions.Client`, or when a Blood project needs text generation, streaming, function calling, structured output, image or document input, Google Search grounding, or background runs with Gemini.
---

# Blood Gemini

`interactions` is a Blood client for the [Gemini Interactions API](https://ai.google.dev/gemini-api/docs/interactions). Source: https://github.com/rakyll/blood-gemini.

## Rules

- Use only `interactions`. It has no `generateContent`, chat session, embeddings or file upload calls, so do not invent them.
- Leave `model` unset. Requests then go to `gemini-4-neon`. Set another model only if the user names one.
- Read the key with `interactions.Client.from_env()`, which uses `GEMINI_API_KEY`. Never write a key into code or print it.
- Check a name before you use it: `blood show interactions.Request`, `blood map --sig 'interactions.*'`.
- Finish with `blood check`, `blood lint` and `blood test`.

## Set up

Needs Blood 0.0.28. Put this in `package.blood`, or add its `deps` and `grants` to an existing one. In a workspace, `grants` and `toolchain` go in `workspace.blood`. Every entry is required, so do not trim the `caps`.

```blood
Package {
    name: "app"
    entry: "app.main"
    toolchain: "0.0.28"
    deps: [
        Dep { name: "interactions", source: .Git { url: "https://github.com/rakyll/blood-gemini.git", branch: "main", path: "interactions" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Then write `main.blood`, and run `blood pkg lock` and `blood run`:

```blood
namespace app

pub fn main() fails { interactions.Error, std.sys.IoError } {
    provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host } {
        let client = interactions.Client.from_env()?
        let reply = client.create(interactions.Request.text("Name one moon of Saturn."))?
        std.sys.Stdio.write_out("${reply.text()}\n")?
    }
}
```

Only `main` provides those three layers. A function that makes calls takes `client: interactions.Client` and declares `needs { http.Client } fails { interactions.Error }`; `client.wait` also needs `std.tasks.Tasks`.

## Requests

`Request.text(text)` is enough for a plain question. To set more, spread it:

```blood
let reply = client.create(interactions.Request {
    system_instruction: "Answer in one sentence.",
    generation_config: .Some(interactions.GenerationConfig { thinking_level: .Some(.Low) }),
    ..interactions.Request.text("Why is the sky blue?")
})?
```

`input` is `.Text(str)`, `.Content(Vec<Content>)` for one message with several parts, or `.Steps(Vec<Step>)` for function results or a whole history. Inline media:

```blood
let reply = client.create(interactions.Request {
    input: .Content([interactions.Content.text("What is in this picture?"), interactions.Content.image(png, "image/png")]),
})?
```

Read a reply with `reply.text()`, `reply.function_calls()`, `reply.media()` (then `part.to_bytes()`) or `reply.decode<T>()`. Check `reply.status` when a partial answer matters: `.Incomplete` means the reply stopped early, such as at the token limit.

## Follow-ups

Continue a stored interaction by its id:

```blood
let second = client.create(interactions.Request {
    previous_interaction_id: first.id.clone(),
    ..interactions.Request.text("Who discovered it?")
})?
```

The API does not carry over `tools`, `system_instruction` or `generation_config`, so send them again with every request.

Google stores interactions by default. To avoid that, set `store: .Some(false)` and send the history yourself. The reply then has no `id`, so `previous_interaction_id`, `get` and `delete` cannot be used. Send every step back unchanged, thoughts and their signatures included:

```blood
let history: Vec<interactions.Step> = [interactions.Step.user("Name one moon of Saturn.")]
let first = client.create(interactions.Request { input: .Steps(history.clone()), store: .Some(false) })?
for step in first.steps { history.push(step.clone()) }
history.push(interactions.Step.user("Who discovered it?"))
let second = client.create(interactions.Request { input: .Steps(history), store: .Some(false) })?
```

## Streaming

A `Stream` is linear: close it with `defer` right after opening it. `Collector` rebuilds the full `Interaction`, because the `.Completed` event has the usage but not the steps.

```blood
let events = client.stream(interactions.Request.text("Tell me a short story."))?
defer interactions.Stream.close(move events)
let all = interactions.Collector.new()
while events.next()? is .Some(event) {
    if event is .StepDelta { delta: .Text(text), .. } { std.sys.Stdio.write_out(text)? }
    all.push(event)
}
let reply = all.finish()?
```

## Functions

Describe the arguments with a struct, and loop while the status is `.RequiresAction`. Answer every call, send the results with `previous_interaction_id`, and send `tools` again:

```blood
@derive(std.Json, std.JsonSchema)
struct WeatherArgs { city: str }

fn answer(call: interactions.FunctionCall) -> interactions.Step fails { interactions.Error } {
    if call.name != "get_weather" { return interactions.Step.function_error(call, "no such function") }
    let args = call.decode<WeatherArgs>() catch { err => return interactions.Step.function_error(call, err.format()) }
    interactions.Step.function_result(call, "18 degrees in ${args.city}")?
}

fn ask(client: interactions.Client, question: str) -> str needs { http.Client } fails { interactions.Error } {
    let tools: Vec<interactions.Tool> = [interactions.Tool.function<WeatherArgs>("get_weather", "The current weather in a city.")]
    let interaction = client.create(interactions.Request { tools: tools.clone(), ..interactions.Request.text(question) })?
    while interaction.status == .RequiresAction {
        let results: Vec<interactions.Step> = []
        for call in interaction.function_calls() { results.push(answer(call)?) }
        interaction = client.create(interactions.Request {
            input: .Steps(results),
            previous_interaction_id: interaction.id.clone(),
            tools: tools.clone(),
        })?
    }
    interaction.text()
}
```

`function_result` takes any type that derives `std.Json`. Google runs the built-in tools itself, so they need no loop: `Tool.google_search()`, `.CodeExecution`, `.UrlContext`.

## Structured output

```blood
@derive(std.Json, std.JsonSchema)
struct Recipe { name: str, minutes: u32, ingredients: Vec<str> }

fn recipe(client: interactions.Client, dish: str) -> Recipe needs { http.Client } fails { interactions.Error, std.json.Bad } {
    client.create(interactions.Request {
        response_format: [interactions.ResponseFormat.json<Recipe>()],
        ..interactions.Request.text("A simple recipe for $dish.")
    })?.decode<Recipe>()?
}
```

## Background runs

Set `background: .Some(true)` for long work. `create` then returns at once with the status `.InProgress`:

```blood
let started = client.create(interactions.Request { background: .Some(true), ..interactions.Request.text("Compare three sorting algorithms.") })?
let reply = client.wait(started.id, std.time.seconds(5))?
```

`wait` has no time limit of its own; use `std.tasks.with_timeout`. `client.cancel(id)` stops a run and `client.delete(id)` removes a stored interaction. If the stream of a background run drops, save `events.last_event_id()` and continue with `client.resume(id, last_event_id)`.

## Errors

Every call fails with `interactions.Error`. An error that leaves `main` prints only its type, so show it yourself while debugging: `"$err"` has the message.

Nothing is retried for you. `err.is_retryable()` is true for rate limits, server errors and dropped connections, but a repeated `create` can run, and bill, twice.

Match unions with a `_` arm. Steps, events, content and statuses that this version does not know arrive as `.Other`.

## Tests

Stub HTTP, so that tests need no key or network:

```blood
test "asks Gemini" {
    provide { http.Client.Stub(.empty()) } {
        http.ClientStubCtrl.on_post("/v1beta/interactions", 200, r#"{"id":"a","status":"completed","steps":[{"type":"model_output","content":[{"type":"text","text":"Titan"}]}]}"#)
        let client = interactions.Client.new("test-key")
        assert client.create(interactions.Request.text("Name a moon."))?.text() == "Titan"
        assert http.ClientStubCtrl.request_count() == 1
    }
}
```

## More

Whole programs are in the repo's [`examples`](https://github.com/rakyll/blood-gemini/tree/main/examples) folder.
