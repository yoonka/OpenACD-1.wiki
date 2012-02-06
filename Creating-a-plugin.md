OpenACD supports plugins in the form of erlang applications.  While plugins can be any erlang application, common purposes are data exporters, new media types, or agent endpoints.

# Installing

A plugin is installed by placing the primary plugin application and all applications it depends on in OpenACD's plugins directory.  OpenACD can then load the plugin, start any dependencies that are not already running, and finally start the plugin using application:start/1.  For example, the [oacd_hop plugin](https://github.com/OpenACD/oacd_hop) requires the rabbit_common and amqp_client applications in addition to kernel, stdlib, and 'OpenACD'.  All 3 applications (oacd_hop, rabbit_common, amqp_client) are placed in the plugins directory.  Kernel and stdlib are part of the standard erlang distribution, and OpenACD is itself, therefore they do not need to be in the plugins directory.

Once installed, the plugin can be loaded and starting either using the web interface or from the shell using cpx:load_plugin/1.  When OpenACD loads a plugin, it will read the application description.  Any dependencies not already running are started using application:start/1.  Finally, the plugin application is started using application:start/1.

If OpenACD is not running, create a link in the plugins directory to the app file of the plugin applicatoin.  OpenACD will scan the plugins directory on start up, and start any plugins it finds corresponding to a *.app file.  You can then unload the plugin as usual, and reload it.

# Adding a new media type

OpenACD expects any media that needs to interface with queues and agents to implement the gen_media behavior.  a gen_media acts in may respects like a gen_server, however it has some functions to handle specific cases such as ringing an agent, or leaving queue.  It also handles CDR messages for you.

Besure to read through the generated documentation, and view the existing medias of freeswitch, email, and dummy_media to see examples of how medias work.

# Adding an agent endpoint

While there's no strict structure to adding agent endpoints, the existing web and tcp listeners work in primarily the same manner.  There is a process that listens for new connections and handles login.  When an agent logs in, a new process is created that the underlying agent fsm and agent channels send messages to.

# data exporters

cpx_monitor takes messages from any source and sends them to subscribers.

# Integration Points

Version 2 introduces much better plugin support.  This is achieved primarily through hooks.  Plugins can register a hook function using cpx_hooks to be called for a particular trigger.  A trigger can either gather all the responses, or just return the first responding hook.  See the generated documentation for which modules cause which triggers.