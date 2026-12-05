---
name: enhance
description: Sharpen, enlarge, denoise, repair or check a photograph with CraterView.ai's hosted tools (upload_photo, view_photo, enhance_photo, denoise_photo, restore_photo, make_headshot, redraw_small_faces, convert_photo, check_content, check_real, check_mark, quote, get_job) — "upscale this", "make it less blurry", "fix this old photo", "was this made by AI?", "was this made with CraterView.ai?" — and see the account's balance and past jobs. Use when the CraterView.ai server is connected; if the user wants to call the API from their own code instead, the craterview-api plugin is the one.
---

# Enhance an image with CraterView.ai

CraterView.ai runs the work; you choose the tool, hand over the image, and relay the result.
The server's tools:

- `upload_photo` — put an image in first, from a link, a file or an earlier job. Every tool below
  that takes an image takes the `input_key` it answers with.
- `view_photo` — look at an image or part of it, free and needing no go-ahead, before you choose a tool.
  It takes a part as a `roi` in fractions, as a job does, and its answer gives the `roi` of the part shown.
- `enhance_photo`, `denoise_photo`, `restore_photo`, `make_headshot`, `redraw_small_faces` —
  one tool per task: run that task on one image. Most images finish inside the call, with links
  in `job.result.output`.
- `convert_photo` — return a TIFF or HEIC image as a PNG, with the picture unchanged; nothing is
  drawn. A run like the tools above, so it waits for the user's go-ahead too.
- `check_content`, `check_real`, `check_mark` — check one image, changing nothing. The answer is
  in `job.result`. `check_mark` says whether CraterView.ai made or changed the image.
- `quote` — what a job would charge for an image, and the settings its tool would send, without
  running anything.
- `get_job` — collect a job that its tool returned as `queued` or `running`, or get fresh links
  to one that has finished.
- `get_usage` — the account's balance, its subscription and which queue its next job enters.
- `list_jobs` — the account's jobs, most recent first, without links: `get_job` has one job's.
- `keep_job_media` — keep a job's pictures past their ordinary expiry. The user stops keeping
  them in their job history.
- `delete_job_media` — delete a job's pictures now.

These tools send still images. What each accepts, and how large, is in its own description.

## Before the first call: connect the account

The tools run on a CraterView.ai account, and the connection is made once per assistant.

1. The user needs a signed-in CraterView.ai account. Sign in at https://craterview.ai — a
   guest workspace will not do, because a guest account lives only in that browser and an
   assistant linked to it could never be found or revoked again.
