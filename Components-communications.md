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


## `R <-> R` communications
## `R <-> A` communications

## `R <-> F` communications


# Application level components

# Framework level components