OpenACD generates CDR and Agent State changes at a prodigious rate.  Since OpenACD's primary task is to route calls, and everyone wants the data sliced a bit differently, OpenACD simply throws them to the world to be handled.  The best way to get events is through [OACD Hop](https://github.com/OpenACD/oacd_hop).  The [Event Feed](https://github.com/OpenACD/oacd_hop/wiki/Event-feed) article gives a very brief overview, but does not state when event happen, or the logic behind them.

# Event Types

There are 4 event types:  CDR Raw (cdr_raw), CDR Records (cdr_rec), Agent State Changes (agent_state), and Agent Profile Changes (agent_profile_change).

## CDR Raw

A CDR Raw is a single description of a cdr transaction type for a media.  A cdr transaction is basically a state change for media.  Each CDR raw states the media id it is for (call_id on the protobuf), it's particular type, when it started, if and when it has ended, which other types it has ended, and any other details that may be pertinent.

When each event occurs, there will be 1 + n cdr raws generated, where n is number of transactions that were terminated.  There may also be transactions that have no duration, either to simply terminate other transactions, or simply as informative messages.

A media can have several transactions open at once which are terminated independently of each other.  For example, a media can be in queue and ringing to an agent.  The agent going on call with that media terminates both the inqueue and ringing transactions, while an agent ringing out terminates only the ringing.  Another example is an agent transferring a media to another agent.  The agent that is ringing answering the call terminates the ringing transaction, but the agent going to wrapup terminates the oncall transaction.

<table>
<tr><th>Transation Type</th><th>Ends</th><th>Other Data fields used</th><td>Description</td></tr>

<tr><td>Cdrinit</td><td>&nbsp;</td><td>call_record</td><td>Signals a new media's creation.  This is the only time a call record is send in the cdr raws, all others simply refer to a call id.</td></tr>

<tr><td>Inivr</td><td>&nbsp;</td><td>&nbsp;</td><td>When a call is created, but not yet queued, this is triggered.</td></tr>

<tr><td>Inqueue</td><td>Inivr, Inqueue</td><td>queue</td><td>When a call is put into queue for any reason, this transaction occurs.</td></tr>

<tr><td>Ringing</td><td>&nbsp;</td><td>agent</td><td>When the media is ringing to an agent, this transaction starts.</td></tr>

<tr><td>Precall</td><td>&nbsp;</td><td>client</td><td>When an agent is started an outgoing call, this transaction starts</td></tr>

<tr><td>Oncall</td><td>ringing, inqueue, precall, dialoutgoing</td><td>agent</td><td>When an agent answers a call after ringing, this transaction occurs.</td></tr>

<tr><td>Agent transfer</td><td>&nbsp;</td><td>agent_transfer_recipient</td><td>An informational transaction only.  The ringing, ringout, and oncall transactions give actual times.</td></tr>

<tr><td>Queue transfer</td><td>&nbsp;</td><td>queue</td><td>An informational transaction only.  The oncall or inqueue transactions give actual times.</td></tr>

<tr><td>Wrapup</td><td>oncall</td><td>&nbsp;</td><td>When an agent finishes with a media, this transaction starts.  This can occur in parallel with other transactions, such as oncall or inqueue.</td></tr>

<tr><td>Endwrapup</td><td>wrapup</td><td>&nbsp;</td><td>When an agent ends wrapup with a media, this transaction occurs.  Exists only to terminate wrapup, has no time for itself.  If a hangup transaction has occured and no other agents are in wrapup, all transactions will be finalized and a cdr record completed.</td></tr>

<tr><td>Abandonequeue</td><td>&nbsp;</td><td>queue</td><td>When a media leaves queue before being answered (such as a caller hanging up), this transaction occurs.  Informational only.</td></tr>

<tr><td>Abandonivr</td><td>&nbsp;</td><td>&nbsp;</td><td>Similar to abandonqueue, but occurs before OpenACD even had a chance to start routing the media.</td></tr>

<tr><td>Ringout</td><td>ringing</td><td>ringout_reason</td><td>If an agent simple doesn't answer a media when it is ringing to them, this occurs.  The reason is a text description of why, either a technical failure, or a timeout.</td></tr>

