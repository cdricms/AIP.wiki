# Create
The create command is called by writing `aip create` in the terminal and is followed by the folder name you want to create. \
This will create a folder inside your main projects directory, which is set in the settings.json file. \
It will also push, if you wish, on a new GitHub repository, it will be named after the folder name. You can set the repository `private` or `public`.
> _Note: It's important to have in the .env file your GitHub token._

If you have any applications set in the settings.json file, you can after the folder name write the name of the application.

> **Examples:**\
`aip create test` => test is the folder which will be created. \
`aip create test react` => react is a JavaScript framework, so if set properly in your settings.json file, this will create a react project in the right directory.

***
# Remove
The remove command is very similar to the [create](#create) command. It is called by writing `aip remove` followed by the folder name you want to remove. \
You will be asked if you are sure that you really want to remove this project. (Y/n) \
And then, if found, you will also be asked if you want to remove the corresponding repository, if they both share the same name.
> _Note: This command can be used to only remove a repository or a project on your local disk_

> **Examples:**\
`aip remove test` => If confirmed this will remove the projects folder in your local disk. \
`aip remove test react` => If the project is in an application's path it will be deleted there. 

***
# Projects folder
The projects folder command allows you to open directly your projects folder (obviously). It is called like so `aip pf`\
If you wish to list in the terminal all your projects contained in the main projects folder `aip pf -l` \
If you wish to open an application folder you can do so by writing `aip pf <application name>` \
If you wish to list all your projects from a certain application folder `aip pf <application name> -l`

***
# Repositories
The repositories command allows you to list all your repositories hosted on GitHub. \
To call it `aip repos` \
Your repositories listed will look like this: \
```
Test, Private: True
Test2, Private: False
```
***
# Settings
The settings command opens the settings.json file, so you can edit it. `aip settings`

***
# Source code
To open the source code from the terminal, write: `aip source`

***
# Unauthorized applications to push on GitHub
In your settings.json file, you can add applications in the "gh_unauthorized" property. This list will contain every application not authorized to push on GitHub. \
To see this list directly from the terminal you can write: `aip gh`

***
# AIP
The AIP command allows you to open the AIP GitHub repository. `aip aip`

***
# Upgrade
The upgrade command has to be fixed to be more reliable.