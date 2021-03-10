Welcome to the second tutorial! If you haven't already, check our first tutorial: [Getting started](https://github.com/ibsadev/IBSAWeb/wiki/Getting-started)

The process of cloning and pulling from GitHub is quite straightforward. As a general rule, if you are a developer, please keep your branch up to date with `submaster`. 

# Getting the project
1. To get the project, open up your command line or terminal
2. Type in the following command
> a. On Windows:
```
dir Desktop 

git clone https://github.com/ibsadev/IBSAWeb.git
```
> b. On Mac:
```
cd Desktop 

git clone https://github.com/ibsadev/IBSAWeb.git
```
3. Once you have cloned, open up Visual Studio code
4. Press `CTRL+O` (Windows) or `COMMAND+O` (Mac)
5. Press `` CTRL+` `` (backtick), this should open your terminal in VS Code
6. Run the commands:
```
git checkout submaster
/* Alternatively, if you're a developer 'git checkout <my_branch>' */

git pull
```
7. If you are looking to run server:

**Backend Server:**

make sure you are in the **IBSAWeb** directory.
```
npm install
/* 
 * The command above only be run ONCE, 
 * for all other times, unless you are 
 * recloning, skip the command above
 */

npm run server
```

**Front end:**

if you are in the IBSAWeb directory, then
```
cd frontend

npm install (run this only once)

npm start
```

**Full stack:**
For overall running, if you are developing, you will run (in the root directory on Mac):
```
chmod +x dev.sh (You only have to run this once. This gives permission for you to execute the sh file)
./dev.sh <branch_name>
```
For overall running, if you are developing, you will run (in the root directory on Windows):
```
.\dev.bat <branch_name>
```
For PROJECT MANAGERS ONLY: In order to ensure a launch-ready deployment, please run (in the root directory): 
```
npm run deploy 
```

NOTE: A .env file will be needed to run this project. If you are a contributor, please email a Repo Manager to get a .env file.

Next tutorial: [Branches](https://github.com/ibsadev/IBSAWeb/wiki/Branches)

Also useful if you don't like git commands: [Fork](https://github.com/ibsadev/IBSAWeb/wiki/Fork)