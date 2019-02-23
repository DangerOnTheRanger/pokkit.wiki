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

**Multi-user support**

* Repositories are exposed via a FUSE VFS
* File checkout is performed either manually or implicitly via the VFS
* Attempting to checkout a file that has already been checked out raises a dialog box/warning,
  but ultimately can be performed if the user wills it
* Forcing a checkout always results in a new branch
* Downloading a file can be done on-demand (upon calling `fopen` or similar) or beforehand via the client

**Branching**

* Objects in the key-value store have no idea of branches - branches keep track of objects
* Merge conflicts are handled manually by the user