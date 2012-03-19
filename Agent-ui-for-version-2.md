With the introduction of multi-channel support in OpenACDv2, the built-in UI for agents has undergone some changes.  Some bits still aren't fully functionional, but the core ability to answer, hangup, and wrapup media is there.

## UI Changes

The login screen has the endpoint information removed.  This is data that is pull from the database, but can be overridden by the agent.

After logging in, the agent is presented with a familiar screen.  A few functions have been moved, however.

The 'go released...' menu was moved to the upper right-hand corner, but it's functionality remains similar.  An agent's idle/release works for all channels at once.  A released agent is will not be selected to ring for any media, while an idle agent can be selected for any unblocked channel.

As there is currently no UI for editing agent endpoints, the endpoints for an agent can be changed using the shell:

    agent:set_endpoints(cpx:get_agent("<agent_login>"), [
        {freeswitch_media, [
            {type, sip_registration},
            {data, "agent"}
        ]},
        {dummy_media, inband},
        {email_media, inband},
        {<module_name>, <module_endpoint_arguments>},
        ...
    ]).

When an agent is handling a media, the UI is split into two portions:  media specific controls on the left, media agnostic controls on the right.

## Backend Explainations

If an agent can answer a media is dependent on 3 factors:  the skills needed, the endpoint needed, and the media type (channel) needed.  Skills have not changed between version 1 and 2.

The endpoint is the module used for representing the media by OpenACD.  freeswitch_media, freeswitch_voicemail, email_media, and dummy_media are all available in OpenACD directly.  Plugins can easily extend these, adding their own by using gen_media.  To ease set-up, endpoint configurations can point to each other.  OpenACD does a rudimentary check for circular dependencies.  For example, the freeswitch_voicemail endpoint will often use the same endpoint as freeswtich, so it can be set to {module, freeswitch_media}.

Each media has a channel.  A channel can block other channels.  The default blocking scheme is as follows:

* dummy - none:  does block any channel ever.
* voice - all:  The agent is not available for any channel until the media ends wrapup.
* visual - all:  Same as above.
* slow_text - self:  The agent can ony be in one slow_text at a time, no other medias are blocked.
* fast_text - others:  The agent can only receive other fast_text.

The blocking logic is flexible enough to support a list of channels to block, as well as permutations of above.  However, there exists nothing to alter the default block scheme.

Further, an agent agent is set with a specific number of each channel, except for dummy which is unlimited.  Currently, fast_text has 3 available channels, while each other media type has one.  Nothing exists to alter this, though it is flexible.

The channels are roughly based on what a human is physically capable of.  A human has only one set of ears, thus voicemails and sip calls both use the voice channel.  If/when a plugin adds support for video chant, a single video channel is available to correspond to an agents only face.  An agent can only  research, read, or reply to one email at a time, thus the single slow_text channel  An agent can type a response or research information for a chat message while waiting for a reply from an other, thus being able to be in more than one fast_text at a time.