# Editable Media Document — draft scene profile 0.1.0

## Preservation contract
An aware reader preserves the authored semantic graph and records what it cannot present. An unaware OTIO editor may preserve, strip, or invalidate extension data; this profile does not claim otherwise. A picture never substitutes for editable meaning on export.

## Carrier
Single UTF-8 JSON OTIO Timeline.1 with a Stack.1 tracks object. The extension lives at Timeline.metadata["org.editable-media-document.scene"]. Keep ordinary carrier fields intact on profile edits. Native tracks are not the authoritative scene representation. Compatibility with the official OTIO parser must be tested separately.

## Proposed scene vocabulary
Use integer milliseconds, half-open intervals, integer logical coordinates on a 1280×720 stage, and authored array order for compositing. Scene IDs and element IDs are unique in their scopes. Elements: text (string, explicit ltr/rtl direction, whole shaped run translated as a unit), rectangle, inline raster image, integer count-up, and inline audio. Linear motion interpolates between two keyframes and clamps outside them. Crossfades are explicit overlaps with complementary linear opacity. Audio gain uses ordered time/gain points (gain in thousandths), interpolated linearly, clamped outside the envelope. No callbacks, expressions, external references, custom fonts, or arbitrary effect names.

## Revision and fallback
A rendered fallback is optional and presentation-only. Bind it to the canonical semantic revision and every declared asset dependency. On missing binding, mismatch, invalid dependency or unsupported media, do not show the fallback. Keep valid semantic data and report the loss. When the reader cannot present a valid feature, a valid bound fallback may be shown without changing the semantic graph.

## Validation and loss
Reject malformed UTF-8 and JSON, duplicate keys, unknown extension fields or kinds, and prototype-sensitive keys. Enforce 1 MiB UTF-8, depth 24 before decoding JSON, 32 scenes, 64 elements per scene, 64 gain points per audio element, 4096 UTF-16 units per text run and 10 minutes total. Bound raster and audio dimensions/duration before allocating decoded buffers. Never interpret imported data as markup or code. Loss records carry code, JSON path, severity and disposition; distinguish rejected input, skipped presentation and invalidated fallback. Preserve source semantics independently of reader capabilities. Native fonts, shaping, rasterization, decoding and output timing depend on the browser and OS.

Status: design draft; precise wire fields, canonicalization, MIME allowlists and conformance fixtures must be finalized before claiming interoperability.