<tr><td>Voicemail</td><td>inqueue</td><td>&nbsp;</td><td>Media when to voicemail (or the media's equivalent).  Look forward to a new set of cdr raw's for the voicemail.</td></tr>

<tr><td>Hangup</td><td>inqueue, inivr, precall</td><td>hangup_by</td><td>If the caller or agent ends the media.  Exists only to terminate other transactions.  hangup_by is a best guess on which side hungup.  If there are no agents in wrapup with the media, the, all other transactions are finalized and a cdr record is completed.</td></tr>

<tr><td>Announce</td><td>&nbsp;</td><td>&nbsp;</td><td>Exists only to record an announcement played.</td></tr>

<tr><td>Cdrend</td><td>All</td><td>&nbsp;</td><td>The final word in cdr raws, terminates all other transactions and indicates the media process no longer exists.</td></tr>

<tr><td>Infoevent</td><td>&nbsp;</td><td>Any extension</td><td>Exists for arbitrary data to be passed.  Experimental</td></tr>

<tr><td>Media custom</td><td>Other Media Customs</td><td>media_custom_name, media_custom_terminated, Any extension</td><td>When a media needs to have certain additional transactions tracked, it uses this set.</td></tr>
</table>

## CDR Record

A CDR Record occurs only after a media is fully completed.  There is exactly one CDR Record per media.  It contains the final call record, all the CDR Raw entries as completed, and a summary of the raw data.  A summary totals the amount of time a call was inqueue, ringing, oncall, and wrapup.  Also, it breaks down the times by which queue in the case of inqueue, or which agent in case of ringing, oncall, and wrapup.

## Agent State Changes

An agent state change is when an agent (or agent channel in the case of version 2) moves from one state to another, such as ringing to oncall.  They always come in pairs:  which state ended having the start and end times, and which start began having only a start time.

With the introduction of multi-channel in version 2, agent state changes are split into agent state changes and agent channel state changes.  In version 2, an agent can be idle or released.  Agent channels take on the states of ringing, oncall, wrapup, etc.

If a statechange is due to an agent logging in or out, the appropriate field is set to true.

A * denotes a state that exists in version 2 only.

<table>
<tr><th>State</th><th>Usually ends</th><th>Other fields</th><th>Notes</th></tr>

<tr><td>Prelogin</td><td>Nothing</td><td>is_login, skills, profile</td><td>Likey on to exist as an ended state</td></tr>

<tr><td>Idle</td><td>Wrapup, Precall, Ringing, Released</td><td>None</td><td>Denotes an agent is waiting for a new media.</td></tr>

<tr><td>Ringing</td><td>Idle, *Prering, Wrapup</td><td>call_record</td><td>In version 2, an agent goes to prering while waiting for a media to start an endpoint ringing.</td></tr>

<tr><td>Precall</td><td>Idle, Ringing, Wrapup</td><td>client_record</td><td>A preperation state for making an outbound media.</td></tr>

<tr><td>Oncall</td><td>Ringing, Precall</td><td>call_record</td><td>&nbsp;</td></tr>

<tr><td>Outgoing</td><td>Precall</td><td>call_record</td><td>This state is being phased out in favor of just oncall.  Call records already have a direction property, so this state is simply redundant.</td></tr>

<tr><td>Released</td><td>Idle, Wrapup, Released</td><td>released</td><td>This is sent only when an agent actually goes released, rather than when they requested it.</td></tr>

<tr><td>Wrapup</td><td>Oncall</td><td>call_record</td><td>&nbsp;</td></tr>
</table>

## Agent Profile Change

The importance of an agent changing profile is only the skills they have.  No medias are terminate or started.  Thus, the profile change message is simply informative.

# CDR's and [[cpx_monitor|Cpx-monitor]]

Internally, cpx_monitor is used to propagate the raw version of four above events.  [OACD Hop](https://github.com/OpenACD/oacd_hop) subscribes to [[cpx_monitor|Cpx-monitor]] feed and transforms them into the defined protobufs.  If one were to use the raw feed, the events would look different.

The events are all info, with no set nor drop events.  A filter function could be as follows:

    -spec(filter/1 :: CpxMonitorInfo :: tuple()) -> 'process' | 'ignore').
    filter({cpx_monitor_event, {info, _Time, {agent_state, Astate}}}) ->
        process;
    filter({cpx_monitor_event, {info, _Time, {cdr_raw, CdrRaw}}}) ->
        process;
    filter({cpx_monitor_event, {info, _Time, {cdr_rec, CdrRec}}}) ->
        process;
    filter({cpx_monitor_event, {info, _Time, {agent_profile, AProf}}}) ->
        process;
    filter(_) ->
        ignore.

Astate is an `#agent_state{}` found in `include/agent.hrl`, denotes an agent or agent channel has changed state.  The statedata field will change depending on the value in the state field.

AProf is an `#agent_profile_change{}' found in `include/agent.hrl`.  This is the same as the associated protobuf.

CdrRaw is a `#cdr_raw{}` found in `include/call.hrl`.  The eventdata field changes structure depending on the event.

CdrRec is a `#cdr_rec{}` found in `include/call.hrl`.  The only time it is sent through cpx_monitor is when it is completed.

On all the records, the `nodes` field can be ignored.  This is an relic from an earlier design.