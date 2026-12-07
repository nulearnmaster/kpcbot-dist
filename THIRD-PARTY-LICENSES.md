# Third-Party Licenses

kpcbot is a fork of [pi-durable-bot](https://github.com/Crokily/pi-durable-bot) by Crokily, redistributed under the terms below.

## Application code — MIT

The application source is MIT licensed.

```
MIT License

Copyright (c) 2026 Crokily
Copyright (c) 2026 nulearnmaster (kpcbot fork)
```

See `LICENSE` for the full text. MIT requires retention of the copyright notice above; the kpcbot line is added by the fork and does not replace Crokily's notice.

## Bundled noVNC — `kit/desktop/novnc/` and `kit/desktop/novnc.js`

The vendored noVNC bundle directory `kit/desktop/novnc/` is **not modified** and keeps its own per-file licenses, retained verbatim in that directory:

- MPL-2.0 (`kit/desktop/novnc/LICENSE.MPL-2.0`)
- BSD-2-Clause (`kit/desktop/novnc/LICENSE.BSD-2-Clause`)
- BSD-3-Clause (`kit/desktop/novnc/LICENSE.BSD-3-Clause`)
- OFL-1.1 (`kit/desktop/novnc/LICENSE.OFL-1.1`)
- pako (`kit/desktop/novnc/LICENSE.pako`)

Policy: the `kit/desktop/novnc/` directory is vendored unmodified. The joined single file `kit/desktop/novnc.js` is **identical in behavior code**: `scripts/vendor-novnc.ts` prints the noVNC 1.7.0 code again without changing what it does, and only its one-line header is re-marked for this fork (name and source URL). Under MPL 2.0 §3.2–3.4 the executable form shipped here is that file, and its Corresponding Source is the noVNC v1.7.0 tree: <https://github.com/novnc/noVNC/tree/v1.7.0>. MPL-2.0 applies file-level; if a file is ever modified, the modified file stays MPL-2.0 and its source ships with this repository.

## Inter font — `kit/fonts/`

The Inter typeface is licensed under SIL Open Font License 1.1 (`kit/fonts/Inter-LICENSE.txt`), retained verbatim.

## npm dependency `pi-durable`

The `pi-durable` npm package (crash-durable storage used by the gateway) is a separate upstream dependency, unchanged by this fork.