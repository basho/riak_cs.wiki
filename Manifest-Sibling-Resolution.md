# Manifest Resolution

I'm proposing a bit of a change in
storage (a change from the previous proposal,
either way is a change from what we currently do),
where we store manifests in a dict instead of
a set. The keys in the dict will be the
manifest UUIDs.

The workflow is always:

1. read
2. resolve

    1. use dict:merge/3 with a fun that merges two
    manifests with the same UUID together.

        1. TODO: detail the merge fun here...

3. perform any pruning
    
    1. pruning is done when there is a UUID that has
    been marked as deleted and is still around after
    N seconds, where N is some configurable time. This
    also means that when manifests are marked as deleted,
    a delete timestamp is written as well. Note that there
    are two scenarios that can happen when two actors
    have the same view of a deleted manifest. Both are
    OK.

        1. Both actors decide that the manifest is old
        enough to be pruned. There are no issues here
        because the manifest will simply be gone.

        2. One actors clock says it time for the manifest
        to be pruned, and the other says it should still
        stick around. This is OK because if the manifest
        "comes back" after being deleted by one actor, we
        simply delete it again when our clock says it's
        time for it to be deleted.

4. spawn any procs based on info in manifests (ie. deletes)
5. add new information (that was stored in-memory)
6. write back to Riak
