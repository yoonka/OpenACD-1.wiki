Allows agents to login and control their available state through a soft-phone only.

It is strong recommended to use the Agent Web Connection or Agent TCP Connection.  This module breaks the media agnostic principle of OpenACD, it is not as actively developed as the other two, and is much more limited in what it can do.  For example, the web and tcp listeners can warm transfer a voice call, but the dialplan listener cannot.

This module is an example of how to implement a completely new agent connection.

# Configuration

If an agent is in wrapup or released for the given number of minutes, they are automatically logged out.

Much of the configuration needs to go into FreeSWITCH's dialplan for this to work.  An example for the dialplan can be found at misc/01_agent_control.xml.

# Future Improvements

Bug fixes only (if any found)

---

back to [[Configuring Modules]]