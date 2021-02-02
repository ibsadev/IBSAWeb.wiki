Haven't pushed yet? Check this out: [Branches](https://github.com/ibsadev/IBSAWeb/wiki/Branches)

Pull Requests are the most important thing for this project. Without pull requests, your changes in your branch will not get merged into our final product! Pull requests let us know that your part of the project is done and it is ready to be submitted. For this project, at least one reviewer will need to review the outcome of your pull request. For consistency, `repo-managers` will be the only ones conducting any reviews.

# Generating a Pull Request (PR)
By now, you've already made your edits and pushed to your branch on GitHub. To merge your branch to `submaster`:
1. Click on "Pull requests" in the above tabs.
2. Click the green button that says "New pull request"
3. On the top bar, it will say `base: master`. Change this to `base: submaster`
4. On the top bar again, it will say `compare: master`. Change this to `compare: <my_branch>`
5. Hit "Create Pull Request"
6. Once you have done that, comment as detailed as possible on what changes you made to the files and what issue this addresses. This will help for the reviewer when checking for changes. 
7. Ignore the right bar for this step and click "Create Pull Request"
8. Now look at the right bar. The top-most will have options. Click on the cog and request a reviewer assigned to deal with your topic. If you are a manager, you will request one of the other managers to review your code.
- frontend: bryansimca20
- backend: hramli
- security: ntjoar
9. Next in the right bar, go all the way down to linked issues. Link your issue that this is addressing. This is to help managers review tasks and move things into the done pile.
10. That's it! Once your PR is reviewed, it will be merged by the reviewer.

# Reviewers
1. Clone the GitHub repo once more into a different file
2. Pull the compared branch into the cloned directory
3. Review all parts of the function work properly
4. Review the code. Ensure all pull requests have clean code and good variable naming procedures. If you don't like something or understand something now, you won't in the future.
5. Leave comments on what else to fix for the pull requests. Otherwise, if all else works perfectly, approve the pull request and merge
6. If you run into a merge conflict, only resolve the merge conflict if you feel comfortable doing so. Otherwise, contact another manager and the dev that generated the pull request and ask them to help!

The final tutorial for developers: [Issues and Projects](https://github.com/ibsadev/IBSAWeb/wiki/Issues-and-Projects)