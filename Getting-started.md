## Prerequisites
- [Node.js](https://nodejs.org/en) > 16.14

As of writing this, sveltekit requires **nodejs version > 16.14**. Current LTS (long term support) version is **20.9**. 
You can check your node version by running simple command in terminal
```
node --version
```
If your version is lower then required version, please refer to this [guide](https://www.freecodecamp.org/news/how-to-update-node-and-npm-to-the-latest-version/).

> If you prefer, project should also work with [bun](https://bun.sh).

- git 
- code editor - We recommend [VS Code](https://code.visualstudio.com/) with svelte [extension](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode)

## Local Machine

To start working on the project on your local machine, simply clone the repository into your desired location
### 1. clone 
there are multiple options: 
- CLI
``` bash
git clone https://github.com/impeterk/ai-dev-project [optional-path-to-desired-folder] 
```

- Desktop Application
If you do not feel comfortable with CLI, you can use official [Desktop application](https://desktop.github.com/) from Github.

After the repository is cloned

### 2. install
``` bash
# run in cloned directory

npm install
```
### 3. Development Environment
``` bash
npm run dev
```
> You can start the development environment directly in VS code integrated terminal.

## Github Codespaces
Alternatively you can work on this project directly from your web browser, thanks to github codespaces.
> TLDR: Codespace is a virtual development environment running in cloud. [Learn more](https://github.com/features/codespaces)

Simply create new codespaces on desired branch (usually main)

![image](https://github.com/impeterk/ai-dev-project/assets/15304930/3d573484-0638-4c76-9a5c-a6af24c7fbb3)

After creating new Codespace, follow 2.nd and 3.rd step for local machine.

## Contribution

Each feature have it's own separate git branch. Our branches follows simple convention [feature-name]-[iteration] e.g. frontent-01.
There are multiple ways, how to create new git branch
- CLI
``` bash
# to create new branch and switch to it
git checkout -b [name-of-new-branch]

# to switch to existing branch
git checkout [branch-name]

# to confirm we are on desired branch
git branch

# current branch has asterisk in front of the name e.g.
*new-branch
main
```

- VS Code

VS Code has integration with git. You can follow this [guide](https://code.visualstudio.com/docs/sourcecontrol/overview#_branches-and-tags) to learn more.

- Desktop application

I recommend using desktop application, if you are not at home with **CLI**. You can refer to it's extensive documentation to [Learn More](https://docs.github.com/en/desktop/making-changes-in-a-branch/managing-branches-in-github-desktop).

Once you feature is completed, you can push to the github with your preferred method. Once your branch has been pushed to the github 🎉, please create [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to merge your feature to main. On weekly basis, pull requests are reviewed are merged to the main. 

After successful merge, simply update your main branch and you can start on new feature 💻.