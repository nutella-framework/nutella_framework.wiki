This page contains a bunch of ideas about nutella and its evolution

* Provide support for scalability. Nutella is designed to launch a number of different _runs_ for the same project with `nutella start <runid>. This is all cool and great except when we serve the runs via a website we'll need to have high availability and we'll need multiple instances of nutella with a load balancer in front of them. In order to keep them synched we'll need to use a shared DB of _runs_.

* Provide support for distribution of bots. Right now we are assuming all the bots are running in a single machine. What happens to bots running on a different device? We need to be able to provide some management facilities for those (and we will) but we are talking more something along the lines of running nutella in each one of these devices and running the command on one device will sync to a centralized (or distributed) DB. This will introduce quite a bit of complexity. This is very low priority at the moment.

* We need to provide a way to have "remote bots" which you can control in a way similar to ssh. Provide a set of nutella commands to do so.