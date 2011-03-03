Skills are the core routing component of OpenACD.  A skill is an attribute or capability of an agent.  When applied to agents, they say what the agent is capable of.  When applied, describes what the answering agent needs to be capable of to handle the media.

The only setting here that has meaning outside of the admin interface is the option "Atom".

## Skill Groups

A skill group exists only as an extra tag on the skill's configuration representation.  It has no meaning outside of the admin interface.

To create a skill group, edit a skill so it has the name of a new group.

To edit a skill group, click on its name from the list on the left.

To delete a skill group, make sure no skill is in that group.

Group is the name of the skill group.

## Skills

To add a skill, click on the "+" button at the bottom.

To edit a skill, click on its name from the left.

You cannot delete a skill.  This is because the "Atom" of a skill will persist in memory even if nothing is actively using it.  The only way to fully clear out skills is to stop OpenACD completely and restart it.  Therefore, skills should not be added haphazardly.

Name is the human-readable name of the skill.

Atom is the internal representation of the skill.  Any string can go here.  Note that Atom cannot be changed after it is set.

Group is which group the skill is a member of.

Description is a brief explanation of what the skill is for.

## [[Magic skills]]

[[Magic skills]] represent a skill with a variable meaning.  They automatically expand under certain conditions.  They cannot be changed.

---

Back to [[Admin Manual]]