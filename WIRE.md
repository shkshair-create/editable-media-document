# Wire profile 0.1.0

UTF-8 JSON, maximum 1048576 bytes and 24 nesting levels, checked before parsing. Reject malformed JSON and prototype keys (__proto__, constructor, prototype). This revision uses JSON last-member-wins for duplicate keys in both readers; producers must not emit duplicates. Do not pass untrusted JSON to an unrestricted OTIO adapter. No network or executable content is interpreted.

Timeline.1 has metadata containing org.editable-media-document.scene and a Stack.1 tracks object. Producer emits an empty Stack with children, effects and markers arrays, null source_range and empty metadata/name. Other carrier fields are opaque and preserved, not presented. Stock OTIO compatibility is unverified.

Profile object has exactly version (literal 1), scenes, and optional fallback. Scenes: 1..32 objects {id,start,end,fade,elements}. IDs are unique ASCII [A-Za-z0-9_-] of length 1..40; times are integer ms 0..600000, end > start, fade <= end-start. Scene ranges are half-open. Up to 64 elements per scene in paint order. Fields below are all required, no others. All numbers are integers. Canvas 1280x720. Common element fields {kind,x,y,dx,dy}: coordinates and translation deltas -4096..4096. Translate linearly over the scene duration. Each text element is one shaped run.

- text adds {text,dir,size,color}; text <=4096 UTF-16 units, dir ltr or rtl, size 8..256, color #RRGGBB.
- rect adds {w,h,color}; dimensions 1..2048.
- count adds {from,to,size,color}; values -1000000..1000000; interpolate and truncate toward zero.
- image adds {w,h,rgb}; rgb is uppercase/lowercase hexadecimal RGB triples, exactly 6*w*h digits, dimensions <=128. Render raw pixels only.
- audio adds {hz,gain}; hz 80..880, sine tone, gain is 1..64 strictly increasing [scene-local ms, thousandths] points within scene duration, gain 0..1000. Linear interpolate, clamp endpoints. No imported codecs or recorded audio in this revision.

Each scene paints an opaque near-black frame before elements; on overlap later scene alpha is min(1, elapsed/fade), or 1 with zero fade. Crossfade requires incoming fade equal to overlap duration. Audio gain is independent. Output depends on browser scheduling, OS text shaping/fonts, and hardware.

Optional fallback {revision,rgb} uses a 16x9 raw RGB poster. revision is lowercase SHA-256 hex of UTF-8 canonical scenes JSON (recursively sort object keys lexically; preserve array order, use JSON.stringify escaping). All assets are inline and therefore covered by the same digest. Invalid, missing or mismatched fallback never displays. Loss records {code,path,severity,disposition} describe rejection or skipped presentation; they are diagnostics and not semantic data. Export preserves valid semantics, even if a reader is unable to present them. A poster never replaces scenes in export.
