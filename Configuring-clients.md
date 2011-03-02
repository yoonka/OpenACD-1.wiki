A allows for a single callcenter to service several companies, brands, or groups.

## Default client

Every media must have a client associated with it, even if it's just the default client.  A default client also defines some options a client can have that tweaks some agent or media behavior.

Url pop, if set, will request an agent open the given interpolated url when they are successfully set ringing with the media.

Autowrapup, if set, will automatically end an agent's wrapup state after the input number of seconds; this will set them either idle or released, depending on if a release was queued or not.

## Clients

There are two subtabs, Stand Alone Clients and Integrated Clients

### Stand Alone Clients

These are clients that were not added by an [[Integration Point]].  They are simply an id and label.

### Integrated Clients

These are clients that were added by an [[Integration Point]].  They are an id and label, but also have a time they were integrated last.

---

Back to [[Admin Manual]]