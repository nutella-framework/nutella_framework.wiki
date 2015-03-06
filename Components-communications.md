# Component types
Nutella has three types of components: run (R), application (A) and framework (F). Let's see how they communicate with each other but first let's review the characteristics of each one of them.

## Run level components
Run level components exist within the context (or scope) of a single run. A run is meant to represent an instance of an application running in a certain classroom at a certain moment. Each run level component is initialized with `app_id`, `run_id`, `component_id`. You can optionally set a `resource_id` which is used to identify on which resource a certain interface is running. This is the most common type of component and is addressed by the simple APIs that we designed already. 

## Application level components
Application level components exist within the context (or scope) of a single application. All runs of a certain application could potentially reference the same component at the application level. This also means that application level components need to be able to address multiple run level components individually if they need to. Moreover, application level components need to communicate among each other. Each application level component is initialized with `app_id` and `component_id` and, optionally, `resource_id`.

## Framework level components
Framework level components exist within the context (or scope) of a the whole nutella framework. All applications and all runs of a certain application could potentially reference the same component at the framework level. This also means that framework level components need to be able to address multiple application level and run level components if they need to. Of course framework level components need to communicate with other framework level components. Each framework level component is initialized with `component_id` and, optionally, `resource_id`.

# Channels hierarchy
The key to enablChannels in nutella are organizes hierarchically in order to keep framework, application and run context fully separated.
```
/nutella/<framework_channel> (must be different than 'apps')
/nutella/apps/<app_channel> (must be different than 'runs')
/nutella/apps/runs/<run_channel> (no restriction of name)
```
Framework channels are used by framework level components to communicate with each other. They are only accessible to framework level APIs. Application channels are used by application level components to communicate with each other. They are accessible via framework level APIs and application level APIs. Run channels are used by run level bots to communicate with each other. They are accessible to framework level APIs, application level APIs and run level APIs.

Note how it is always possible to go down the hierarchy but not up.

# From field
As we have seen, each component type, framework, application or run, set the from field to something different. Let's recap:
- Run level components: `run::app_id/run_id/component_id/[resource_id]`
- Application level components: `app::app_id/component_id/[resource_id]`
- Framework level components: `framework::component_id/[resource_id]`

`run`, `app` and `framework` are fixed strings that are used to disambiguate the type of components. _Maybe we don't need to make this explicit?_


# Communication matrix
This matrix summarizes how communication between different components at different levels happens.

## `R <-> R` communications
On R level channels. 

Uses the standard APIs, as we have them right now.

## `A <-> A` communications
On A level channels. 

Uses application level APIs that publish, subscribe, request and handle requests on application level channels. 

## `F <-> F` communications
On F level channels. 

Uses framework level APIs that publish, subscribe, request and handle requests on framework level channels. 

## `A <-> F` communications
On A level channels. 

Application components simply use application level APIs. Framework level components use framework level APIs to down-grade to application level channels. They do this by using `app_id` which is passed via the runlist and framework level APIs.

## `R <-> A` communications
On R level channels.

Run components simply use run level APIs. 

Application level components use application level APIs to down-grade to run level channels. They do this by using `run_id` which is accessible via application level APIs. (How?)

## `R <-> F` communications
On R level channels.

Run components simply use run level APIs.

Framework components need to use framework level APIs to down-class to R and subscribe, publish, request and handle requests on R level channels. Down-class happens via `app_id` and `run_id` which are available to the framework bots via the framework level APIs (a.k.a. Runlist wrapper).


# Run level APIs 
- `publish(channel, message)` publishes to `/nutella/app_id/run_id/channel` the message will have a `from` set to `app_id/run_id/component_id/[resource_id]`
- `subscribe(channel, cb(message, from)) subscribes to `/nutella/app_id/run_id/channel`. The from will be set to something different, depending which type of component sent the message (more on this later).
- `request(channel, request)`
- `handle_requests(channel, callback(request, component_id, resource_id))`

# Application level APIs 
- TODO
- `publish (channel, [run_id], message)` publishes to `/nutella/app_id/+/channel` by default and to `/nutella/app_id/run_id/channel` if the `run_id` is specified. What this means is that, by default, application level components publish to all instances

# Framework level APIs 
- TODO


# Notes
- Run and app are always passed to framework bots. Encapsulate the most common operations (pub/sub) into a framework level APIs that ship with nutella so that Framework bots can use them with `require_relative`. This will preserve the encapsulation of apps. And what about the framework level interfaces???? How do they communicate with the framework bots? Can we ship those with nutella too? Yep...
- Within apps, it's the designer responsibility to use app-level APIs properly.
