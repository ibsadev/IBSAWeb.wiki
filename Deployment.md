The penultimate tutorial: [Issues and Projects](https://github.com/ibsadev/IBSAWeb/wiki/Issues-and-Projects)

Also helpful: [Branches](https://github.com/ibsadev/IBSAWeb/wiki/Branches)

Our project will for the most part lie in the submaster branch. For this matter, all developers will only be making merges into submaster. Project managers, however, will be in charge of the master branch and merging from submaster. This process is relatively simple, as most of the process will be streamlined without the worry of running into merge conflicts for this last part.

For this matter, Heroku is our current deployment service, with it being the cheapest. For this part, you, as the deployment lead, will not need to worry about settings on Heroku other than the environmental variables. Remember that every new .env variable updated must also be updated on Heroku under the settings tab.

# Process of Deployment
1. Checkout submaster
> a. `git checkout submaster`

> b. `git pull`
2. Create a build environment and check all changes on port 3000 propagate into port 8000 by running the following
> a. `npm run deploy`
3. Push the changes to submaster
> a. `git add *`

> b. `git commit -m <Some message>`

> c. `git push`
4. Merge submaster to master
> a. `git pull`

> b. `git checkout master`

> c. `git merge submaster` 

That's it! In a few minutes, Heroku should show your new changes.

Return [Home](https://github.com/ibsadev/IBSAWeb/wiki)
