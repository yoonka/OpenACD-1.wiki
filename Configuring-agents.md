The first tab in the Admin interface, Agents, controls system wide settings for agents.  On left are 2 buttons, then a list of agent groups and agents.

## Agent Modules

The first section, "ENABLESPICEINTEGRATION" should be ignored.  That feature has been deprecated.

Here you can load an agent file to quickly setup many agents.  An agent file is a list of tuples, each defining an agent.

## Release Codes

When an agent wants to go released (take a break), they can choose any option you define here, as well as the ever present "Default".  The bias is either -1, 0, or 1 to represent costing money, neutral, or earning money respectively.  The bias is not displayed to agents, and is primarily useful for reporting.

## Agent Profiles

An Agent Profile is a list of skills applied to each agent that is a member of the profile.

There's always a default agent profile with an id of 0.

To add a profile, click on the "+ Profile" button at the bottom of the left column.

To edit a profile, click on its name from the list on the right.

To remove a profile, select its name from the list on the right, then click the "-" button at the bottom.  You cannot remove the default profile.

The name of a profile can be used in reporting, and is used to expand the [[Magic Skills]] '_profile' when applied to an agent.

The id is used as a persistent reference for [[Agent Integration]] or reporting.  It cannot be changed after being set.

Sort is used only for display in the list at the left.

Skills is a list of skills that are applied to agents that are a member of the profile.

The rest of the options currently have no meaning.  They are placeholders for features that may (or may not) be implemented later.

## Agents

Expand an agent profile on the left by clicking on the "+" next to its name.

To edit an agent, click on it's name from the list.

To add an agent, click on the "+" button at the bottom.

To delete an agent, select its name, then click on the "-" button on the bottom.

There are 2 agents by default, "administrator" and "agent".  Both have a password of "Password123", and are members of the defualt agent profile.

Login Name is synonymous with username.  It is also used to expand the [[Magic Skills]] '_agent'.

Last Integrated will have the timestamp of when the agent was updated by an external [[Integration Point]], on undefined if it's purely an internal agent.

Password is obvious.  IF you want to update the password for an agent, fill in Confirm as well.

First name and Last name are reference only.

Profile Name is the name of the profile the agent is a member of.

Security is the level of access the agent has.  "Agent" has only access to the agent connections.  "Supervisor" has access to "Agent" level items, as well as supervisor dashboards to manage logged in agents and medias.  "Admin" has access to "Supervisor" level items, as well as the management interface.

Skills is a list of what skills the agent has.  This list is merged with the list provided by the agent's profile.

---

Back to the [[Admin Manual]]