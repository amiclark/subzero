# subzero

Personal [PipePipe](https://github.com/InfinityLoop1308/PipePipe) build — desktop-style srv3 subtitles for YouTube.

sub·zero: subs, at icy temperatures.

## Stance
- Personal fork. AI-assisted code. **Not upstreamed** — on purpose.
- Built for painless rebases: all feature code lives in
  [amiclark/PipePipeClient](https://github.com/amiclark/PipePipeClient) branch `srv3`,
  as a thin stack of commits on top of upstream `dev`. New files wherever possible,
  a handful of small edits in existing files.

## Layout
| repo | role |
|---|---|
| `amiclark/PipePipeClient` (fork, branch `srv3`) | the app + all feature code |
| `InfinityLoop1308/PipePipeExtractor` (upstream, untouched) | composite-build sibling — no changes needed |
| `amiclark/subzero` (this repo) | build workflow + docs only |

The srv3 trick: YouTube's timedtext endpoint serves any caption format via `&fmt=`.
The client rewrites the caption URL `fmt=ttml` → `fmt=srv3`, declares a custom mime
type, and a custom SubtitleDecoder renders srv3 windows/pens into positioned,
colored, styled ExoPlayer cues. No extractor changes.

## Build
Actions tab → **Build** → Run workflow → pick the branch (default `srv3`).
Artifact: **release** APK for arm64-v8a only (`PipePipe subzero`, app id
`InfinityLoop1309.NewPipeEnhanced.subzero` — installs alongside stock PipePipe,
update-installs over previous subzero builds).
Signed with a dedicated key held in repo secrets (`SUBZERO_KEYSTORE_B64`,
`SUBZERO_KEYSTORE_PASSWORD`); a backup copy of the keystore lives on the
agora LXC.

## Rebase onto upstream
```
git fetch upstream
git rebase upstream/dev srv3
git push --force-with-lease
```
Then re-run the workflow. Conflicts only expected if upstream touches the subtitle
pipeline (`VideoPlaybackResolver`, `PlayerTracksController`, `PlayerHelper`,
`CustomRenderersFactory`, the srv3 decoder files).
