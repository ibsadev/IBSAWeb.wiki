If you don't have the project yet, check out this tutorial on how to get it: [Getting the code](https://github.com/ibsadev/IBSAWeb/wiki/Getting-the-code)

The branches in this Github have been split for developers already. Simply put, your branch as a developer on this project will be organized by your first initial, followed by your last name (i.e. "John Doe" -> `jdoe`). 

For the most part, you should not be pushing into anyone else's branch unless you and they have a previously discussed reason.

The two branches that should only be filled with pull requests instead of pushes are the `master` branch and the `submaster` branch. For the sanity of managers, **only generate pull requests for `submaster`**. Additionally, when pulling, pull from `submaster`. Managers will be the only ones to merge `submaster` to `master`, as master contains the pipeline and code to our official website.

# Pushing to your branch
1. Check the Discord if your branch is behind submaster. If not, skip to step 3.
2. If you are behind:
> a. `git checkout submaster`

> b. `git pull`

> c. `git checkout <my_branch>`

> d. `git merge submaster`
3. Once all changes are complete, open terminal and navigate to your directory `cd <path_to_my_directory>`
4. Run these commands to push to your branch:
> a. `git checkout <my_branch>`

> b. `git add .`

> c. `git commit -m "<Message_detailing_changes>"`

> d. `git push origin <my_branch>`
5. Check that your branch has received the changes (HINT: If you make each message unique, you can just check if your message appears with your push)

Next tutorial: [Pull Requests and Reviews](https://github.com/ibsadev/IBSAWeb/wiki/Pull-Requests-and-Reviews)

Also check out: [Roles](https://github.com/ibsadev/IBSAWeb/wiki/Roles)