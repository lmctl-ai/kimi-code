# Status and next

Based on upstream 2.4.1 plus the fork patches. CI, Release and Nix Build pass on main. The old `_native-build` failures from 2026-11-19 were a duplicate `version` input, fixed in 2f897b911; a manual dispatch run was added to replace that stale failed run.

Next: keep rebasing on upstream releases and update `FORK-NOTES.md`.
