# HyperFrames Composition Project

This folder is a HyperFrames video. Invoke the `/hyperframes` skill before writing or modifying compositions.

- After editing any `.html` composition, run `npm run check` and fix all errors, then `npx hyperframes snapshot --at <seconds>` at the moments you edited and read the frames before you reply.
- For a Studio preview use `npx hyperframes preview --background` (verify with `--status`, stop with `--stop`), not a backgrounded `npm run dev`.
- Register one paused root timeline per composition on `window.__timelines`. Scene timelines added to it must not be paused.
- Installing or updating HyperFrames skills is the person's step: say which skill is missing or stale.
