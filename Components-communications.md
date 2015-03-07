# Component types
Nutella has three types of components: run (R), application (A) and framework (F). Let's see how they communicate with each other but first let's review the characteristics of each one of them.

## Run level components
Run level components exist within the context (or scope) of a single run. A run is meant to represent an instance of an application running in a certain classroom at a certain moment. Each run level component is initialized with `app_id`, `run_id`, `component_id`. You can optionally set a `resource_id` which is used to identify on which resource a certain interface is running. This is the most common type of component and is addressed by the simple APIs that we designed already. 

## Application level components
Application level components exist within the context (or scope) of a single application. All runs of a certain application could potentially reference the same component at the application level. This also means that application level components need to be able to address multiple run level components individually if they need to. Moreover, application level components need to communicate among each other. Each application level component is initialized with `app_id` and `component_id` and, optionally, `resource_id`.

## Framework level components
Framework level components exist within the context (or scope) of a the whole nutella framework. All applications and all runs of a certain application could potentially reference the same component at the framework level. This also means that framework level components need to be able to address multiple application level and run level components if they need to. Of course framework level components need to communicate with other framework level components. Each framework level component is initialized with `component_id` and, optionally, `resource_id`.



# Channels hierarchy
The key to enabling components at different level to communicate with each other is to organize MQTT channels hierarchically in order to keep framework, application and run context fully separated. We define three categories of channels: framework level, application level and run level. Framework level channels are hierarchically at a higher level than application level channels which are, in turn, at an higher level than run level channels. Therefore `framework > application > run`.
- Run level channel: `/nutella/<framework_channel>` (`framework_channel` must be different than the string `apps`)
- Application level channel: `/nutella/apps/<app_id>/<app_channel>` (`app_id` must be different than the string 'runs' and `app channel` must be different than `runs`)
- Framework level channel: `/nutella/apps/<app_id>/runs/<run_id>/<run_channel>` (no restriction of name)

`apps` and `runs` are fixed strings.

Framework channels are used by framework level components to communicate with each other. They are only accessible to framework level APIs. Application channels are used by application level components to communicate with each other. They are accessible via framework level APIs and application level APIs. Run channels are used by run level bots to communicate with each other. They are accessible to framework level APIs, application level APIs and run level APIs.

Note how: Framework level APIs can communicate at the framework, application and run level. Application level APIs can communicate at the application and run level. Run level APIs can only communicate at the run level.



# From field
When a message is sent from a certain API level it will have a `from` field that identifies the level of the component that sent it and the unique identified of that component. Let's recap:
- Message sent from a run level component: `run::app_id/run_id/component_id/[resource_id]`
- Message sent from an application level component: `app::app_id/component_id/[resource_id]`
- Message sent from a framework level component: `framework::component_id/[resource_id]`

`run`, `app` and `framework` are fixed strings.



# Communication matrix
This matrix summarizes how communication between different components at different levels happens.

### `R <-> R` communications
Happen on R level channels. 

Uses the run level APIs that publish, subscribe, request and handle requests on run level channels. 
### `A <-> A` communications
Happen on A level channels. 

Uses application level APIs that publish, subscribe, request and handle requests on application level channels. 

### `F <-> F` communications
Happen on F level channels. 

Uses framework level APIs that publish, subscribe, request and handle requests on framework level channels. 

### `A <-> F` communications
Happen on A level channels. 

Application components simply use application level APIs. 

Framework level components use framework level APIs down-graded to application level channels. They do this by setting `app_id` which allows to address individual application components. 

### `R <-> A` communications
Happen on R level channels.

Run components simply use run level APIs. 

Application level components use application level APIs down-graded to run level channels. They do this by setting `run_id` which allows to address individual run components.

### `R <-> F` communications
Happen on R level channels.

Run components simply use run level APIs.

Framework components need to use framework level APIs down-graded to run level channels. They do this by setting both `app_id` and `run_id` wich allow to address individual run components. 



