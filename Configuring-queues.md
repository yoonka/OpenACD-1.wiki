A Queue is where a media goes before it is answered.  To really know how to configure this section, read over [[How Routing Works]].

## Queue Group

A queue group is a set of skills and a recipe that is applied to each media placed in a queue that is a memeber of the group.

To add a queue group, click the "+ Group" button at the bottom.

To edit a queue group, click its name from the list on the left.  The default group cannot have it's name changed.

To remove a queue group, click its name from the list on the left, then click the "-" button at the bottom.  The default group cannot be removed.

Name is the name of the queue group.

Sort is the order as it will appear in the list on the left.

Skills is a list of the skills that will be assigned to a media when it enters a queue in the group.

Recipe is the recipe that will be merged with the recipe of queues in the group.

## Queue

There is always a default_queue.  Be default it assigns the skill "English" and "Node" with a recipe that removes the "Node" skill after 15 seconds.

To add a queue, click on the "+" button on the bottom.

To edit a queue, click on its name.  The name of the default queue cannot be changed.

To delete a queue, click on its name, then click on the "-" button at the bottom.

Name of the queue is for reference, look ups, reporting.

Group is which group the queue is a member of.

Skills is where the skills the queue assigns to media are defined.  For reference, a disabled control displaying the group's skills is displayed.

Group recipe is a disabled control for reference of the group's recipe.

Recipe defines the actions the queue should take on a media, and under which conditions. This is merged with the queue group's recipe.

---

Back to [[Admin Manual]]