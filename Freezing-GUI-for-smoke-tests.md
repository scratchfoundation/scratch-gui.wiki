1. Pull down LLK/scratch-gui's develop branch locally
2. Push it to LLK/scratch-gui's smoke branch
3. Tell everyone to stop committing anything to any dependency repo on Fridays (although we figured out that if you can find the commit that matches the NPM deploy that was referred to by GUI, then you can make your fix off of that, maybe?) (Maybe it is easier to just say no commits on Fridays)
4. Make a pull request from LLK/scratch-gui's smoke to LLK/scratch-gui's master branch
- Go through all commits since last smoke test, including all commits on all dependency repos such as scratch-vm, and summarize them in the PR
- Call out outside contributors
5. Set label needs-qa and assign to Bryce
6. Do smoke tests
7. If anyone needs to fix anything, they should fix on top of smoke branch.
8. Merge that fix into both develop and master
9. If no one needs to fix anything, merge PR into master
10. Delete smoke branch from GUI after smoke tests. Do not delete master.