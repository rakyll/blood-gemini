<div align="center">

<img src="logo.svg" alt="" width="120">

# Blood Gemini

Gemini models for [Blood](https://github.com/anomalyco/blood) programs. Not an official Google project yet.

</div>

```blood
let client = interactions.Client.from_env()?
let reply = client.create(interactions.Request.text("Name one moon of Saturn."))?
std.sys.Stdio.write_out("${reply.text()}\n")?
```

Run the examples with your key in `GEMINI_API_KEY`:

```sh
blood run examples.hello.main        # a question and a follow-up
blood run examples.stream.main       # text and thoughts as they arrive
blood run examples.tools.main        # the model calls a Blood function
blood run examples.structured.main   # the answer as a Blood struct
blood run examples.antigravity.main  # an agent works in a sandbox
blood run examples.tour.main         # every call and feature, one by one
```

## Use it in your project

You need Blood 0.0.28. Save this as `package.blood`:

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

Copy [`examples/hello.blood`](examples/hello.blood) to `main.blood`, change its namespace to `app`, and run it:

```sh
blood pkg lock
blood run
```

## Calls

| Call | What it does |
|---|---|
| `client.create(request)` | Runs a request and returns the `Interaction` |
| `client.stream(request)` | Runs a request and returns its events as they happen |
| `client.get(id)` | Fetches a stored interaction |
| `client.wait(id, interval)` | Polls a background interaction until it stops |
| `client.resume(id, last_event_id)` | Streams a stored interaction again, from an event on |
| `client.cancel(id)` | Stops a background interaction |
| `client.delete(id)` | Deletes a stored interaction |

**Models.** Requests go to `gemini-4-neon` unless you set `model` or `agent`.

**Interactions.** Set `previous_interaction_id` to continue a stored interaction. Send `tools`, `system_instruction` and `generation_config` again each time, because the API does not carry them over. To keep nothing on Google's side, set `store: .Some(false)` and send all earlier `steps` back as `input: .Steps(..)`.

**Streaming.** Close a stream when you are done. A `Collector` turns its events back into an `Interaction`:

```blood
let events = client.stream(request)?
defer interactions.Stream.close(move events)
let all = interactions.Collector.new()
while events.next()? is .Some(event) {
    if event is .StepDelta { delta: .Text(text), .. } { std.sys.Stdio.write_out(text)? }
    all.push(event)
}
let reply = all.finish()?
```

**Functions.** `Tool.function<Args>(name, description)` makes the schema from a struct. When the status is `.RequiresAction`, answer each of `reply.function_calls()` with a `Step.function_result`. [`examples/tools.blood`](examples/tools.blood) has the whole loop.

**Agents.** Set `agent` instead of `model` to run an agent such as [Antigravity](https://ai.google.dev/gemini-api/docs/antigravity-agent), which runs code and edits files in a sandbox that Google hosts. [`examples/antigravity.blood`](examples/antigravity.blood) gives it two tasks, with a token limit on each.

**Errors.** Every call fails with `interactions.Error`. `err.is_retryable()` says whether trying again might help. Nothing is retried for you, since a repeated `create` can run, and bill, twice.

**New API features.** Unknown steps, content, tools, events and statuses decode as `.Other` with the original JSON, and you can send `.Other` too. Unknown fields of known types are dropped.

## Agent skill

[`skills/blood-gemini`](skills/blood-gemini/SKILL.md) teaches coding agents to use this client. Copy the folder to where your agent looks for skills, such as `.agents/skills/` (Antigravity) or `.claude/skills/` (Claude Code) in your project.

## Authentication

Create a key in [Google AI Studio](https://aistudio.google.com/apikey) and set it:

```sh
export GEMINI_API_KEY="your-key"
```

`interactions.Client.from_env()` reads it. To pass a key in code, use `interactions.Client.new(key)`.
