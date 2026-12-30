# @kensio/yulin-aws-simulation

An agent skill for testing AWS code with [Yulin](https://yulinsim.dev/) (`@kensio/yulin`), an AWS
simulator that runs in process, in memory, with no network and no AWS account.

Yulin's own docs are the authority on its API. This skill is the usage guidance missing from the
API: what to reach for, what to avoid, and what to do when the simulator refuses something.

## Install

Into any agent that reads `SKILL.md`:

```bash
npx @kensio/skills add yulin-aws-simulation
```

That copies the skill directory into `.agents/skills/`, where Codex, Cursor, Copilot, Gemini CLI and
the other implementations of the specification look for one. Pass `--agent claude` for
`.claude/skills/`, `--agent copilot` for `.github/skills/`, and `--user` to install it for every
project at once.

Claude Code also takes it as a plugin:

```bash
claude plugin marketplace add KensioSoftware/kensio.ai
claude plugin install yulin-aws-simulation@kensio
```

Or pin it in a repository as a dependency:

```bash
npm install @kensio/yulin-aws-simulation
```

Every skill is also published as a zip on each
[release](https://github.com/KensioSoftware/kensio.ai/releases), for a machine with no npm reach.
Unzip it into `.agents/skills/` and it is installed.

## What it covers

The skill sends agents to [Yulin's online docs](https://yulinsim.dev/llms.txt) for API details, with
the docs inside the installed package as the offline fallback. The skill itself covers the practices
that hold across services:

- Sharing one simulation, one deployment and one SDK interception layer across the test suite, and
  isolating the tests that move the clock or change shared infrastructure.
- Deploying the templates `cdk synth` wrote, and checking what the deployment skipped.
- Intercepting real SDK clients, and matching service errors by `name`.
- Asserting on the state the simulated services hold.
- Sending HTTP requests into the simulation with no server.
- Running handlers as simulated Lambda functions, under their own execution role and environment.
- Controlling simulated time.
- Reporting gaps upstream. A false pass matters most, because it hides a production failure.

## Related skills

- [`isolated-testing-style`](https://github.com/KensioSoftware/kensio.ai/tree/main/plugins/isolated-testing-style)
  is the general argument this skill applies to AWS.
- [`part-factory-test-data`](https://github.com/KensioSoftware/kensio.ai/tree/main/plugins/part-factory-test-data)
  builds the objects those tests are made of.

Part of [kensio.ai](https://github.com/KensioSoftware/kensio.ai). Licensed under the Apache License
2.0. See the [LICENSE](https://github.com/KensioSoftware/kensio.ai/blob/main/LICENSE) in the
repository root.
