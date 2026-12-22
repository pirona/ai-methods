# Local AI image generation

> **Optional module.** Use it if you drive a local, node-based image generator (ComfyUI-style) through its API. Delete it otherwise.

- Self-hosted node-based image generation tool (ComfyUI-style), reachable over HTTP on
  the local network, with workflows stored as JSON files on disk.
- If a local LLM server (Ollama-style) runs on the same host, connect to it via the loopback
  address, not the network IP.
- Resolution guidance for modern flow-matching image models (per official model docs):
  dimensions must be multiples of 32, minimum 256px, maximum ~4MP, ~2MP recommended for
  quality/speed. Common ~1MP presets: 1024x1024 (1:1), 1152x896/896x1152 (4:3/3:4),
  1216x832/832x1216 (3:2/2:3), 1344x768/768x1344 (16:9/9:16), 1536x640/640x1536 (21:9/9:21).

### Submitting jobs

- **One image = one job**, in small quantities (6 options, not 12), fire-and-forget: one API call per
  image, results fetched afterwards from the history endpoint. Never a big batch, never a script that
  keeps the queue full.
- Never interrupt or delete a job — not even your own — without explicit approval; the user cancels
  what they want from the UI.
- If a queue-manager custom node is installed, the API call **must** carry
  `extra_data.extra_pnginfo.workflow` with an `id` and a `workflow_name`: without it the worker crashes
  and the job stays "running" forever (only a server restart clears it).
- On a RAM-limited machine: use the fp8 text encoder, never the bf16 one next to a large model, and
  free models/cache after every job. Explore with the small fast model, render the final with the large one.
- **Regenerating a figure that touches the frame**: keep the previous image, put the original render
  on a larger white canvas and pass it as a **reference image** so the drawing stays close; if the crop
  is on the sides the model tends to copy it — fall back to the original model with a larger canvas.
  The goal is 0 opaque pixels on the four borders of the final cut-out.

### Writing a prompt: the block method

Applies to any prompt (image, workflow, LLM instruction):

- **One subject per block**: subject, pose/action, clothing, style, role of each reference image,
  framing/background, options. Never one long monolithic text.
- **One piece of information, one source**: the pose is described only in the pose block.
- **Nothing hidden**: show the exact prompt that is sent.
- **One written role per reference image**, numbered as actually sent, listing what to take from it.
- **Change one variable at a time, with a fixed seed.** The effect of a wording is proven by a control
  render: same graph, same seed, without the change.
- **When it fails**, check in this order: the prompt really stored in the image, contradictions, missing
  information, whether the model fits the task — and only then the wording.

### Working rule for existing workflow files

- **Never edit an existing workflow file.** Always copy it to a new file with a
  `_claude.json`-style suffix (increment to `_v2` etc. if one already exists).
- To build a new workflow, find existing files that already contain the wanted patterns
  and copy their exact node structures (`type`, `inputs`, `widgets_values`) instead of
  guessing widget keys from memory.

### Known gotchas

1. **Workflow root UUID** (the top-level `"id"` field in the JSON): it identifies the
   workflow to the server. Copying a file without regenerating this UUID causes a
   `409 Conflict` on save. Always generate a fresh UUID for any copied workflow file.
2. **Duplicate custom node plugin installs**: when the same node pack is installed
   twice (e.g. two folders under the custom-node directory), schemas can drift between
   older saved workflows and what's actually loaded. **Always verify a node's real schema
   against the live server's introspection API before copying it** rather than trusting
   an example file — node names containing special characters (like `/`) can break naive
   URL-encoded lookups, so fetch the full introspection dump and filter client-side in
   that case.
3. **Save-image nodes with a "unique filename" feature**: some implementations only
   start appending a numeric suffix from the *second* saved file with a given prefix —
   the very first file gets no suffix at all. Include a dynamic placeholder (timestamp,
   seed, etc.) in the filename prefix to guarantee uniqueness from the first run.
