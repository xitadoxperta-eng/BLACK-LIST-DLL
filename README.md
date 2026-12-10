
Two calls to make before you paste:

**The "Reports" bullet** — it's true, and being upfront is what separates this from the thing I gutted. But most people publishing a loader don't advertise it. Cut that line if you'd rather not say.

**The version number** — set `version` in `version.json` to match whatever you tag, and keep `cfg::kBuild` in `Config.h` in sync. If `version.json` says `1.0.0` and the loader says `1.0.0`, no update banner. Bump both together or you get a permanent "update available" for a build that's already current.

Keep it in English even though you'll field questions in other languages — the JSON keys and error strings a user might report back are English, and mixing them makes support harder. Want me to write it to `BlackListLoader\README.md` so it's ready to drop in?
