**Note: at the moment we are looking to fully support only Ruby (bots), JavaScript (bots/interfaces) and Swift (bots)**

This page describes what the nutella protocol is and some guideline for implementing it into language-specific libraries. The nutella protocol is composed of several modules:

* [nutella.net](nutella-protocol#nutellanet)
* [nutella.persist](nutella-protocol#nutella.persist)
* [nutella.log](nutella-protocol#nutellalog)
* [nutella.location](nutella-protocol#nutellalocation)

# nutella.net
nutella offers both a pull strategy to retrieve information (i.e. request/response) and a push strategy (i.e. publish/subscribe). 

## Methods in nutella.net
Each nutella.net library should offer the following methods (whenever possible):

1. `subscribe(channel, callback(message))`
1. `subscribe(filter, callback(message, channel))`
1. `unsubscribe(channel/filter)`
1. `publish(channel, message)`
1. `sync_request(channel, request)`
1. `async_request(channel, request, callback(response))`
1. `handle_requests(channel, callback(request))`

TODO Comment on how the sync/async depends from the language but these are the guidelines.

## Channels
One of the goals of the nutella library is to isolate each run from the others. This means that whenever calling one of the methods above, nutella will pad the specified `channel` with the `run_id`. For instance, if in my bot code I call:
```ruby
subscribe( "my_channel", lambda{|message| # Do something with message}
```
nutella will actually subscribe to channel "my_run_id/my_channel" in order to keep all the communication isolated by `run_id`. This has also the advantage that, if I want to listen to all the channels in a run, all I have to do is subscribe to channel `my_run_id/#`.

## Messages formats
All messages are in JSON. The protocol imposes minimal mandatory fields. For the request/response portion, the protocol specifies the following fields:

* Requests: `{"id":req_res_id,"from":"client_id", "type":"request", payload: {}}`
* Responses: `{"id":req_res_id,"from":"client_id", "type":"response", payload: {}}`

Where `req_res_id` must be a unique-ish string or a number among the request/response pair. `req_res_id` is shared among the request/response pair and is the way request and response messages are paired together. `client_id` is the unique-ish identifier of the client. `type` can only be either `request` or `response`. Finally, each request can (optionally) carry a `payload` which can be an arbitrary JSON object.

* Publish: `{"from":"client_id", "any":"other", "key":"value", "pair": "you", "would":"like"}`

Messages sent with publish only require the `client_id`.


# nutella.persist
TODO

# nutella.log
TODO

# nutella.location
TODO

# nutella.???
TODO