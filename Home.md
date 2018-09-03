Welcome to the create-react-prototype wiki!

This wiki will be a (hopefully) comprehensive guide to this CLI.

The main goal of create-react-prototype is to make your life as a library author easier. It saves you from having to worry about **how** to compile, test and build your library and lets you focus on **actually writing** your application.

## Getting started

> ###### Hint
>
> Try out the `help` command if you ever get stuck. It displays all possible commands and their arguments.

The simplest way to create a new project is using the `init` command. It will create a new project in your **current working directory**. Make sure you are in the right one before running this!

```
$ create-react-prototype init
```

Please enter as much data in the following dialog as possible, as the generated files will assume that the data is valid.

You should now have the following file structure:

```
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       03/09/2018     03:13                dist
d-----       03/09/2018     03:14                example
d-----       03/09/2018     03:13                node_modules
d-----       03/09/2018     03:13                src
-a----       03/09/2018     03:13             85 .gitignore
-a----       03/09/2018     03:13            411 CHANGELOG.md
-a----       03/09/2018     03:13           1070 LICENSE
-a----       03/09/2018     03:13         189463 package-lock.json
-a----       03/09/2018     03:13            719 package.json
-a----       03/09/2018     03:13            363 README.md
```

Let's take a look at each of these files and directories.

### README.md

Your Readme file, add information about your library here.

### LICENSE

The license of your library. If you picked a fairly common license in the `init` command this file should have the license text auto generated. If not make sure to fill it in!

### CHANGELOG.md

Changelogs & adhering [Semantic Versioning](http://semver.org/spec/v2.0.0.html) are really important for libraries. Your users need to know what changed, and if it's a breaking change. You'll either need to update your changelog manually or find a tool to generate it for you.

### .gitignore

We put some default contents into the gitignore. Feel free to edit it to your desire. Keep in mind though that build output and dependencies do not belong in the repository.

### package.json & package-lock.json

Your package files used by NPM. Refer to the NPM documentation for more details: https://docs.npmjs.com/files/package.json

Most of these files and directories should be self explanatory. One important directory is `/example`: This can either be your playground of testing your features, or a full fledged demo your your users. Since it is a create-react-app you can find documentation about it here should you intend to do something advanced with it: https://github.com/facebook/create-react-app

## Hello World!

Let's see how fast we can get a "Hello World" on our screen. Let's edit our src/index.js file and insert the following code into it:










---

You can also open the CLI without any arguments to enter a REPL mode:

```
$ create-react-prototype
```

