OpenACD uses a pure skill based routing engine with a priority queue and parallel call delivery system.  While it is very powerful and flexible, it also makes it difficult to grasp without some background.

## Glossary

* media: A call, email, voicemail, or other form of communication seeking to reach an agent.
* agent: A tech, customer service, or other personnel whose primary job is to interface with a contact.
* queue: A waiting place for media
* recipe: Set of actions to take on a media, and under what conditions those actions should be taken.

## Priority Queue

A queue is a sorted list of medias which applies a set of skills and a recipe to each media that enters it.  An individual queue sorts media first by priority, then by the time they entered queue.  Priority of medias is set by that media when they enter queue, with voice having a default priority of 10, email and voicemail a default priority of 30.  A lower number for priority places the media closer to the front of a queue.  Think 1st place, 2nd place, 3rd place, etc.

The priority of a media in queue can be altered either by the queue's recipe.  Thus, it's usually a good idea to have the recipe slowly prioritize over time lower priority media so they will eventually be moved to the front of the queue.  For example, the prioritize action once a tick (second), so after 30 seconds the email media has the same priority as any voice media.

OpenACD does not use a single queue, however, which means there's the question of which queue is serviced.  The factors considered are the queue weight, the priority of the first unserviced media in a queue,  how long it has been since queue was serviced, and finally how long the media has been in queue.  All of this does not mean a higher weighted queue will be serviced first, it means it is more likely to be serviced first.  A queue with a weight of 10 is twice as likely to be selected as a queue with a weight of 5 assuming there are only those 2 queues, and each has a serviceable media in them.

### Recipe

A recipe is a list of recipe steps.  A recipe step is a list of actions to perform on a queue'd media and what conditions to perform those actions under.

A recipe step can run once, or run many times.  If a recipe step is set to run once, after the step actions are performed, it is removed from the recipe for that media.  If it is set to run many, each time the conditions are met, the actions will perform each time the conditions are evaluated.

The conditions are evaluated once a second.

The following actions are available:

* prioritize:  increase the media's priority by one (move from 2nd place to 1st, for example).
* deprioritize:  decrease the media's priority by one (move from 2nd to 3rd place, for example).
* set priorit:  Set the media's priority to an arbitrary value.
* Add skills:  Add skills to the media, requiring an agent needs those skills to handle the media.  Narrows the agents able to field the call.
* Remove skills:  Removes skills from the media, increasing the number of agents able to handle the media.
* Send to voicemail:  If a media supports voicemail, this will direct the media there.  The current media is ended, and a new voicemail media is started.  If the media does not support voicemail, this is ignored.
* Media Announce:  If a media supports announcements, this will send the arbitary data defined here to the media.  If the media does not, the action is ignored.

For the actions to be performed, every condition must be met.  OpenACD is able to test the following conditions:

* Tick Interval:  A tick is 1 second.  A tick interval of 5 means the condition will be true every 5 seconds (5, 10, 15, etc).
* Agents available:  how many agents are avialable total, regardless of if they could actually take the call.  This is an easier calculation then agents eligible.
* agents eligible:  How many available agents could actually answer the call.
* Calls in queue:  How many calls are in the same queue as the media.
* Position in queue:  1, 2, 3, etc.
* Client:  The client the media is for.
* Hour:  Time of day
* Day of week:  The week starts on sunday as 0.
* Media Type:  voice, email, voicemail, or any future type.
* Client's Queued:  How many other media in this queue share a client with this media.
* Caller Id:  The id (phone number in the case of voice, email address for emails) portion of the media's caller identifier.  This can be a regular expression; do not enclose it with slashes.
* Caller Name:  The name portion of the media's caller id.  This can also be a regular expression; do not enclose it with slashes.

## Agent Manager

Once a media has been selected to service, OpenACD searches for an agent to ring for that media.  OpenACD has a dispatcher running for each idle agent, thus enabling parallel delivery.  Agents are sorted according to how recently they were put at the top of search list, if they have the "All" skill, how long their skill list is, and finally how long they have been idle.

The first attribute (how recently the were put at the top of a lsit) prevents the exact same list being used for several dispatchers.  This reduces the possibility multiple dispatchers will try to use the same agent.

The "All" skill when applied to an agent means it can service any media, no matter the media's skill list.  They are indeed preferred.  "All" is generally only used during testing anyway.

OpenACD tries to keep over-skilled agents in reserve as it is harder to route a media with a long skill list than a short one.

Finally, the idle time allows for round-robin media offering if everything else is equal.

An agent can only service a media if the media's skill list is a subset of the agent's skill list.  For example, an agent with a skill list of "awesome", "cool", "english" could service these medias:

* "awesome", "cool", "english"
* "awesome", "english"
* "english"
* the "All" skill
* media with no skills listed.

The could not answer media with skills of:

* "superlative"
* "awesome", "cool", "english", "superlative"
* "cool", "superlative"

## Skills

Skills are not only static data, but some skills have special meaning.  For example, the "All" skill has already been mentioned as over-riding other skills.  These special skills are refered to  as [[Magic skills]].

---

Back to [[Admin Manual]]

