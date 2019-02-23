**File sync - client-to-server**

* Watches the filesystem for changes
* Hitting a button will sync, as well as syncing dirty changes every `n` minutes

**Metadata**

* Key-value store
* Everything is either a diff and a reference or the data that represents the entire object

**Garbage collection**

* Everything older than a user-configurable age that is no longer referenced by new commits is deleted
* The user can also manually prune certain commits
* Tagged commits will not be deleted unless manually pruned
