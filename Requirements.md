**File sync - client-to-server**

* Watches the filesystem for changes
* Hitting a button will sync, as well as syncing dirty changes every `n` minutes

**Metadata**

* Key-value store, with values being tagged unions
* Everything is either a directory listing, or a reference to either a diff or the data that represents the entire object
* Keys are composed of the owner, repository name, and the name of the resource in question
* An index of all hosted repositories on the server are stored in a separate special key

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
* Creating a solo-branch should be able to happen offline.

To clarify functionality: there are solo-branches and shared-branches.

**Shared-branches**
- When you open a checked-out file, it bugs you if the file is already checked out.You can pen in a new solo-branch, cancel, or open read-only.
- When you open a not-checked-out file, it checks it out.
- When you save a not-checked-out file, it blocks the request.
- When you save a checked-out file, if it hasn't been opened or saved a little while after you saved, it saves the file, and checks it in.
- The client has option to manually check-in, check-out, or sync (constantly download changes, but not upload writes; that goes through the "save a (not)?-checked-out file" process).

**Configurable parameters**
- Timeout to auto-check-in (or disable auto-check-in)
- Popup when files are auto-checked-in

**Solo-branches**
- There is no checking-in or checking-out. When you open a file, it opens it. When you save a file it saves and uploads it.
- The client has an option to manually sync (ensures a file is present on the fs; no need to upload writes, because that is handled by the previous bullet).

**Other**
- Support tracking a specific tag. The use-case is for mixing assets with code. You could have an assets directory in git which references a specific tag of a pokkit repo.
- Support multi-file locks. When one file is checked-out, check-out other files at the same time.

**Janitor**
- Migrates rarely accessed objects to near-line/cold-line storage.
- Collapses histories when the intermediates are not needed.
- "Reverses diff trees" so the newest version is stored verbatim, and the old versions are computed by diff.