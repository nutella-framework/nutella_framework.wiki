The nutella protocol is composed of a core and several modules that implement specific functionalities. This page describes the nutella protocol together with some guidelines for designing language-specific libraries that implement the protocol. It's important to point out that each language specific nutella library, should follow the style and the conventions that are customary in that specific language while striving to implement all the APIs outlined here and maintaining consistency across languages.

**Note 1: At the moment of writing we are looking to fully support Ruby ([nutella_lib.rb](https://github.com/nutella-framework/nutella_lib.rb)), JavaScript ([nutella_lib.js](https://github.com/nutella-framework/nutella_lib.js)) and Swift ([nutella_lib.swift](https://github.com/nutella-framework/nutella_lib.swift))** 

_Note 2: Portion of this specification written in italic are not yet finalized so take them with a grain of salt_


# Core nutella API
The core nutella API allows developers to configure a set of parameters that are used by all the other protocol modules.
```
nutella.init(run_id, broker_hostname, component_id )
```
The first thing someone using a nutella library needs to do is to call the `init` method to initialize the nutella library, connect to the MQTT broker, set the `run_id` and the `component_id`. Depending on the language and the platform the the values of these parameters can be retrieved in different ways. So far we have three possible scenarios: 

* For bots, the `run_id` and `broker_hostname` are passed as command line parameters while the component_id is the name of the bot itself (extracted from the folder name). 
* _For web interfaces, all the parameters are passed as query parameters either by the main interface or by the RoomCast app skeleton._ 
* _For native interfaces, all the parameters are passed either as query parameters in the custom URL scheme, or by the roomCast app skeleton._

```
nutella.set_resource_id( resource_id ) # for us Ruby lovers

nutella.setResourceId(resourceId) // for all of you JavaScript fans
```
This method is used to set the resource_id whenever a component has multiple instances. For instance, an interface could be running at the same time on multiple resources (i.e. devices). Each one of them needs to be identified by other components in order to manage proper communication.

# nutella protocol modules
Now that we covered the core nutella APIs we can dive into the specific modules.

* [nutella.net](nutella-protocol#nutellanet)
* [nutella.net.bin](nutella-protocol#nutellanetbin)
* [nutella.log](nutella-protocol#nutellalog)
* [nutella.persist](nutella-protocol#nutellapersist)
* [nutella.store](nutella-protocol#nutellastore)
* [nutella.location](nutella-protocol#nutellalocation)

# nutella.net
This module handles all the communication of a certain component with the rest of the application. nutella offers both a pull strategy to retrieve information (i.e. request/response) and a push strategy (i.e. publish/subscribe). 

## APIs
1. `nutella.net.subscribe(channel, callback(message, component_id, resource_id))`
1. `nutella.net.subscribe(filter, callback(message, channel, component_id, resource_id))`
1. `nutella.net.unsubscribe(channel/filter)`
1. `nutella.net.publish(channel, message)`
1. `nutella.net.sync_request(channel, request)`
1. `nutella.net.async_request(channel, request, callback(response))`
1. `nutella.net.handle_requests(channel, callback(request, component_id, resource_id))`

All the methods handle messages in an **asynchronous** way, except for `synch_request` that does not. This doesn't mean that the methods themselves must be asynchronous. For instance, `nutella.net.subscribe` will register a callback that will be asynchronously fired whenever a message is received. However the method itself could be synchronous or asynchronous, meaning that `subscribe` could not return until the subscription is successful or it could return immediately and fire a callback whenever the subscription completes successfully. nutella doesn't impose any restrictions on this.  

## Channels
One of the goals of the nutella library is to isolate each run from the others. This means that whenever calling one of the methods above, nutella will "pad" the specified `channel` with the `run_id`. For instance, if in my bot code I call:
```ruby
subscribe( "my_channel", lambda do |message| 
  do_something_with( message )
end)
```
nutella will actually subscribe to channel "run_id/my_channel" in order to keep all the communication of this run isolated from all other runs. This has also the advantage that, if I want to listen to all the channels in a run, all I have to do is subscribe to channel `my_run_id/#`.

## Messages formats
All messages are in JSON. The protocol imposes minimal mandatory fields. 

### Pull strategy (i.e. request/response)
A request will look something like this:
```json
{
  "id": "req_res_id",
  "from": "component_id/resource_id",
  "type": "request",
  "payload": {
    "user": "defined",
    "key-value": "pairs"
  }
}
```
and a response to the previous request, something like this:
```json
{
  "id": "req_res_id",
  "from": "component_id/resource_id", 
  "type": "response", 
  "payload": {
    "user": "defined",
    "key-value": "pairs"
  }
}
```

Where `id` must be a unique-ish string or a number that is used to identify the request/response pair. This is the way a client will know which response matches which request. `from` is composed of two portions: the `component_id` followed, if it exists, by the `resource_id`. This way of identifying the sender of a message has been borrowed from [XMPP and its resourcepart](http://tools.ietf.org/html/rfc6122#section-2.4). The `resource_id` portion of the from is optional. `type` can only be either `request` or `response` and it is self explanatory. Finally, each request can (optionally) carry a `payload` that can be an arbitrary [JSON value](http://www.json.org/).

### Push (i.e. publish/subscribe)
A publish will look something like this:
```json
{
  "from": "component_id/resource_id", 
  "type": "publish",
  "payload": {
    "user": "defined",
    "key-value": "pairs"
  }
}
```
`from` and `payload` follow the same rules of request and response above, while `type` is always `publish`.

# nutella.net.bin
This is the binary files counterpart of `nutella.net`. It implements methods that are similar to the ones in `nutella.net` but allow binary files (i.e. images, videos, audio and any arbitrary file) to be transferred between components.

1. `nutella.net.bin.subscribe(channel, callback(file_url, metadata)`
1. `nutella.net.bin.subscribe(filter, callback(file_url, channel, metadata))`
1. `nutella.net.bin.unsubscribe(channel/filter)`
1. `nutella.net.bin.publish(channel, binary_file, metadata)`

The first thing to notice is the absence of requests. The reason for this is that we couldn't find a suitable use case for them so we decided to leave them out.

The second thing to notice is that publish and subscribe are not "symmetrical" anymore. Publish takes a `binary_file` as an input while the callback in subscribe takes a `file_url`. This might change in the future since it was heavily inspired by the web but, native applications, might need a way of downloading the file in addition to uploading it. The other challenge the still needs to be solved is how to indicate what type of resource each URL corresponds to but that might be the place where metadata becomes helpful. 

# nutella.log
The nutella log APIs are definitely nothing crazy-original.

1. `nutella.log.debug(message, [code])`
1. `nutella.log.info(message, [code])`
1. `nutella.log.success(message, [code])`
1. `nutella.log.warn(message, [code])`
1. `nutella.log.error(message, [code])`

The `code` is a numeric code similar to the one used in [HTTP](http://tools.ietf.org/html/rfc7231#section-6) that is optional in all logging APIs and should help application designers better debug their applications. The applications designers are free to specify and use whatever `code` they think is more appropriate.

In each implementation of `nutella_lib.*`, the role of these APIs is to wrap the logging facilities provided by the language and to ship a copy of each message to the `logs` channel. This is done to centralize the analysis and filtering of logs generated by all components of the application. For instance, if in a javascript application i call
```javascript
nutella.log.info('Something happened here!', 12345);
```
what will happen is that: first, my console will look something like this

[[image_console_log.png | height = 80px]]

and a message will be published to the `logs` channel that looks something like this
```json
{
    "type": "info",
    "message": "Something happened here!",
    "code": 12345
}
```

Finally, Whenever you are printing to a Command Line Interface it would be nice to follow this color scheme.

[[image_logs_colors.png | height = 100px]]

# nutella.persist
This module of the protocol deals with storage data storage for bots while `nutella.store` helps designers of interfaces deal with their data.

Support files natively but has mongo extension

**Work in progress**

# nutella.store
This module provides all the facilities to store data to designers of interfaces. These APIs together with the right bot make up a very simple "data storage bot" that is available to interface designers. 


# nutella.location
TODO 