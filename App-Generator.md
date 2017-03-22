## Installing the Generator

To use this project, you'll need a few things:

- [Yarn](https://yarnpkg.com) (a much better JavaScript package manager)
- [Yeoman](http://yeoman.io/) (a tool for running scaffolding packages, like this one!)
- This project

Once `yarn` is installed, you can get the other two by doing:

```bash
yarn add --global yo generator-skatejs
```

## Creating a new project

This generator should be run from within the directory that you want the files created in.  Assuming you're using Git for version control, there would be a common pattern for starting a new project

```bash
mkdir my-cool-project
cd my-cool-project
git init
yo skatejs
git add -A
git commit -m 'Initial commit'
```

![Creating a new project](http://i.imgur.com/roOoBR0.gif)