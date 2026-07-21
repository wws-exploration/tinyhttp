---
"@tinyhttp/type-is": patch
---

Fix `typeIs` crashing on an unknown extension shorthand.

When a candidate type has no `/` and no known MIME mapping (e.g. `typeIs('text/html', 'unknownext')`), `normalize` returns `null`. `mimeMatch` only guarded against `false`, so `null` reached `.split('/')` and threw. It now treats any falsy normalized type as a non-match and returns `false`.
