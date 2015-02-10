This page describes the nutella protocol together with some guidelines for designing language-specific libraries that implement the protocol. The nutella protocol is composed of a core and several modules that implement specific functionalities. 

**Note 1: At the moment of writing we are looking to fully support Ruby, JavaScript and Swift** 

_Note 2: Portion of this specification written in italic are not yet finalized so take them with a grain of salt_


# Core nutella API
The core nutella API allows developers to configure a set of parameters that are used by all the other protocol modules.
```
nutella.init( broker_hostname, run_id, component_id )
```
The first thing someone using a nutella library needs to do is to call the `init` method to initialize the nutella library, connect to the MQTT broker, set the `run_id` and the `component_id`. Depending on the language and the platform the the values of these parameters can be retrieved in different ways. So far we have three possible scenarios: 

* For bots, the `broker_hostname` and the `run_id` are passed as command line parameters while the component_id is the name of the bot itself (extracted from the folder name). 
* _For web interfaces, all the parameters are passed as query parameters either by the main interface or by the RoomCast app skeleton._ 
* _For native interfaces, all the parameters are passed either as query parameters in the custom URL scheme, or by the roomCast app skeleton._

```
nutella.set_resource_id( resource_id ) # for us Ruby lovers
nutella.setResourceId(resourceId) # for all of you JavaScript fans
```


***
# nutella protocol modules
Now that we covered the core nutella APIs we can dive into the specific modules.

* [nutella.net](nutella-protocol#nutellanet)
* [nutella.persist](nutella-protocol#nutellapersist)
* [nutella.log](nutella-protocol#nutellalog)
* [nutella.location](nutella-protocol#nutellalocation)

# nutella.net
This module handles all the communication
nutella offers both a pull strategy to retrieve information (i.e. request/response) and a push strategy (i.e. publish/subscribe). 

## Methods in nutella.net
Each nutella.net library should offer the following methods (whenever possible):

1. `subscribe(channel, callback(message, component_id, resource_id))`
1. `subscribe(filter, callback(message, channel, component_id, resource_id))`
1. `unsubscribe(channel/filter)`
1. `publish(channel, message)`
1. `sync_request(channel, request)`
1. `async_request(channel, request, callback(response))`
1. `handle_requests(channel, callback(request, component_id, resource_id))`

All the methods handle messages in an _asynchronous_ way, except for `synch_request` that does not. This doesn't mean that the methods themselves are asynchronous. For instance, `subscribe(channel, callback(message))` will register a callback that will be asynchronously fired whenever a message is received. However the method itself could be synchronous or asynchronous, meaning that `subscribe` could not return until the subscription is successful or it could return immediately and fire a callback whenever the subscription completes successfully.  

The language specific library should follow the behavior that is customary in the language but should strive to support the sets of methods described above.

## Channels
One of the goals of the nutella library is to isolate each run from the others. This means that whenever calling one of the methods above, nutella will pad the specified `channel` with the `run_id`. For instance, if in my bot code I call:
```ruby
subscribe( "my_channel", lambda{|message| # Do something with message}
```
nutella will actually subscribe to channel "my_run_id/my_channel" in order to keep all the communication isolated by `run_id`. This has also the advantage that, if I want to listen to all the channels in a run, all I have to do is subscribe to channel `my_run_id/#`.

## Messages formats
All messages are in JSON. The protocol imposes minimal mandatory fields. For the request/response portion, the protocol specifies the following fields:

Requests 
```json
{
  "id": "req_res_id",
  "from": "client_id", 
  "type": "request", 
  "payload": {}
}
```
and responses
```json
{
  "id": "req_res_id",
  "from": "client_id", 
  "type": "response", 
  "payload": {}
}
```

Where `req_res_id` must be a unique-ish string or a number among the request/response pair. `req_res_id` is shared among the request/response pair and is the way request and response messages are paired together. `client_id` is the unique-ish identifier of the MQTT client. `type` can only be either `request` or `response`. Finally, each request can (optionally) carry a `payload` that can be an arbitrary [JSON value](http://www.json.org/).

Publish
```json
{
  "from": "client_id", 
  "type": "publish",
  "payload": {}
}
```
where `client_id` is the unique-ish identifier of the MQTT client and payload is an optional payload that can be an arbitrary [JSON value](http://www.json.org/). 


# nutella.persist
TODO

# nutella.log
TODO

# nutella.location
TODO

# nutella.???
TODO