Nutella has three types of components: run (R), application (A) and framework (F). Let's see how they communicate with each other.

# Run level components
Run level components exist within the context (or scope) of a single run. A run is meant to represent an instance of an application running in a certain classroom at a certain moment. Each run level component is initialized with `app_id`, `run_id`, `component_id`. You can optionally set a `resource_id` which is used to identify on which resource a certain interface is running. This is the most common type of component and is addressed by the simple APIs that we designed already. 

- `publish(channel, message)` publishes to `/nutella/app_id/run_id/channel` the message will have a `from` set to `app_id/run_id/component_id/[resource_id]`
- `subscribe(channel, cb(message, from)) subscribes to `/nutella/app_id/run_id/channel`. The from will be set to something different, depending which type of component sent the message (more on this later).
- `request(channel, request)`
- `handle_requests(channel, callback(request, component_id, resource_id))`

# Application level components
Application level components exists within the context (or scope) of a single application. All runs of a certain application could potentially reference components at the application level. Let's see what communication facilities nutella makes available to application level components.
- `publish (channel, [run_id], message)` publishes to `/nutella/app_id/+/channel` by default and to `/nutella/app_id/run_id/channel` if the `run_id` is specified. What this means is that, by default, application level components publish to all instances

# Framework level components

# From field
As we have seen, each component type, framework, application or run, set the from field to something different. Let's recap:
- Run level components: `run::app_id/run_id/component_id/[resource_id]`
- Application level components: `app::app_id/component_id/[resource_id]`
- Framework level components: `framework::component_id/[resource_id]`

`run`, `app` and `framework` are fixed strings that are used to disambiguate the type of components. _Maybe we don't need to make this explicit?_

# Application level components

# Communication matrix
This matrix summarizes how communication between different components at different levels happens.

## `R <-> R` communications
On R level channels. Uses the standard APIs, as we have them right now.

## `A <-> A` communications
On A level channels. Uses application level APIs that publish, subscribe, request and handle requests on application level channels. 

## `F <-> F` communications
On F level channels. Uses framework level APIs that publish, subscribe, request and handle requests on framework level channels. 

## `A <-> F` communications
On A level channels. 

## `R <-> A` communications
On R level channels.

## `R <-> F` communications
On R level channels.
F needs to use framework level APIs to down-class to R and subscribe, publish, request and handle requests on R level channels. Down-class happens via app_id and run_id which are available to the framework bots via the framework level APIs (a.k.a. Runlist wrapper).


# Notes
- Framework > App > run. You can always go down the encapsulation, not up. Therefore if a framework level bot wants to communicate with a run level bot it has to do it at the run level.
- Run and app are always passed to framework bots. Encapsulate the most common operations (pub/sub) into a framework level APIs that ship with nutella so that Framework bots can use them with `require_relative`. This will preserve the encapsulation of apps. And what about the framework level interfaces???? How do they communicate with the framework bots? Can we ship those with nutella too? Yep...
- Within apps, it's the designer responsibility to use app-level APIs properly.
- Channels hierarchy. Channels, not from. Channel is the level 
```
/nutella/<framework_channel> (must be different than 'apps')
/nutella/apps/<app_channel> (must be different than 'runs')
/nutella/apps/runs/<run_channel> (no restriction of name)
```
Framework channels are used by framework level components to communicate with each other. They are only accessible to framework level APIs. 
Application channels are used by application level components to communicate with each other. They are accessible via framework level APIs and application level APIs.
Run channels are used by run level bots to communicate with each other. They are accessible to framework level APIs, application level APIs and run level APIs.