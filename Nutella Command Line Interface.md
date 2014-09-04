The nutella command line interface is used to create, run and interact with nutella projects. The general syntax to do this is: `nutella <command> <parameters>. In this page we are going to provide a detailed description of all available commands implemented at the moment.

#### new
This command is used to create new projects.
- `nutella new <project_name>` will create a new folder `project_name` in the current folder and create all the files necessary to get you started.

#### install
This command is used to install templates into the current project. 
[Templates](Templates) are boilerplate code which simplifies the creation of new bots and interfaces. (see the [nutella glossary page](Nutella-glossary) for more details) What this command really does is simply to "copy" the template into the proper folder in the current project.
```
nutella install <template_name> [<destination_folder>]
```
Installs a template from the [nutella templates database](Templates#templates-database). Simply specify the name of the template. If the destination folder is specified the template will be copied inside that folder. Examples: `nutella install basic-ruby-bot` or, with destination folder, `nutella install basic-ruby-bot my-awesome-bot`
- `nutella install <template_folder>` Installs a template from a local file. Specify the absolute path of the  If the destination folder is specified the template will be copied inside that folder.
- `nutella install <template_git_repo>` If the destination folder is specified the template will be copied inside that folder.
Note: the `destination_folder` option is useful whenever you want to have multiple copies of a certain template in your project. This becomes handy if, for instance, we are trying to create two different bots from the same template. 

#### start

#### stop

#### runs

## Additional commands
In addition to commands used to interact with projects, nutella provides a set of additional commands that allow to interact with nutella itself.

#### help
Displays a list of all commands and a brief description of their purpose.

#### checkup
Used to verify that all the dependencies required by nutella have been installed. 
- `nutella checkup` will show you all the missing/installed dependencies with their version. In the future this command will also take care of installing missing dependencies but for now this is it.

#### broker
This command allows to interact with the [MQTT broker](http://en.wikipedia.org/wiki/MQTT) that nutella uses for all its communications. 
- `nutella broker` will print out the name of the broker being used at the moment. `localhost` means that nutella is using the internal broker that ships with the framework. `[running]` means that the broker is (surprise!) running and `[stopped] means that the broker is (surprise again!) stopped.
- `nutella broker set <broker hostname>` Sets the hostname of the broker to be used by nutella. Setting the hostname to `localhost` will trigger the use of the internal broker shipping with nutella.
- `nutella broker start` Starts the broker.
- `nutella broker stop` Stops the broker.
