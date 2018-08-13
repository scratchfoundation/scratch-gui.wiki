1. Make sure last week's smoke branch is deleted from https://github.com/LLK/scratch-gui/branches. If it's still around, remove it.
2. On GitHub, from https://github.com/LLK/scratch-gui, click on the branch `develop` dropdown and type `smoke`, and choose "Create branch: smoke"
3. Tell everyone to stop merging PRs to scratch-* repos
4. Make a pull request from LLK/scratch-gui's `smoke` to LLK/scratch-gui's `master` branch
- Go through all commits since last smoke test, including all commits on all dependency repos such as scratch-vm, and summarize them in the PR
- Call out outside contributors
5. Set label `needs-qa` and assign to Bryce
6. Do smoke tests
7. If anyone needs to fix anything, they should make the PR for their fix into the `smoke` branch.
8. If any fixes or other changes have been pushed to `smoke`, open a PR from `smoke` to `develop` (in addition to the already open PR from `smoke` to `master`)
9. After the `smoke` branch is marked `QA-OK`, merge the PR(s).
10. Delete smoke branch from GUI after smoke tests. Do not delete master.