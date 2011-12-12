With out the freeswitch media manager, voice calls (via FreeSWITCH) don't work.  If you followed [[Getting Started]] you should already have a usable FreeSWITCH installation already.

## FreeSWITCH Enabled 

Turn the module on or off.  If you turn it off, all settings are lost.

## C Node

The node name of the FreeSWITCH installation.  Usually freeswitch@<shortHostName>.  ShortHostName is usually the return form 'hostname' up to the first dot, if there is one.

## Dial string

This is the dial prefix OpenACD should place in front of outbound numbers or pstn numbers to try to call them.

## Agent Ednpoint Dialstrings

Normally an agent will register to the FreeSWITCH instance that is paired with the OpenACD instance they are logging into.  To simplify the information the agent needs to provide, the data provided by the agent on login is combined with the appropriate endpoint to ring that agent.  Agent's that use the endpoint of PSTN use the generic Dial string.

## Do SIP Authentication

If checked, freeswitch will forward sip authorization requests it can't handle to OpenACD, which will use it's internal agent database to determine if the agent should be allowed to register or not.  The up side is few agent logins to manage.  The downside is the agent must log into OpenACD before registering their phone.

# Future Improvements

* Maybe move to its own plugin?
---

Back to [[Configuring Modules]]

Back to [[Admin Manual]]