# APIs
All the APIs here use `snake_case` (as it's customary in Ruby) but can be easily adapted to `camelCase` (as it is customary in JavaScript). Run level and application level APIs are shipped in `nutella_lib` while framework level APIs are only available in Ruby and are shipped with the framework itself. Also, for brevity, we don't include both synchronous and aynchronous requests, but only the last one.

## Run level APIs
Run level APIs provide access the following methods: 

### Main library
- `init(broker, app_id, run_id, component_id)`. Initializes component and nutella library.
- `set_resource_id(resource_id)`. Sets the resource id.

### Net
- `publish(channel, message)`. Publishes `message` to the run level channel `/nutella/apps/app_id/runs/run_id/channel`. 
- `subscribe(channel, cb(message, from))`. Subscribes to the run level channel `/nutella/apps/app_id/runs/run_id/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request(channel, request, cb(response))`. Makes a request to the run level channel `/nutella/apps/app_id/runs/run_id/channel`. 
- `handle_requests(channel, callback(request, from))`. Handles requests on the run level channel `/nutella/apps/app_id/runs/run_id/channel`. 



## Application level APIs 
Application level APIs provide access the following methods: 

### Main library
- `init(broker, app_id, component_id)`. Initializes component and nutella library.
- `set_resource_id(resource_id)`. Sets the resource id.

### Net (application level)
- `publish_to_app(channel, message)`. Publishes `message` to the app level channel `/nutella/apps/app_id/channel`. 
- `subscribe_to_app(channel, cb(message, from))`. Subscribes to the app level channel `/nutella/apps/app_id/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_app(channel, request, cb(response))`. Makes a request to the app level channel `/nutella/apps/app_id/channel`. 
- `handle_requests_on_app(channel, callback(request, from))`. Handles requests on the app level channel `/nutella/apps/app_id/channel`. 

### Net (down-graded to run level)
- `publish_to_run(run_id, channel, message)`. Publishes `message` to the run level channel `/nutella/apps/app_id/runs/run_id/channel`.
- `subscribe_to_run(run_id, channel, cb(message, from))`. Subscribes to the run level channel `/nutella/apps/app_id/runs/run_id/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_run(run_id, channel, request, cb(response))`. Makes a request to the run level channel `/nutella/apps/app_id/runs/run_id/channel`.
- `handle_requests_on_run(run_id, channel, callback(request, from))`. Handles requests on the run level channel `/nutella/apps/app_id/runs/run_id/channel`.

### Net (down-graded to run level) broadcasting methods
- `publish_to_all_runs(channel, message)`. Publishes `message` to the same run level channel (`/nutella/apps/app_id/runs/+/channel`) for all `run_id`s.
- `subscribe_to_all_runs(channel, cb(message, from))`. Subscribes to the same run level channel (`/nutella/apps/app_id/runs/+/channel`) for all `run_id`s. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_all_runs(channel, request, cb(response))`. Makes a request to the same run level channel (`/nutella/apps/app_id/runs/+/channel`) for all `run_id`s.
- `handle_requests_on_all_runs(channel, callback(request, from))`. Handles requests to the same run level channel (`/nutella/apps/app_id/runs/+/channel`) for all `run_id`s.



## Framework level APIs 
Framework level APIs provide access the following methods: 

### Main library
- `init(broker, component_id)`. Initializes component and nutella library.
- `set_resource_id(resource_id)`. Sets the resource id.

### Net (framework level)
- `publish_to_f(channel, message)`. Publishes `message` to the framework level channel `/nutella/channel`. 
- `subscribe_to_f(channel, cb(message, from))`. Subscribes to the framework level channel `/nutella/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_f(channel, request, cb(response))`. Makes a request to the framework level channel `/nutella/channel`. 
- `handle_requests_on_f(channel, callback(request, from))`. Handles requests on the framework level channel `/nutella/channel`. 

### Net (down-graded to app level)
- `publish_to_app(app_id, channel, message)`. Publishes `message` to the app level channel `/nutella/apps/app_id/channel`. 
- `subscribe_to_app(app_id, channel, cb(message, from))`. Subscribes to the app level channel `/nutella/apps/app_id/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_app(app_id, channel, request, cb(response))`. Makes a request to the app level channel `/nutella/apps/app_id/channel`. 
- `handle_requests_on_app(app_id, channel, callback(request, from))`. Handles requests on the app level channel `/nutella/apps/app_id/channel`. 

### Net (down-graded to app level) broadcasting methods
- `publish_to_all_apps(channel, message)`. Publishes `message` to the same app level channel (`/nutella/apps/+/channel`) for all `app_id`s.
- `subscribe_to_all_apps(channel, cb(message, from))`. Subscribes to the same app level channel (`/nutella/apps/+/channel`). The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)) for all `app_id`s.
- `request_to_all_apps(channel, request, cb(response))`. Makes a request to the same app level channel (`/nutella/apps/+/channel`) for all `app_id`s.
- `handle_requests_on_all_apps(channel, callback(request, from))`. Handles requests on the same app level channel (`/nutella/apps/+/channel`) for all `app_id`s.

### Net (down-graded to run level)
- `publish_to_run(app_id, run_id, channel, message)`. Publishes `message` to the run level channel `/nutella/apps/app_id/runs/run_id/channel`.
- `subscribe_to_run(app_id, run_id, channel, cb(message, from))`. Subscribes to the run level channel `/nutella/apps/app_id/runs/run_id/channel`. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_run(app_id, run_id, channel, request, cb(response))`. Makes a request to the run level channel `/nutella/apps/app_id/runs/run_id/channel`.
- `handle_requests_on_run(app_id, run_id, channel, callback(request, from))`. Handles requests on the run level channel `/nutella/apps/app_id/runs/run_id/channel`.

### Net (down-graded to run level) broadcasting methods
- `publish_to_all_runs(channel, message)`. Publishes `message` to the same run level channel (`/nutella/apps/+/runs/+/channel`) for all `run_id`s.
- `subscribe_to_all_runs(channel, cb(message, from))`. Subscribes to the same run level channel (`/nutella/apps/+/runs/+/channel`) for all `run_id`s. The `from` parameter in the callback is a hash (i.e. object in JavaScript, Hash in Ruby, HashMap in Java,...) containing the type of component that sent the `message` and the fields of the `from` that are set (see [above](Components-communications#from-field)).
- `request_to_all_runs(channel, request, cb(response))`. Makes a request to the same run level channel (`/nutella/apps/+/runs/+/channel`) for all `run_id`s.
- `handle_requests_on_all_runs(channel, callback(request, from))`. Handles requests to the same run level channel (`/nutella/apps/+/runs/+/channel`) for all `run_id`s.



