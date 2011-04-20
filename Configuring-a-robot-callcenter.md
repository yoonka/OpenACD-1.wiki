OpenACD strives to be testable.  Somethings that means building up mocks, dummies, and robots.

Most of these modules have thier options set on start up using a proplist; a list of keys with the value:
```erlang
[
  {key1, value1},
  {key2, value2},
  boolean_key
]
```

Note how 'boolean_key' seems to break the pattern.  Options like that are on or off, depending on if that key is present; there is no need to actually set a value for them.

## Dummy Media

Dummy media is designed to test how agents, queues, and the gen_media system handle both a well behaved and problematic media.  It's options focus around setting up what the media is, and if or when it should fail.

### Common Use

Quick and dirty tests to see if an agent is routable, or opens a valid window for a particular client.  Dummy medias are also used in the dummy callcenter by dummy media manager.

```erlang
% Put a dummy media into the default queue.
dummy_media:q().
% Puts a dummy media with the given options into a queue.
dummy_media:q(Options).
% Put X number of dummy medias into queue(s)
dummy_media:q_x(X).
dummy_media:q_x(X, Options).
% Full start function definition
dummy_media:start(Options, FailOptions).
```

### Options

Dummy media takes 2 sets of options:  call settings, and fail states.  The call settings are for things such as which queue to go into, or what client to use.  The fail states are if or when to return an error message to particular requests, like ringing an agent or going into queue.

#### Call Settings (Options)

A simple property list.

<table>
<tr><th>Key</th><th>Default</th><th>Values</th><th>Description</th></tr>
<tr>
  <td>queues</td>
  <td>any</td>
  <td><ul>
      <li>'any'</li>
      <li>'none'</li>
      <li>["queue1", "queeu2", ...]</li>
   </ul></td>
   <td>Which queue to try to go into after start up is successful.  'any' means randomly choose from all running queues.  'none' means do not queue.  A list of queue names means choose randomly from the list.</td>
</tr>
<tr>
   <td>max_life</td>
   <td>undefined</td>
   <td>Positive number</td>
   <td>If set, the media will kill itself after that many seconds.</td>
</tr>
<tr>
   <td>mediaload</td>
   <td>undefined</td>
   <td><ul>
      <li>boolean</li>
      <li>"medai_pop.html"</li>
   </ul></td>
   <td>TIf set will either pop a dummy media page, or the specified media page.</td>
</tr>
<tr>
   <td>id</td>
   <td>Random String</td>
   <td>The id to use for the media</td>
   <td>Instead of being assigned a random id, use the specified one.</td>
</tr>
<tr>
   <td>source</td>
   <td>self()</td>
   <td>Any process id (pid)</td>
   <td>If, for whatever reason, messages to the media should be sent elsewhere.</td>
</tr>
<tr>
   <td>type</td>
   <td>voice</td>
   <td>Any atom</td>
   <td>Usually voice, voicemail, email, or dummy.  Sets the media type to masquerade as.</td>
</tr>
<tr>
   <td>callerid</td>
   <td>{"Unknown", "Unknown"}</td>
   <td>{"Internal Code", "Display value"}</td>
   <td>The caller id to send with the media.  This works for email too, {"email@example.com", "John Doe"}</td>
