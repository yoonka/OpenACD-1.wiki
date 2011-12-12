Subscribes to agent events and stores trend data in a round-robin database for graphing.

**Warning** This is an experimental module that has not been maintained.  The documentation and implementation is here for historical and example purposes only.

# Description

When enabled, cpx_monitor_grapher subscribes to agent events from cpx_monitor and stores utilization information in a round-robin database for the past 15 minutes, past hour, and past 8 hours.  Every minute, a graph is generated based on the round-robin data.

Rrd directory is the directory the round-robin databases are stored in; it defaults to ./rrd.  Image Directory is the directory the images are stored in; it defaults to ./.

# Future Improvements

* Move module to its own plugin
* Use records generated from protobufs for agent events instead of cpx_monitor generated proplists.

Back to [[Configuring Modules]]