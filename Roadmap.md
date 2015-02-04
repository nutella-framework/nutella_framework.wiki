## Phase 1
During this phase we will focus on getting off the ground. Having a basic version of the nutella framework and command line interface that takes care of creating new projects and running them. The goal of this phase is to have a basic connection between the nutella framework and all the bots and interfaces and start sketching the nutella libraries.

### Milestone 1 - Basic nutella
1. ~~Develop basic nutella command line interface~~
1. ~~Develop basic commands to start/stop projects~~
1. ~~Design basic nutella project and templates structure~~
1. ~~Develop basic mechanism to install templates~~

Completed on 8/27/2014 with release of [nutella_framework gem](https://rubygems.org/gems/nutella_framework) version 0.1.0


### Milestone 2 - First complete nutella project
1. ~~Develop `simple-ruby-mqtt-client`~~
1. ~~Use 1 to develop `nutella_lib.rb` for bots-side of nutella app~~
1. ~~Use 2 to develop/refine `basic-ruby-bot`.~~
1. ~~Develop `simple-js-mqtt-client`~~
1. ~~Use 4 to develop `nutella_lib.js` for interface-side of nutella app~~
1. ~~Use 5 to develop `basic-js-interface`.~~
1. ~~Run 3 and 6 using nutella in order to test the nutella command line and the communication between components.~~
1. Write tutorial on how to use nutella to create and run a new project

### Milestone 3 - roomquake
1. ~~Develop a RoomQuake bot~~
1. ~~Develop a roomquake dashboard~~


## Phase 2
Once we have a basic communication infrastructure in place we can start developing the higher level functions. The goal of this phase is to have a basic implementation of all parts of the nutella protocol and libraries.

### Milestone 0.4 - Logging
1. Create a framework logging bot. Collects logs from all actors and handles the storing and retrieval/filtering. 
1. Create a framework logging filtering interface. Provides an interface that allows you to analyze and filter logs in real time.
1. Add logging support to nutella client libraries. Broadcasts logs to the right channels so that the bot can collect them and store them.
1. Provide facilities to generate and handle requests and to publish and subscribe to channels.

### Milestone 0.5 - Monitoring
1. Develop a framework monitoring bot that stores the piping of the whole application (who's subscribed to what) and which actors are alive and which are not. (We'll have to see if we can tap into the ping built into MQTT or if we have to run our own.)
1. Develop a framework monitoring interface/dashboard where we can see which actors are alive/connected and where you can specify actions in case of failure. This interface should also show the piping of the whole application.
1. Add support to nutella client libraries to send out ping messages and notify when they subscribe.

### Milestone 0.6 - RoomPlaces
1. Develop a framework bot that stores the position of all resources and the classroom configuration.
1. Develop a framework interface to specify the classroom configuration and tracked resources.
1. Add support to nutella client libraries for location. Setting and retrieving of location, via subscription or not. Access to room configuration.

### Milestone 0.7 - RoomCast
1. Develop a framework bot that stores what application is running in which display
1. Develop the interface running on each display (possibly an extension of the current nutella main interface) that provides "display login" functionality and allows to launch applications passing then the screen id. 
1. Add support to nutella client libraries for screen id so that people can display different content based on this parameter.
1. Develop admin interface that shows what is running on each display and allows for parental control.

### Milestone 0.8 - Overarching narrative
1. Develop a framework interfaces that allows to specify the narrative for each project. We need to have primitives in there that allow to specify the evolution of the story like in a choose your own adventure book (e.g. forks, subplots,...)
1. Develop a framework bot that stores the plot for each project
1. Add support for narrative phases in nutella libraries.


## Miscellanea
1. Update the MQTT clients to make them resilient to disconnects. Anything above the mqtt clients doesn't have to worry about being connected, they are going to be. Period.
1. Finalize the nutella libraries to support multiplexing of req/res and pub/sub on the same channel and sync/async, whenever permitted by the language.
1. Support FULLY: Ruby, Swift, JavaScript (web & node), Java.
1. All of these taken together should provide stable core functionalities on top of which we can build


## Phase 3
The goal of this phase is to use nutella to implement a series of applications to test and refine its functionality.

###  wallcology
1. TBD

###  helioroom
1. TBD

### the hunger games
1. TBD
1. Develop a dashboard for configuration!