2. When this plugin's server is first used, the client opens CraterView.ai's authorization
   page, https://mcp.craterview.ai/authorize, which asks for a **code**, not a key. In the
   CraterView.ai dashboard (https://craterview.ai/dashboard) the user opens **Connect an
   assistant**, presses **Get a code**, and pastes it. A code lasts ten minutes and works
   once.
   The code goes into that page and nowhere else: whoever enters it first connects their
   own assistant to the account. Never ask the user for the code, and never send one
   anywhere yourself.
3. From then on every job runs on that account, is billed to it, and appears in its history.

If a tool call fails saying the connection's key was revoked or replaced, the user revoked
this assistant's key on their account page or the account was suspended. **Sign the server in again** rather than
retrying — a plain reconnect keeps the key that stopped working. In Claude Code: `/mcp`,
choose the server, clear its authentication, then authenticate again and paste a fresh code
from the dashboard.

In Claude Code, `/mcp` shows the server's status and starts the authorization if it has not
happened. Any other MCP client connects the same way by adding
`https://mcp.craterview.ai/mcp` as a server.

**No API key is involved in this path**, and that is the point of it: no key is ever on
screen. Each assistant connected this way is given a key of its own, named for it. The
account page (https://craterview.ai/account) lists it under **API keys**, and revoking it there
disconnects that assistant and nothing else. If the user wants a key — to call the API from
their own code, a script or a server — it is on the dashboard under **Developer API**: they
name it, press **Get a key**, then **Copy**. It is shown only then. Keys begin with `cv_`.
The `craterview-api` plugin is the skill for that route.

## Choosing the tool

There is one tool per task. Each takes the image, a tool with settings takes them in a `params`
object, and a check has none. **The tools are
read from CraterView.ai's catalogue each time the server is used**, so their own descriptions are
the current list: what each is for, and every setting it takes with its range and default. Read
them there rather than from memory; tasks and settings are added without this skill changing.

- **Asked what can be done to improve a photograph, suggest Enhance first, almost always, a
  grainy one included.** Suggest trying Denoise as well, which is the one for someone who wants
  only the noise gone. The exceptions are requests
  another tool is for: a torn or faded print, a headshot, a check.
- Match the request to what each tool says it is for. When the request is ambiguous, ask
  before you guess: "sharpen this old photo" is an enhancement if the print is intact and a
  repair if it is torn or stained, and enlarging a damaged print sharpens the damage.
- **Send only the settings the user asked for.** Each has a default, and a tool refuses a
  setting it does not list.
- **Leave an enlargement factor out** unless the user named one. A model that enlarges bounds
  the size of what it returns, so the largest factor a picture can have depends on how large
  it is, and omitting it takes the largest that fits. A factor too large for the picture is
  refused rather than quietly reduced; naming a region of the picture is how its subject gets
  the full factor. The server does not join pictures: regions sent one by one come back as
  separate pictures, each a job of its own, so do not offer to piece a picture together from
  parts.
- **The tools make an informed estimate of fine detail, so small text can come back with
  made-up letters and a small face as a likeness rather than the person. Tell the user before
  they rely on either.** Pass on anything else a tool's description warns of, too.
- **The user makes the run call.** Call a tool that runs a job only when the user has said to
  run it: every call, one picture as much as a batch, the community queue too. "Make this
  sharper" asks for a result, not for the run. Say which tool and settings you would use and
  what the job will cost (see *Cost*), nothing for an account that is not paying, and wait.
  `quote` runs nothing and is free: call it without asking. So is a check whose tool says it
  needs no go-ahead: call it when its answer would help.
- **The user makes the delete call too.** `delete_job_media` cannot be undone: call it only when
  the user has said to.
- **A balance of zero, or less than the price, does not stop a job:** what the balance does
  not cover is never collected, and an account that is not paying — no credit and no
  subscription — runs free on the community queue, so never tell the user they need credits
  to run one.
- **Tell the user in plain words what you found and what you suggest, not how:** name a model
  by its title, as the tool's description gives it, and never by its id.

## Handing over the image

Every image goes in through `upload_photo` first, and the tools take the `input_key` it answers
with. One `input_key` can be sent to any number of jobs, so try another setting without sending
the image again.

- **An image at a link**, public or signed: give it as `image_url`. Do this without asking, so you
  can quote it.
- **A file on this computer, with a shell that can read it:** read its type and size there, so the
  image never enters your context, and give those as `content_type` and `content_length`. Run the
  `command` in the answer with the file's path: it sends the file straight to storage. The file
  stays on the computer until the user says to run: to price it, read its width and height in your
  shell and give those to `quote`.
- **What an earlier job returned:** give that job's `id` as `job_id`, and nothing is downloaded.
  The next model works from the result as it was before CraterView.ai's marks, so its own result
  carries one mark and records the earlier one; a result downloaded and sent as a file is marked
  over its mark. For `enhance_photo`, the original photo is strongly recommended, before Denoise
  or Restore: it might not work well on a result.
- **`image_base64` is the last resort,** for a very small file you cannot send any other way. It is
  text in your context; a one-megabyte image is hundreds of thousands of tokens. A `data:` URL is
  accepted.
- **An image you can only see — one attached to the conversation — cannot be sent.** Seeing a
  picture does not give you its file, and base64 written from what you see is not that image. The
  same goes for a shell that cannot reach storage. Ask the user to choose the photo in their
  CraterView.ai workspace and give you its File ID, which is an `input_key`, or for a link to it.

## Reading the result

An answer's `job` is the job as the API states it. On a finished job or a quote, `usage` is the
account as `get_usage` answers it. A result is a link, with a small preview of it, except a check's,
which is an answer in `job.result` that the tool's description explains.

- `job.status: succeeded` — in `job.result.output`, `url` displays in a page and `download_url`
  saves under the job's name. **Both are presigned and expire.** Give the user the link now, or
  fetch the image if it is wanted for something further; do not store the URL as if it were
  permanent. `get_job` mints fresh links. `content_type`, `bytes`, `width` and `height` beside
  them describe the file. `credits_remaining` in `usage` is the account's balance, not a limit:
  a job runs at any balance.
- **Look at the preview before you describe the result.** It shows whether the job did what
  was asked — the framing, the colour, nothing missing — but it is too small to judge fine
  detail, so do not claim detail from it.
- `job.status: queued` or `running` — the job is still going. `job.eta_seconds` is the
  platform's estimate of the time left: tell the user how long to expect.
  Then call `get_job` with `job.id`. It waits for the job before it answers, so if it
  answers that the job is still going, call it again straight away; there is no need to pause
  between calls. Each answer carries the current estimate. **Do not call
  the tool again**: that runs and charges the work twice.
- `scale` — the enlargement factor the job was sent, absent when you sized the result with a
  `width` or `height` instead. When you left all three out, `scale_note` says so and how the
  one used was chosen: the largest factor whose result fits the account's size
  limit for that model. Tell the user which factor was used. At 1× the picture keeps its size
  and has its detail rebuilt; if they wanted it larger, name a region of the picture (`roi`),
  which is what comes back enlarged.
- `job.status: failed` — `job.error` says what happened in words the user can act on. A failed job
  is not charged.

## Cost

A completed job on paid compute charges the account's credits — the price is per model and
stated by the catalogue, and on some tools a smaller picture costs less, as the tool's
description says. Say what a job will cost before the user decides to run it, one picture as
much as a batch; when it can be done more than one way, say which you would run and what each
costs. The `quote` tool gives, in its answer's `quote`, the price of this picture, the settings
the job would be sent and, for an enlargement by `scale`, the result's size in megapixels.
`credits_remaining` in its `usage` is the account's balance, not a limit: a job runs at any
balance. It refuses a size a job would be refused for; a `width` or `height` is settled only when
the job runs. For an image you would send inline, give `image_width` and `image_height`
instead of the image.

An account that is not paying still runs, and is charged nothing: the job goes to the
community queue, which runs on shared, free capacity, so at busy times it waits longer rather
than being refused. Never re-run a job the user did not ask to repeat.

The user buys credit or a subscription at https://craterview.ai/dashboard#buy: no tool buys
anything.

## Privacy

Asked what happens to a photo, say this, which is the privacy policy's:

Privacy: images and results are private to the account, never used to train, tune or evaluate a
model, public only if the user submits them to the gallery.
