OpenACD was designed with clustering in mind.  A cluster is a group of running OpenACD Nodes which expose queues, agents, and medias to each other.  If a node in the cluster fails (such as a hardware fault), the other two nodes will continue to function normally.  When the node recovers, it will seamlessly re-integrate.

Take a look at the `gen-cpx.config.sample`.  Near the top, there is this line:

    {nodes, [node1@host1, node2@host2]},

That line defines the nodes in the cluster.  Each node must have the exact same node list, in the exact order.  Order determines leader preferences.  Nodes nearer the beginning of the list are preferred as leader nodes.  

A leader node keeps a master list of all agents and queues in a cluster.  If an leader goes down, a new leader is chosen.  Should the original leader recover, it is not chosen as the leader until the current leader goes down.

The config file could be in a couple of different places depending on how you are running OpenACD.  If you are using a developer set-up and starting OpenACD with `./devboot`, the file `single.config` is used.  If you are using the results of `./rebar generate`, the configuration file is `rel/openacd/etc/app.config`.

Other than the `nodes` entry, the app file can be unique for each node.

The admin interface separates node-specific configuration options from the rest by placing them under the `Modules` tab.  It is possible to have FreeSWITCH running on some nodes, and email on others.  So long as an agent has a route-able phone, the particular node the media originated from does not matter; even less so for email.