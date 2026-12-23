# Rules for agents

`README.md` says how to run, build and play the game, `NOTES.md` where the work stands, and `docs/` how it should feel
and look. Run `npm run verify` before a push.

- **Title a pull request in words a player can read.** It goes into the shift log on the title and pause screens as it
  is, without its number or a `feat:` or `fix:` in front. Start one a player never sees with `chore:`, `ci:`, `docs:`,
  `test:`, `refactor:` or `build:`, which leaves it out.
- **The shift log** (`src/game/hud/shiftlog.ts`) is written into the page by the build (`tools/changelog.ts`), from git:
  merged pull requests only. `tools/changelog.json` says it better, by pull request number, where a title does not speak
  to a player, or leaves it out with `null`; an entry can be written before its pull request merges. The commits from
  before there were pull requests are named there by their short hash. No hash is ever shown. Vercel clones only the last
  commits, so the build fetches the rest, which works because this repository is public. A build with no git has no log.
- **One file, no network request.** Whatever the page needs is in `dist/ferrowind.html`.
- **During play the HUD is lines and type.** Panels belong to the menus.
