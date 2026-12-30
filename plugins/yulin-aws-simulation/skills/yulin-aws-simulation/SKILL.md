---
name: yulin-aws-simulation
description: Test AWS code with the @kensio/yulin in-process AWS simulator. Points to the current Yulin docs, and covers sharing one simulation across a suite, deploying CDK-synthesized templates, intercepting SDK clients, running real Lambda handlers, sending HTTP requests, controlling time and handling unsupported features. Use when writing or reviewing tests that touch AWS, replacing SDK stubs, testing CDK stacks, simplifying Yulin test setup, or diagnosing something Yulin skips or refuses.
license: Apache-2.0
metadata:
  version: "1.18.1"
---

# Testing with Yulin

[Yulin](https://yulinsim.dev/) (`@kensio/yulin`) simulates AWS in process, in memory, with no
network and no AWS account. This skill covers how to use it well. It applies
`isolated-testing-style`, the general argument for simulation over stubs, to AWS.

## Read the docs first

Yulin changes often. Take API details, supported features and limits from its docs, and trust them
over this skill or memory. Every docs page is also served as plain markdown.

- [yulinsim.dev/llms.txt](https://yulinsim.dev/llms.txt) indexes every page. Start here.
- Service pages follow one pattern, such as
  [services/apigatewayv2/llms.txt](https://yulinsim.dev/services/apigatewayv2/llms.txt).
- The guides most tests need are [testing](https://yulinsim.dev/testing/llms.txt),
  [sdk](https://yulinsim.dev/sdk/llms.txt), [serve](https://yulinsim.dev/serve/llms.txt) and
  [time](https://yulinsim.dev/time/llms.txt).

Service pages are long. Download one and search it for the operation or property in hand. Its
Limitations section settles whether something is supported.

Offline, read `node_modules/@kensio/yulin/llms.txt`. It indexes the same pages under `docs/` in the
package, and they describe the installed version. Check there too when the online docs describe
something the installed version lacks. The type declarations in `dist/` settle any remaining
question.

## Use Yulin directly

The most common mistake is building something on top of Yulin. It looks like a `TestAwsEnvironment`
class, a `setupSimulatedAws()` helper returning six things, or a factory per service. `new SimAws()`
and `new SimSdk()` are plain constructors with no network and nothing to await, and service
accessors take the same Command objects the SDK does. One small setup module that returns the
simulation objects is enough.

## Share one simulation across the suite

Treat Yulin as suite infrastructure, like an AWS account that outlives each test. Create one
`SimAws`, deploy the application once and intercept the SDK clients once. A `beforeEach` or per-file
`beforeAll` that deploys again repeats that work for no gain.

The simulation lives in one process. In Vitest, give the Yulin tests a project with
`fileParallelism: false` and `isolate: false`, and load the environment through `setupFiles`.

```typescript
// test/yulin-environment.ts, imported by the setup file and by tests.
const shared = globalThis as typeof globalThis & { yulin?: ReturnType<typeof startYulin> };

export const yulin = await (shared.yulin ??= startYulin());

async function startYulin() {
  const simSdk = new SimSdk();
  simSdk.intercept(DynamoDBClient);
  simSdk.intercept(S3Client);

  const stacks = await simSdk.simAws.cloudFormation().deployCdkOut({
    directoryPath: "cdk.out",
    stackNames: ["SiteStack"],
  });

  return { simAws: simSdk.simAws, simSdk, stacks };
}
```

- Vitest runs a setup file again before every test file. Keep the one-time work in an imported
  module, as above.
- `globalSetup` runs outside the test workers and cannot share a live `SimAws` with them.
- Give each test random names and identifiers, and read back by those identifiers. Never assume a
  service starts empty, and never clear shared state between tests.

### Isolate the tests that change the environment

Random names cannot isolate a change to something every test shares. Give a test its own `SimAws`,
deployment and interception, in a separate Vitest project or file pattern, when it does any of
these:

- Moves, freezes or resumes the simulated clock.
- Changes shared infrastructure, such as disabling an event source mapping.
- Needs an empty account.

## Deploy the real synthesized templates

Describe the infrastructure once in CDK, and deploy what `cdk synth` wrote in tests and local dev as
well as in production. A hand-written template only tests itself.

- `deployCdkOut` deploys a whole cloud assembly or the stacks it is given, each into its own region.
  `deployTemplateFile` deploys one template.
- Pass Yulin the file path. A wrapper that reads the JSON and calls `deployTemplate` loses the
  assets manifest beside the file, and staged CDK assets then fail to resolve.
- Use the `transform` option for what a simulation cannot resolve, such as an ARN carrying a real
  account. Use `watch` in a dev server to apply each new synth in place.
- A failed `cdk synth` leaves the previous template in `cdk.out`, and the tests go on passing
  against it. Check that the JSON changed before drawing conclusions from a construct change.
- Read generated names back from `stack.output(...)` or a service accessor. They are stable between
  runs, which makes it tempting to hard-code them.

When a template pins an identifier it does not create, `registerHostedZone`, `registerCertificate`
and `registerUserPool` stand a resource up under that identifier. Keep these for resources the app
only looks up. If a stack in the same app creates the resource, deploy that stack. A registered copy
takes its configuration from the test, and it can drift from the template.

### Check what the deployment left out

Deployment is best effort. Yulin skips a resource type it does not simulate and leaves out many
properties it cannot act on, and the stack still deploys. Read `stack.skippedResources` and
`stack.ignoredProperties` before trusting a test that depends on a particular setting.

Other gaps fail the resource or throw. When a template hits several, find them all in one pass by
stripping each one in a throwaway `transform` until the stack deploys.

## Intercept real SDK clients

`simSdk.intercept(S3Client)` makes every instance of the class answer from the simulation, including
clients the application creates later. The simulator checks names, signatures and permissions that a
hand-written stub of `send` accepts without question.

- A class can only be intercepted once at a time. A second attempt throws
  `SimSdkAlreadyInterceptedError`.
- Intercept the client the code sends through. For DynamoDB documents, that is the
  `DynamoDBDocumentClient` object.
- The client's configured region selects the simulated region. A resource that seems to be missing
  is often in another one.
- Helpers that bypass `send`, such as `getSignedUrl`, bypass interception.
- Restore interceptions with `using` or `restoreAll()` in short-lived simulations. A suite-wide one
  stays until the worker exits.

### Match service errors by name

```typescript
if (error instanceof Error && error.name === "ResourceNotFoundException") { ... }
```

Yulin's errors carry the real service names and `$metadata`, but their classes are separate from the
SDK's exception classes. Fix an `instanceof` check in the production code. It also breaks there when
two copies of an SDK package are loaded.

## Assert on state

After exercising the code, ask the service what happened:

```typescript
const object = await simAws.s3().getObject({ input: { Bucket: bucket, Key: key } });
```

A state assertion survives a rewrite of the code under test, where a call count does not. Accessors
take a plain `{ input }` as well as a Command, which saves adding an SDK package only for tests.
`simAws.region(name)` carries some of the services, and `simAws.region(name).account()` carries all
of them.

Some work settles in the background. Call `await simAws.backgroundTasksComplete()` before asserting
on asynchronous delivery, or before changing a resource that was just created.

## Send HTTP requests in process

`SimAwsHttp` from `@kensio/yulin/serve` sends a request into the simulation with no port and no
server. One request covers the DNS records, the distribution or API, its authorization and the
handler together.

```typescript
const http = new SimAwsHttp({ simAws });
const response = await http.fetch("https://www.example.test/docs/x", { redirect: "manual" });
```

It also connects clients to simulated API Gateway WebSocket APIs with `connectWebSocket` (in
releases after 1.28.0). Use `serveSimAws` when the caller is outside the process, such as a browser
or the AWS CLI.

## Run handlers as simulated Lambda functions

Bind the real handler when deploying, then invoke it through the simulation:

```typescript
await simAws.cloudFormation().deployTemplateFile({
  templatePath: "cdk.out/ApiStack.template.json",
  bindings: [{ logicalId: "UploadFunction", handler: uploadHandler }],
});

await simAws.lambda().invoke(new InvokeCommand({ FunctionName, Payload }));
```

- The invocation is what applies the execution role, the declared environment variables, simulated
  time and simulated outbound HTTP. Calling the handler directly skips all of them.
- To check that a suite covers the policy, remove an action from the role in CDK and synthesize
  again. Tests that invoke the function should fail with an access denied error.
- A bound handler still runs in the test process, and breakpoints work. Its module scope runs at
  import, before any invocation, and reads the host's `process.env` and `Date`. Read them inside the
  handler, or bind `lambdaHandlerModule(() => import("./upload.js"))` from `@kensio/yulin/lambda` to
  import the module at cold start.
- Avoid wiring the application's object graph a second time in tests to inject recorders. State
  reads back from the services, and handler output is in the `/aws/lambda/<name>` log group.
- Deploy without a binding only when the test is about the bundle itself.

## Control time deliberately

Each `SimAws` has its own clock. In an isolated test, start it at a fixed time and advance it:

```typescript
const simAws = new SimAws({ clock: new SimFixedClock(new Date("2026-07-26T09:00:00.000Z")) });

await simAws.clock().advanceBy({ minutes: 20 });
```

Advancing runs the schedules, expiries and retries that fall due, and waits for them to settle.
Scheduled rules fire only when a test moves the clock. Outside a simulated Lambda invocation,
application code still reads the system clock.

## Raise gaps upstream

Report gaps on [the Yulin repository](https://github.com/KensioSoftware/yulin/issues). A local
workaround has to be maintained in every project that hits the same gap. If one is needed meanwhile,
name the issue in a comment and recheck it on each upgrade.

False passes matter most. A simulator that answers 200 where AWS answers 403 turns a failing test
into a production incident. Report what AWS does and what Yulin did, with the template or request
that shows it.
