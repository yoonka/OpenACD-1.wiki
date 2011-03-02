A magic skill either has some special meaning, or is expanded under certain circumstances to a more specific value.  It is an error to apply an unexpanded magic skill in a context where it cannot be expanded.

<table>
<tr>
    <th>Name</th>
    <th>Atom</th>
    <th>Expands</th>
    <th>Notes</th>
</tr>
<tr>
    <td>Brand</td>
    <td>_brand</td>
    <td>When applied to a media, expands to the client id associated with that media.</td>
    <td>&nbsp;</td>
</tr>
<tr>
    <td>Agent Name</td>
    <td>_agent</td>
    <td>When applied to an agent, expands to the agent's login name.</td>
    <td>Because an agent can only ever have one _agent skill, it is a bad idea to assign more than one expanded _agent skill to a media.</td>
</tr>
<tr>
    <td>Agent Profile</td>
    <td>_profile<</td>
    <td>When applied to an agent, expands to the agent's profile name.</td>
    <td>Because an agent can only ever have on _profile skill, it is a bad idea to assign more than on expandd _profile skill to a media.</td>
</tr>
<tr>
    <td>Node</td>
    <td>_node</td>
    <td>When applied to an agent or media</td>
    <td>A node is a running OpenACD instance.  Each instance has a unique node identifier.  Each agent and media, while visible to the entire cluster, has a process that does run on a specific node.  A media and agent can each only have one _node skill.  Useful if OpenACD instances are geographically far apart.</td>
</tr>
<tr>
    <td>Queue</td>
    <td>_queue</td>
    <td>When applied to a media currently in a queue.</td>
    <td>Agents can have multiple expanded _queue skills.  To simulate queue based routing, place medias in queues, assign the _queue skill to them.  Now only agents with the correct _queue skill will be able to service media in that queue.</td>
</tr>
<tr>
    <td>All</td>
    <td>_all</td>
    <td>Technically never</td>
    <td>The all skill has special behavior, and thus isn't exactly expanded.  When assigned to an agent, that agent can service any media regardless of what skills that media requires.  They are also the preferred agent to route to if they are idle.  When assigned to a media, that media is serviceable by any agent regardless of agent skills.  This skill is primarily used in testing or as some form of 'last ditch' routing strategy.</td>
</tr>
</table>

---

Back to [[Admin Manual]]