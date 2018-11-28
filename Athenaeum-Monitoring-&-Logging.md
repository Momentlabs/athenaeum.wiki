# 
# Jupyterhub Monitoring & Logging
## Jupyterhub Logs
### Overview
JupyterHub uses the standard python `logging` [object](https://docs.python.org/3/library/logging.html). Since it uses the `tornado` [web framework](https://www.tornadoweb.org/en/stable/)it has to integrate with tornado's [logging](https://www.tornadoweb.org/en/stable/log.html), which is also implemented with python `logging`. 

In addition, JupyterHub will output some metrics to `statsd` [daemon](https://github.com/etsy/statsd) if configured.

### Log Configuration and Handlers
JupyterHub does its initial log configuration at `init_logging(self)` in the `Jupyterhub` class in `jupyterhub/app.py`. The base log is inherited from the `traitlits.config.Application`. 

JupyterHub users its own log formatter class `CoroutineLogForamter` defined in `jupyterhub/log.py` which does some scrubbing of messages for sensitive information and manages stack-traces in a co-routine context.

JupyterHub supports the ability to add log `Handlers` to the base logger. [Handlers](https://docs.python.org/3/library/logging.html#handler-objects) are the objects that are used to send records to a destination. A Handler is where the formatting configuration occurs as well. It doesn't seem like it's usually necessary to write your own Handler. Rather simple use and configure one of the existing [Handler classes](https://docs.python.org/3/library/logging.handlers.html#module-logging.handlers) for most cases. For example, if you're doing to send data to stderr, then the `StreamHandler` class will work. There is also a `SocketHandler` to send to a TCP socket. 

Finally, there are formatters and the ability to configure formatters. JSON formatters are probably the most interesting here. Unfortunately, the thing that is lacking in this part of JupyterHub configuration is a configuration parameter to dump raw JSON from the logs. An ideal implementation would probably use one of the existing JSON formatters and capture the scrubbing and coroutine traceback mods.










