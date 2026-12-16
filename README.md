# Desktop Narrator

A local agent watches a desktop continuously and narrates it as a timestamped
text event stream. A smarter remote LLM follows the narration cheaply and
pulls real screenshots only at decision points, including screenshots from
the past via a frame ring buffer.

Instead of streaming video to a big model, stream text interpretation from a
small local one: structured events first (window focus, accessibility tree,
OCR), a small local vision model as fallback narrator.

**Status:** spec stage. See [SPEC.md](SPEC.md).

Targets: Linux (X11/Wayland) and Windows desktops. No audio.

## License

AGPL-3.0. Copyright (c) 2026 Josh Rogers.

Contributions require a signed [CLA](CLA.md) granting the project owner
relicensing rights, which enables future dual licensing. Commercial
licensing inquiries: open an issue.
