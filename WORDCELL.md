# WordCell patches

This fork's `wordcell` branch is [storytold/wordcraft](https://github.com/storytold/wordcraft)
`main` plus the small "host mode" changes [WordCell](https://github.com/lennoxmeldrum/wordcell)
needs to show WordCraft as one of its tabs. `main` mirrors upstream unchanged. Each change is its
own commit and is meant to be offered upstream; when upstream has it, drop it here.

| # | Change | Commit subject | Upstream PR |
|---|---|---|---|
| W1 | `WordApp::set_single_window`: draw every document in the host's one window | WordCell host: single-window mode and context reinstall | not yet opened |
| W2 | `WordApp::show_document` is public | WordCell host: public show_document | not yet opened |
| W4 | `panes::headings`: the Navigation pane's heading list, for hosts | WordCell host: panes::headings for hosts' own outlines | not yet opened |
| W5 | `WordApp::reinstall_context(ctx)`: install WordCraft's interface fonts and dark-text curve again after another app drew (theme, mode and scale come in each frame's input) | WordCell host: single-window mode and context reinstall | not yet opened |
| W8 | `WordApp::host_link_schemes`: ⌘-click follows a host's own link scheme (WordCell's `wordcell://`), handed to the host as `OpenUrl` | WordCell host: follow host link schemes | not yet opened |

The plan these come from is `docs/implementation-plan.md` §6 in the WordCell repository.

## Compat commits

WordCell builds all three apps against one craft-libs and one egui commit, the newest any of them
pins (its `scripts/sync_upstream.py`), because they share one egui context and one craft-ui runtime.
When this app's upstream pins an older one, a few lines need the newer API. Each such fix is a
commit whose subject starts `WordCell compat:`; it is not for upstream, and goes (by itself, see
below) once upstream moves to that commit.

| # | Change | For |
|---|---|---|
| C1 | `RibbonLook::body(RibbonBody::Band)`, a gallery's More body takes its `BodyCx`, a toggle button's response is `.edit.response` | craft-libs 82ae5969 (DeckCraft's, 30 Nov 2026) |

Upstream's own workflows are disabled in this fork (Actions › each workflow › Disable): they need
storytold's secrets and shared actions. Run `sync-upstream.yml` manually as the first step of WordCell’s monthly update. It mirrors upstream
`main` and merges it into `wordcell`; there is no scheduled run. When the merge conflicts only with a compat commit (below),
upstream has made that change itself: the sync reverts the compat commit and merges again. Any
other conflict fails the run and opens one issue on lennoxmeldrum/wordcell (forks have no issues).
It needs a `WORDCELL_BOT_TOKEN` secret; see that file's header.
