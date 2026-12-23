# Changelog

Newest first.

## Unreleased

- **Claude's rules now come from one place.** The pull request rules that were repeated in `CLAUDE.md` now live in `HomeAssDonkey/claude-repo-template` and are copied into this repo's `.claude/` folder automatically; `CLAUDE.md` just points to `.claude/shared-rules.md`. New with it: a push guard (`.claude/hooks/guard-push`) that stops Claude from pushing to `main`, force-pushing or deleting branches, and short rules on making new repos from the template and on line endings. Nothing in the project itself changed.
  After merging: nothing. Later rule changes arrive on `main` as commits named "Sync shared Claude rules"; they need no review here.
- The pull request rules in `CLAUDE.md` are now the same in all of Adam's repos: every PR aims at `main`, stays a draft until it is done and tested, and goes back to draft (with a comment saying why) before it is changed. So: merge only PRs that aren't drafts. Nothing in the project itself changed.
  After merging: nothing to do.
- **Added `CLAUDE.md` with the working rules for Claude, and this changelog.** The rules say to branch and open a pull request, never merge your own, and ask before the first push in a session. No change to the site itself.
  After merging: nothing.
