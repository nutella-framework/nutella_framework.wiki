The nutella command line interface is used to create, run and interact with nutella projects. The general syntax to do this is: `nutella <command> <parameters>. In this page we are going to provide a detailed description of all available commands implemented at the moment.

### new
This command is used to create new projects. To use


## Additional commands
In addition to commands used to interact with projects, nutella provides a set of additional commands that allow to interact with nutella itself.

# help
Displays a list of all commands and a brief description of their purpose.

# checkup
By running `nutella checkup` you can verify that all the dependencies required by nutella have been installed. In the future this command will also take care of installing missing dependencies but for now this is it.

# broker
This command allows to interact with the [MQTT broker](http://en.wikipedia.org/wiki/MQTT) that nutella uses for all its communications. 
- `nutell broker` will print out the name of the broker being used at the moment. `localhost` means that nutella is using the internal broker that ships with the framework. `[running]` means that the broker is (surprise!) running and `[stopped] means that the broker is (surprise again!) stopped.
- `nutella broker set <broker hostname>` Sets the hostname of the broker to be used by nutella. Setting the hostname to `localhost` will 
- `nutella broker start` Starts the broker
- `nutella broker stop` Stops the broker

