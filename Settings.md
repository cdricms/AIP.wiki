# How does it work?

When installed you should have a settings.json created with all the settings ready to be set.
> _NOTE: If you do not have one, create it._

It should look like this:
```json
{
  "project_path": "The path of your main projects directory, ex: 'D:/.../'",
  "applications": [
    {
      "application": "name of the application (like react or flutter...)",
      "commands": [
        "ex: 'yarn create react-app .'",
        ""
      ],
      "path": "path of the application folder, like: 'React' (will be found in 'project_path/path')",
      "package_origin": "ex: 'package.json'",
      "packages": [
        "ex: 'uuid'",
        "ex: 'whatever'"
      ]
    }
  ],
  "version": "latest version",
  "gh_unauthorized": [],
  "editor": "Your favourite editor"
}
```
The `project_path` property should be set to your main projects folder. \
Like: /home/user/Documents/Projects on linux.\
Or: D:/Folder/Projects on Windows

> _NOTE: It is important to keep the paths with slashes and not backslashes even if you are on Windows._

The `applications` property contains all your applications. 
* The `application` property is the name of the framework, library, etc. This application name is the one which will be called in the terminal. 
* The `commands` property contains all the commands you want to execute when creating a project. 
* The `path` property is the path in which all your projects of this specific application will be created. 
* The `package_origin` property is where all your dependencies will be stored, for example for python: "requirements.txt".
* The `packages` property are all the packages you want installed.

The `gh_unauthorized` property contains all the applications you do not want to be asked to push on GitHub or not. Therefore it won't push them on GitHub, unless the framework you are using already does that, but then it has nothing to do with AIP. \
Also, if a framework, like react, inits a GitHub repository, I would suggest to put the application name in this unauthorized list. <br /> 
The `editor` property is simply the main editor you use.
> For VSCode, put "code". For Vim put: "vim", etc. 