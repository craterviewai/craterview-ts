# craterview

TypeScript client for the [CraterView.ai](https://craterview.ai) image enhancement and
restoration API.

New to it? The [guide to the clients](https://craterview.ai/guides/clients#typescript) walks
through a first job and two tools in a row. This README is the reference.

```bash
npm install craterview
```

**The package ships TypeScript source.** `index.ts` is what npm installs — there is no build
step and no compiled JavaScript in the tarball — so it needs a toolchain that compiles
TypeScript inside `node_modules`. Two that do, and are tested against the published package:

```bash
npx tsx main.ts                  # run a script directly

npx esbuild main.js --bundle --platform=node --format=esm --outfile=main.bundle.mjs
node main.bundle.mjs             # or bundle first, for plain JavaScript projects
```

A front-end bundler works the same way, provided its TypeScript step is not configured to
skip `node_modules`. **Node on its own cannot import it**, type stripping included: Node
strips types only from your own files and refuses any `.ts` file under `node_modules`.

The code itself needs Node 18 or newer, or any modern browser. **One runtime dependency**,
[`image-size`](https://www.npmjs.com/package/image-size), pure JavaScript that runs in
both: it reads an image's dimensions from its header — nothing is decoded — so `upload()`
can tell the API how big your file is and `etaSeconds` is estimated for that file rather
than for a typical one. `fetch`, `Blob` and `crypto.getRandomValues` are standard in both.

## What it does

Each model has its own page on the site:

- [AI photo enhancer and upscaler](https://craterview.ai/features/enhance): `cv-enhance-v3`
  enlarges a photo and rebuilds its fine detail at the new size.
- [AI photo denoiser for grainy, low-light shots](https://craterview.ai/features/denoise):
  `cv-denoise-v1` takes out the grain and keeps the colours, light and detail.
- [AI photo restoration for old, damaged prints](https://craterview.ai/features/restore):
  `cv-restore-v1` removes tears, creases, scratches and dust and corrects faded colour.
- [AI face enhancer for group photos](https://craterview.ai/features/small-faces):
  `cv-faces-v1` redraws faces too small or blurred to look natural.
- [AI headshot generator from a snapshot](https://craterview.ai/features/headshot):
  `cv-headshot-v1` turns a photo of a person into a professional headshot.
- [AI image detector](https://craterview.ai/features/real-or-ai): `cv-real-check-v2`
  estimates whether an image was made by a generative model.
- [Check whether an image was made with CraterView.ai](https://craterview.ai/features/mark-check):
  `cv-mark-check-v1` reads the marks on every image CraterView.ai makes or changes.
- [AI content moderation for images](https://craterview.ai/features/content-moderation):
  `cv-content-check-v1` screens an image against the content policy.
- [Convert a TIFF or HEIC photo to PNG](https://craterview.ai/features/convert-to-png):
  `cv-convert-v1` returns the photo as a PNG every browser shows, with the picture unchanged.

[All features](https://craterview.ai/features) are on one page. What each model costs, its
limits and its parameters are in the catalogue: `cv.models()`.

## Quickstart

```ts
import { CraterView } from "craterview";

const cv = new CraterView({ apiKey: "cv_..." });
const job = await cv.run(file, { scale: 4 });
const blob = await job.blob();
```

`run()` collapses the upload → submit → poll sequence into one call. That sequence is the
API's shape rather than an accident, but it is not something every caller should have to
reimplement.

Build against `echo` first. It costs no credits, needs no GPU and returns a real result — a
plain upscale — so the request, the parameters and the response are the ones a paid model
gives, and your integration needs no change when you switch. When you are ready, swap the
model id for the one you want.

```ts
const job = await cv.run(file, {
  // echo is free, for building against. Swap in a paid model when you are ready —
  // cv-enhance-v3 to enlarge, cv-restore-v1 to repair, cv-headshot-v1 for portraits.
  model: "echo",
  scale: 2, wait: 30,
});
const blob = await job.blob();
```

A parameter one model publishes is not necessarily one another accepts — `cv.models()` says which — and
a value a model does not publish is refused at submit rather than ignored.

## An API key

Keys begin with `cv_` and are issued from your dashboard.

```ts
const cv = new CraterView({ apiKey: process.env.CV_API_KEY });
```

A key carries your whole allowance and does not expire. **Do not ship one to a browser** —
it is extractable from anything you send there. Call the API from your server and give the
browser a session instead.

## The one call

```ts
const job = await cv.run(image, {          // Blob | ArrayBuffer | Uint8Array
  model: "cv-enhance-v3",                   // default
  wait: 30,                                // seconds to hold the connection open
  timeoutMs: 600_000,                      // total before giving up
  scale: 4,                                // model parameters pass straight through
});
```

It waits server-side first, so a job that finishes quickly costs a single round trip, then
falls back to polling for anything slower. A job that fails throws `JobFailed`.

Past `timeoutMs` only the waiting stops. The job carries on and is charged only if it
succeeds; the `CraterViewError` thrown carries its `.jobId`, and `cv.waitFor(error.jobId)`
collects it. Calling `run()` again would start, and bill, a second job.

Which parameters a model accepts is published by the API rather than hard-coded here — see
`cv.models()`.

## The explicit path

Useful when you want to hold the key, submit later, or fan out.

```ts
const inputKey = await cv.upload(file);                        // → "inputs/..."
let job = await cv.submit(inputKey, { scale: 4 });
job = await cv.waitFor(job, 600_000);
const blob = await job.blob();
```

Image bytes never pass through the API. `upload()` PUTs them straight to object storage on
a presigned URL and `blob()` GETs the result the same way; the API moves keys, not pixels.

## Sending a result on

To run another model on a result, give `run()` the finished job, or make its upload with
`uploadFromJob()`:

```ts
const enhanced = await cv.run(file, { scale: 2 });
const faces = await cv.run(enhanced, { model: "cv-faces-v1" });

const inputKey = await cv.uploadFromJob(enhanced);             // the same, step by step
```

The result is copied inside storage, never downloaded. A model that marks its result works from
it as it was before CraterView.ai's marks, so the new result carries one mark, and its Content
Credential names the earlier result as what it came from. A result downloaded and uploaded again
is marked over its marks.

## Retries are yours to write

**Outside `run()` and `waitFor()`, this client does not retry.** `run()` sends its submission
once more, under one idempotency key, when the first got no answer or a failure on the
platform's side, and `waitFor()` reads on through the same until its timeout; neither can make a
second job. Every other call is sent once. That is deliberate: only the caller knows where one
logical request ends and the next begins, and a retry the client invented would be a second
job you are billed for.

What it gives you instead is a key generator. Make one key per *logical request* and reuse
it for every attempt at that request:

```ts
import { newIdempotencyKey, CraterViewError } from "craterview";

const key = newIdempotencyKey();           // once, before the first attempt
let job;
for (let attempt = 0; attempt < 3; attempt++) {
  try {
    job = await cv.submit(inputKey, { idempotencyKey: key, scale: 4 });
    break;
  } catch (e) {
    if (e instanceof CraterViewError) throw e;   // the server answered; do not retry
    continue;                                    // same key, so at most one job is created
  }
}
```

Generating a fresh key per attempt defeats the point entirely — the server has nothing to
match against and every attempt starts its own job. Reusing a key with a *different* body
is rejected with 409 rather than quietly handing back the earlier result. Claims are kept
for as long as the job's record is, which is not deleted; the same key always returns
the same job.

## Errors

Every answer the API or storage gives that is not a success is thrown as a
`CraterViewError`. `.status` carries the HTTP status where there was one, `.code` the API's stable name for a refusal — branch on it, not on the message — and `.traceId` the
API's `X-Trace-Id` for a request it answered and refused — the id to quote when you ask us
about it. `.jobId` names the job an error is about, where there is one. A request that got
no answer at all, or one cut off on the way, throws the runtime's own error from `fetch`,
which is how the retry loop above tells the two apart.

| Class | Meaning |
|---|---|
| `RateLimited` | 429 — one of five limits, and `.code` says which: `rate_limited` (the account's request rate), `too_many_uploads`, `too_many_keys`, `too_many_jobs` or `queue_full`. `.retryAfter` is seconds to wait: until the window rolls over for the two per-minute limits, until a new key can be made for the hourly one, or an interval to poll on for the other two. |
| `JobFailed` | The job ran and did not succeed. `.message` says what you can do about it; `.errorCode` is the half to branch on; `.jobId` is the job. |
| `InvalidSignature` | A webhook delivery did not verify. Do not act on its body. |
| `CraterViewError` | Everything else, including 4xx and 5xx from the API, and storage refusing an upload or a download. |

These subclass `Error` under an ES2020 target so `instanceof` works. Compiling this package
down to ES5 silently breaks that, and `catch (e) { if (e instanceof RateLimited) }` — the
exact code you write to handle a 429 — would never match.

## `Job`

Every field the API publishes on a job is exposed here.

| | |
|---|---|
| `id`, `model`, `status` | `status` is one of `queued`, `running`, `succeeded`, `failed` |
| `createdAt` | `Date`, or `null` |
| `succeeded`, `done` | `done` covers both terminal states |
| `error` | Set when the job failed. Safe to show a user |
| `errorCode` | The same fact, as a stable identifier. Branch on this, show the other |
| `credits` | **What you were billed.** Nothing past your balance is collected |
| `etaSeconds` | Seconds until the job is expected to finish, recomputed on every read — it counts down while the job runs. Absent once the job has settled. Estimated for your image's size when `upload()` could read it (or when you pass `inputMegapixels` to `submit()`), for a typical image otherwise |
| `community` | True when the job is on the community queue, which runs on shared, free capacity and can wait longer at busy times |
| `outputUrl`, `downloadUrl` | The result, presigned. One to display, one to save. Null on a job from `jobs()`: read it with `job(id)` |
| `thumbnailUrl` | A small JPEG of the job's picture, for listings — the result, or what the model worked from when it produced no file. Null when none was drawn, and on a job from `jobs()` unless asked with `includeThumbnails: true` |
| `inputUrl` | The picture the model worked from — the region, where you named one. Null on a job from `jobs()` |
| `contentType` | The result's media type |
| `outputBytes` | The result's size in bytes |
| `outputWidth`, `outputHeight` | The result's size in pixels |
| `blob()`, `arrayBuffer()` | Download the result |

`result` is the whole of what the job produced, and the rows above it that describe the
result's file are getters onto `result.output` rather than separate fields — the API states
those links once. A model with no file to hand back returns its answer in `result` and leaves
every one of them null; the fields it answers with are its `result_schema` in `cv.models()`.

`credits` is the only figure about cost the API states, and each model publishes its price in
`cv.models()` — `credits_per_image`, and `credit_steps` where a smaller image costs less — so
an invoice reconciles against `credits` alone. For how long a job took, subtract
`createdAt` from `finishedAt` — that is the wait you had, queue included.

**Uploads declare their size.** `upload()` and `run()` take the length from the `Blob`
they are about to send and declare it; the API signs it into the presigned URL, so storage
accepts exactly that length and nothing else. You do not pass it — it is read off the data
in hand, which is what makes it impossible to get wrong.

**Running out of credit does not stop you.** A job at a balance of zero is accepted. Without a
subscription, or once a limited subscription's monthly allowance is spent, it runs free on the
community queue: same models, smaller size limits on some of them, longer waits
at busy times. It comes back with `community` set, and `usage()` reports the same flag for your
next job before you send it. There
is no payment error to handle: credit or a subscription moves work onto paid compute that scales
with demand.
`etaSeconds` covers the whole wait, queue time included, so a community job simply reports
a longer one.

`outputUrl` and `downloadUrl` are the same object signed two ways; the content disposition
is signed in, so the second cannot be derived from the first. Both expire, so fetch the
result rather than storing the link.

`thumbnailUrl` and `inputUrl` are for building a job listing: a few-hundred-pixel preview so a
page of jobs costs kilobytes, and the picture the model worked from so a result can be
shown against it. `cv.jobs({ includeThumbnails: true })` gives each job its preview and no
other link; read a job with `cv.job(id)` when one is opened, for its result and `inputUrl`.
Where you named a region, `inputUrl` is that region — so a before-and-after
is a true pair, and what was used is something you can look at rather than something to take
on trust. It is not the file you uploaded but a new one written from it, not copied —
so do not expect a hash of it to match your file's, and a JPEG or WebP is compressed
again. Yours is removed on its own schedule. Both expire with the job's other pictures. A
model that produces no file has no result to preview, so `thumbnailUrl` is a preview of the
picture it answered about.

## Webhooks

Pass `webhookUrl` on submit — an absolute `http` or `https` URL, refused at submit if it is
not one — and we `POST` to it once the job settles. Verify every delivery before you act on
it: anyone who learns your URL can send you a plausible-looking body. Retries stop within a
minute; to find a delivery that never arrived, keep the ids of jobs you submitted and have not
heard about, and read each with `cv.job(id)`.

```ts
import { CraterView, verifyWebhook, InvalidSignature } from "craterview";

const secret = await new CraterView({ apiKey: "cv_..." }).webhookSecret();

app.post("/hooks/craterview",
  express.raw({ type: "application/json" }),   // the bytes, not a parsed object
  async (req, res) => {
    let event;
    try {
      event = await verifyWebhook(req.body, req.headers, secret);
    } catch (e) {
      if (e instanceof InvalidSignature) return res.sendStatus(400);
      throw e;
    }

    // Answer now and work afterwards. A slow endpoint is retried while it is still
    // working, so treat deliveries as at-least-once and make this idempotent on `id`.
    res.sendStatus(200);
    await enqueue(event.id);
  });
```

Every copy of a delivery states the same thing, so the first one you accept is the whole
answer — later copies of an `id` you have already handled can be dropped rather than
reconciled.

**Pass the raw body.** Most frameworks parse JSON for you, and re-serializing it changes the
bytes the signature was computed over — hence `express.raw` above.

`verifyWebhook` is async because it uses WebCrypto, which is what lets it run unchanged in
Node, a browser, and edge runtimes without a crypto dependency.

The body is a `WebhookEvent`, which carries the same fields a job read does, by the same names
— including `result` and the links inside it. The one difference is what happens to a field
that does not apply: a callback states every key and sets it `null`, where a job read leaves
it out.

The links expire like any others. A delivery normally arrives within seconds of the job
settling and they are good for an hour, but a subscriber that queues work for later should
read the job again rather than storing them.

### Rotating the secret

```ts
const next = await cv.rotateWebhookSecret();
```

The old secret keeps being sent alongside the new one for a day, and `verifyWebhook` accepts
either — so deploy the new one whenever suits rather than the moment you asked for it.

## Managing keys

```ts
await cv.keys();                  // every key on the account, by prefix; revoked ones stay
await cv.createKey("staging");    // the value is in this response and nowhere else
await cv.revokeKey("key_...");    // immediate, and not reversible
```

Several keys on one account is the ordinary arrangement — one per service or environment, so
revoking one leaves the others working. They share the account's credits and history.

To rotate without downtime: create the new key, move your clients onto it, then revoke the
old one. You cannot revoke the key you are calling with.

## Everything else

```ts
await cv.models();                            // models, what each takes and answers with, which queue you are on
await cv.job("job_...");                      // one job by id
await cv.usage();                             // credit balance, next job's queue, spend and job counts
await cv.quote("cv-enhance-v3", { scale: 2 }, { inputWidth: 1500, inputHeight: 1000 }); // a job's price and result size, run nothing

for await (const job of cv.jobs({ limit: 50 })) {
  console.log(job.id, job.status);            // newest first, paging transparently
}
```

`limit` is how many jobs one request fetches, not how many you get: the loop keeps going
until your history runs out. 200 is the largest page the API serves, and a bigger number is
fetched as 200.

## Configuration

```ts
new CraterView({
  apiKey: undefined,
  baseUrl: "https://api.craterview.ai",
  timeoutMs: 60_000,
});
```

`baseUrl` is what you change to point at a local server. `timeoutMs` is how long to wait for
the API to answer before giving up with the runtime's `TimeoutError` — nothing answered, so
it is a request to repeat with the same idempotency key. `run()` uploads afresh each time, so
from it look for the job in `cv.jobs()` instead of running it again. Uploads and downloads go
to storage and have five minutes.

## From Claude Code

This repository is also a Claude Code marketplace. Two plugins: `craterview` connects
CraterView.ai's hosted tools so the assistant enhances images in the conversation, and
`craterview-api` teaches an agent to call the API from code with this client. See
[`plugins/`](plugins/) for what each does and how it finds a key.

```
/plugin marketplace add craterviewai/craterview-ts
/plugin install craterview@craterviewai
/plugin install craterview-api@craterviewai
```

## Versioning

Semver, from `0.1.0` on. A release that removes an exported member, renames a field on `Job`
or `ModelInfo`, or changes the type of one gets a minor bump while this is `0.x` and a major
bump after `1.0.0`; anything purely additive gets a patch. Pin what you depend on.

The API this wraps adds fields to its responses without warning, so treat an unfamiliar key in
`result` or a `status` you do not recognize as something to ignore rather than to fail on.

## License

Apache-2.0. See [LICENSE](LICENSE).