</tr>
<tr>
   <td>client</td>
   <td>Default client record</td>
   <td>Any Client record (#client{})</td>
   <td>The client of the media.  Doesn't even really need to be a client that exists in the database, arbitrary client records work.  Can be used to test things like url pops.</td>
</tr>
<tr>
   <td>skills</td>
   <td>[]</td>
   <td>Skill list</td>
   <td>Can be used to test routing</td>
</tr>
<tr>
   <td>priority</td>
   <td>40</td>
   <td><uL>
      <li>Positive number</li>
      <li>{'distribution', Positive number}</li>
      <li>{Positive Number, Larger Positive Number}</li>
   </ul></td>
   <td>The priority to set the call at.  Either an aboslut number, a number chosen at random based either on a distribution patter, or between a min and max.</td>
</tr>
</table>

#### Fail settings

Can either be just 'success', 'fail', or a proplist of which actions will fail and how.  Defaults to 'success', which means to always succeed (if possible).  The opposite is 'fail' which means to fail at every turn.

When setting the success or failure for specific actions, there is a 3rd option:  'fail_once'.  This means that action will fail the first time, but then be set to 'success'.  Any action not set defaults to 'success'.  IF just the action is given in the list, that action is set to fail.

Consider the configuration below:

```erlang
[
    {ring_agent, fail_once},
    oncall
]
```

When the media tries to ring an agent, it will fail the first time.  All other times it will succeed.  Any time the media tries to go oncall with an agent, it will fail.  All other actions will succeed.

<table>
<tr><th>Action</th><td>Description</td></tr>
<tr><td>ring_agent</td><td>Verification that the media could ring an agent</td></tr>
<tr><td>get_call</td><td>Returning the underlying call record</tr></tr>
<tr><td>start_cook</td><td>When put in queue, or moved to a queue, start the process that runs the recipe of the queue for this specific media</td></tr>
<tr><td>voicemail</td><td>Send the media to voicemail.  Generally only voice calls can do this, but dummy media can fake it</td></tr>
<tr><td>announce</td><td>Pretty much just swallowed up anyway</td></tr>
<tr><td>stop_cook</td><td>Halt the cook process for some reason</td></tr>
<tr><td>oncall</td><tr>An agent has picked up the ringing call</td></tr>
<tr><td>agent_transfer</td><td>Before sending the media to another agent</td></tr>
<tr><td>spy</td><td>A supervisor wants to spy on the media.  If successfuly, the supervisor just gets a message saying it 'worked'.</td></tr>
<tr><td>warm_transfer_begin</td><td>Before starting a warm transfer</td></tr>
<tr><td>warm_trasnfer_cancel</td><td>Agent wants to abort a warm transfer</td></tr>
<tr><td>warm_transfer_complete</td><td>Agent wants to complete a wamr transfer</td></tr>
</table>

## Dummy Media Manager

Regular media's have managers that keep track of running media connections and handle new incoming connections.  The dummy_media_manager takes on that role for dummy medias, as well as the ability to automatically spawn new medias.

### Common Use

Often started under Dummy Callcenter, this can be started independently as well.

```erlang
% Start independently of a supervision tree or any other process
dummy_media_manager:start_link(Options).
% to stop the above
dummy_media_manager:stop().
% Place self in the OpenACD supervisor tree like a proper media manager
dummy_media_manager:start_supervisored(Options).
% If you don't use the below to stop when started supervised, the supervisor will just restart it.
dummy_media_manager:stop_supped().
```

### Options

Most of the options specific to the media manager concern how often a new calll should be started.  As such, any option with a Values of "Frequency" can take one of 3 forms:  A number, a distribution definition, or a range.

    % just a number
    43

Exactly that.  The number will always be as given.

    % a distribution definition
    {distribution, 23}

A number on a bell curve will be randomly chosen, where the bell curve peaks at the given number.  In essence, values closest to the given number are more likely to be chosen than outliers.

    % a range
    {12, 73}

A number between the minimum and maximum is chosen at random.

<table>
<tr><th>Key</th><th>Default</th><th>Values</th><th>Description</th></tr>
<tr>
   <td>call_frequency</td>
   <td>{distribution, 110}</td>
   <td>Frequency</td>
   <td>How often a new media should be started.</td>
</tr>
<tr>
   <td>call_max_life</td>
   <td>{distribution, 900}</td>
   <td>Frequency</td>
   <td>How long started medias should live</td>
</tr>
<tr>
   <td>queues</td>
   <td>any</td>
   <td>See the queues option for dummy_media</td>
   <td>See the queues option for dummy_media</td>
</tr>
<tr>
   <td>call_priority</td>
   <td>{distibution, 20}</td>
   <td>Frequency</td>
   <td>See the priority option for dummy_media</td>
</tr>
<tr>
   <td>start_count</td>
   <td>10</td>
   <td>Non-negative number</td>
   <td>How many media should initially be started.</td>
</tr>
</table>

## Agent Dummy Connection

Also known as dumm agents.  Starts an agent without a human at the helm.  The agent can be set to occasionally go released, die after a certain amount of time or calls, and how long to stay in particular states.

## Common Use

Usually started with a dummy callcenter or sip bot manager, these are used to test routing or load, as well as to consume dummy medias.

```erlang
% Just start one
agent_dummy_connection:start(Options).
% Start X number with the same settings; note that login or id options should not be used with this.
agent_dummy_connection:start_x(X, Options).
% Start a dummy agent with the '_all' skill to consume any calls in queue.
% Bad idea to use this in production!
agent_dummy_connection:clear_bot().
```

## Options

Many of the options deal with how long an agent should stay in a state.  These options will usually accept a value type of "Frequency" depending on how the duration should be determined.

```erlang
% The same amount every time
23.
% A random number between 0 and 300
'random'.
% A random number between a minimum and a maximum
{Min, Max}.
% A random number based on a bell curve
{distribution, Peak}
```


<table>
<tr><th>Key</th><th>Default</th><th>Values</th><th>Description</th></tr>
<tr><td>login</td><td>Random String</td><td>Any string</td><td>If an agent with that login already exists, the agent will fail to start</td></tr>
<tr><td>password</td><td>Empty String</td><td>Any string</td><td>This option is ignored.</td></tr>
<tr><td>id</td><td>The Login option</td><td>Any string</td><td>Internal reference id of the agent.  If an agent with the given id already exists, the agent will fail to start</td></tr>
<tr><td>profile</td><td>"Default"</td><td>A Profile Name</td><td>The name of the profile the agent belongs to</td></tr>
<tr><td>skills</td><td>['english', '_agent', '_node']</td><td>A skill list</td><td>The skills the agent will have in addition to what it gets from the profile.</td></tr>
<tr><td>max_life</td><td>undefined</td><td>Positive number</td><td>How many seconds the agent should be alive.  Defaults to never automatically dying.</td></tr>
<tr><td>release_frequency</td><td>undefeind</td><td>Frequency</td><td>How much time must pass before the agent goes released.  The default is to never go released.</td></tr>
<tr><td>release_percent</td><td>10</td><td>Frequency</td><td>If the reelase frequency is set, this determines how long the agent will stay released as a percentage of the time it's lived.</td></tr>
<tr><td>ringing</td><td>random</td><td>Frequency</td><td>How long the agent will remain in a ringing state before answering a call.</td></tr>
<tr><td>oncall</td><td>random</td><td>Frequency</td><td>How long the agent will remain oncall before it hangs up.</td></tr>
<tr><td>wrapup</td><td>random</td><td>Frequency</td><td>How long...you've been paying attention, right?</td></tr>
<tr><td>maxcalls</td><td>unlimited</td><td>Positive number or 'unlimited'</td><td>How many complete the calls the agent will go through before it commits hari-kari.</td></tr>
<tr><td>scale</td><td>1</td><td>Positive number</td><td>Normally the values of ringing, oncall, etc are in milliseconds.  If you want a more realistic flow, set scale to a number greater than one.  1.5 increases times by 50%.  A scale of .75 decreases the times by 25%</td></tr>
</table>

## Dummy Callcenter

Tying together dummy media manager and agent dummy connection, this puts the OpenACD routing engine through it's paces.  It simulates a call center as busy or still as one would care to.

This module has a complex enough configuration that it can be loaded from a file.  The difference between the configuration defined on a shell and in a file is rather minor.  On the shell, the options are a list with each option separated by a comma.  In a file, the options are separated by periods.

Configuration on the shell stored in a variable

```erlang
Options = [{agents, 20}, {queues, any}].
```

A configuration file

```erlang
% Comments are ignored
{agent, 20}.
% Note the period terminating the above line.
{queues, any}.
```

Those both result in the same configuration.

### Common Use

```erlang
% Start up using only default configuration
dummy_callcenter:start().
% start up using a configuration passed in from the shell
dummy_callcenter:start(Options).
% start up using a configutaiton in a file
dummy_callcenter:start({file, "path/to/config/file.hrl"}).
% To stop any of the above
dummy_callcenter:stop().
% start up in the OpenACD supervisor tree
dummy_callcenter:start_supped(Options).
dummy_callcenter:start_supped({file, "path/to/config/file.hrl"}).
% to stop either of the above.
dummy_callcenter:stop_supped().
```

### Options

<table>
<tr><th>Key</th><th>Default</th><th>Values</th><th>Description</th></tr>
<tr><td>call_frequency</td><td>{distribution, 110}</td><td>See dummy media manager</td><td>See dummy media manager</td></tr>
<tr><td>call_max_life</td><td>{distribution, 900}</td><td>See dummy media manager</td><td>See dummy media manager</td></tr>
<tr><td>agents</td><td>6</td><td>Positive integer</td><td>How many agents should exist at any given time.</td></tr>
<tr><td>agent_max_calls</td><td>{20, 40}</td><td>Frequecny, see agent dummy connection</td><td>The maximum calls a newly started agent dummy connection will take; see agent dummy connection</td></tr>
<tr><td>simulation_life</td><td>infinity</td><td>infinity, or Positive integer</td><td>How long, in seconds, the simulation should run for.</td></tr>
<tr><td>queues</td><td>any</td><td>See dummy media</td><td>See dummy media</td></tr>
<tr><td>additional_queues</td><td>[]</td><td>{"queue name", QueueConfig}</td><td>Start additional queues that are not already running or in OpenACD's configuration.  If you need this, read the documentation in the code.</td></tr>
<tr><td>agent_opts</td><td>
<pre>[{ringing, {distribution, 15}},
{oncall, {distribution, 330}},
{wrapup, {distribution, 120}},
{release_frequency, {3600, 10800}},
{release_percent, 1}]</pre>
</td><td>See agent dummy connection</td><td>Set the state change timer configuration for agents started.</td></tr>
</table>

## Sip Bot Manager

This is the big one.  This is what one uses to load test OpenACD and Freeswitch together without needing 200 actual agents.  It achieves this by using a second instance of freeswitch to register to an OpenACD instance's FreeSWITCH, and by starting the needed agent connections.

This assumes you already have a running OpenACD+FreeSWITCH installation you want to rest running.  For best results, enable 'Do SIP Authentication' for the freeswitch_media_manager.  This means you won't have to define all the agents the sip bot manager will log in.

### Common Use

Login in many dummy agents, then either orignate calls, or have an outside system call into OpenACD.  The sip bots will answer the calls, then play back a file (if configured and available).  Bascially, dummy callcenter for FreeSWITCH.

You do not run sip_bot_manager on the same node OpenACD is running on, nor do you use the same freeswitch instance OpenACD uses.  You do need the OpenACD compiled code available to sip_bot_manager, however.  The two nodes and freeswitch installations must also be able to communicate.  While it is possible to have both sip bot manager and OpenACD running on the same hardware, you will be incurring configuration troubles and doubling the effort that hardware must do, skewing the results.  Thus, it is encouraged to have the two nodes running on separate hardware.

To get started quickly, start up a default OpenACD configuration as in [[Getting Started]].  Take note of the node name for OpenACD and the cookie you used.  For our example, our node name will be 'openacd@testmachine' with a cookie 'cookie'.

On a separate machine, clone the git repository, and install freeswitch enabling the erlang_event module.  Take a look at the "tests/sip_bot_config_example.hrl".  Copy this to a convient place and edit to your tastes.  Take a look at "tests/sip_bot_manager_dialplan_exmaple.xml".  That is a complete FreeSWITCH configuration.  Cpoy this file to a convient place, and rename the copy to "freeswitch.xml".  Alter settings as needed; in most cases this will be changing the cookie parameter in the erlang_event.conf section.  We're now ready to start up the sip bots.

Starting sip bot manager:

    sipbot$ ./rebar compile
    sipbot$ ./devboot -s sipbot -nb
    (sipbot@sipbot)1>sip_bot_manager:start_app('freeswitch@sipbot', {file, "path/to/sip_bot_config.hrl"}).

Telling the sip bot manager to dial a number:

    (sipbot@sipbot)1>sip_bot_manager:originate("number_or_sip_uri").
    (sipbot@sipbot)2>sip_bot_manager:originate(5, "number_or_sip_uri").

### Options

Like the dummy call center, the sip bot manager can have it's configuration stored in a file.  This is strongly recommended as it's easier to reproduce and share configurations.  That, and it's less typing.

<table>
<tr><th>Key</th><th>Default</th><th>Values</th><th>Description</th></tr>
<tr><td>acd_node</td><td>Error if not set</td><td>Any OpenACD node that erlang can reach.</td><td>The OpenACD node to test</td></tr>
<tr><td>agent_options</td><td>[]</td><td>See agent dummy connection</td><td>The agent dummy connection settings</td></tr>
<tr><td>agents</td><td>[]</td><td>Either a number, or list of username/password pairs.</td><td>The agents to log into OpenACD.  Easiest way is to enable sip authentication from the OpenACD side, and then just give sip bot manager a number of agents to start.  Otherwise, you need to provide a list of legitimate usernames and passwords for registering to freeswitch.</td></tr>
<tr><td>profiles</td><td>[]</td><td>A list of profile names</td><td>Default is to just put all agents into the "Default" profile, otherwise distibutes agents evenly over the profiles listed.</td></tr>
<tr><td>gateway</td><td>Error if not set</td><td>Any domain or ip</td><td>The domain or IP of OpenACD's freeswitch instance.</td></tr>
<tr><td>realm</td><td>gateway setting</td><td>Any domain or ip</td><td>Realm to use when registering to OpenACD's freeswitch.</td></tr>
<tr><td>sip_bots</td><td>[{playback_file, "sounds/sip_bot_message.aiff"}]</td><td>Pretty much just what's to the left.</td><td>A sip bot is a process that acutally handles the media portion of calls.  The playback_file is what to play when the call is answered.</td></tr>
<tr><td>sip_port</td><td>5061</td><td>Any valid port number</td><td>The port sip bot manager's freeswitch configuration would use for sip.</td></tr>
</table>