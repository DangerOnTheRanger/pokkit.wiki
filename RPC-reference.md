# Repository operations

## Creating a repository

```
message RepositoryResource {
    string name;
    string owner;
}
service RepositoryService {
    rpc CreateRepository(RepositoryResource) (Empty) {}
}
```

## Deleting a repository

```
service RepositoryService {
    rpc DeleteRepository(RepositoryResource) (Empty) {}
}
```

## List repositories by owner

```
service RepositoryService {
    rpc ListRepositories(string owner) (repeated RepositoryResource) {}
}
```

# Branch operations

## Creating a branch

Tagging a branch - which is done by setting the `immutable` parameter to `true` - creates a snapshot of the
current state of the branch that can later be referred to by the tag; in addition, these snapshots are guaranteed
to never be collected by the janitor. Tags must be uniquely named among all branches in the same repository, as they are simply immutable branches themselves.

```
message BranchResource {
    string name;
    bool immutable;
    bool solo;
    RepositoryResource repository;
}
service BranchService {
    rpc CreateBranch(BranchResource parent, BranchResource child, bool immutable) (Empty) {}
}
```

## Deleting a branch

```
service BranchService {
    rpc DeleteBranch(BranchResource) (Empty) {}
}
```

## Listing branches

```
service BranchService {
    rpc ListBranches(RepositoryResource) returns (repeated BranchResource) {}
}
```

# File operations

## Getting a file

```
message FileContents {
    oneof content_info {
        string diff_url;
        string content_url;
    }
    FileContents parent;
}
message LockStatus {
    bool is_locked;
    string locker;
    Timestamp time;
}
message FileResource {
    repeated string path;
    LockStatus lock_status;
    FileContents contents;
    BranchResource branch;
}

service FileService {
    rpc GetFile(FileResource file, bool recursive) returns (FileContents) {}
}
```

## Committing

```
message RemoveFileOp {
    FileResource resource;
}
message AmendFileOp {
    FileResource resource;
}
message CommitOp {
    oneof commit_info {
        AmendFileOp amend_info;
        RemoveFileOp remove_info;
    }
}
service FileService {
    rpc AddCommit(CommitOp) returns (Empty) {}
}
```

## Rolling back a commit

This feature commits the inverse of the given commit, effectively undoing it; this is not the same as deleting a
commit outright.

```
service FileService {
    rpc RollbackCommit(CommitOp) returns (Empty) {}
}
```

## Listing a directory

```
message Directory {
    repeated string path;
    LockStatus lock_status;
    DirectoryListing contents;
    BranchResource branch;
}
message DirectoryListing {
    oneof entry {
        Directory directory;
        FileResource file;
    }
}
service FileService {
    rpc ListDirectory(repeated string path, bool recursive, bool fetch_contents) returns (repeated DirectoryListing) {}
}
```

## Path validation

These two methods check to make sure the path contained in the given `FileResource`/`Directory` both exist and
make sense for their respective types, i.e, a `FileResource`'s `path` points to a file, and the `path` of a
`Directory` points to a directory.

```
service FileService {
    rpc ValidateFilePath(FileResource) returns (bool) {}
    rpc ValidateDirPath(Directory) returns (bool) {}
}
```

# Locking

## Setting lock status

```
service FileService {
    rpc SetFileLockStatus(FileResource file, LockStatus status) returns (Empty) {}
    rpc SetDirLockStatus(Directory dir, LockStatus status) returns (Empty) {}
}
```

## Getting lock status

```
service FileService {
    rpc IsLocked(FileResource file) returns (bool) {}
}
```

## Adding a chain lock

```
message LockTarget {
    oneof target {
        FileResource file;
        Directory dir;
    }
}
service FileService {
    rpc AddChainLock(LockTarget master, LockTarget slave) returns (Empty) {}
}
```

## Removing a chain lock

```
service FileService {
   rpc RemoveChainLock(LockTarget master, LockTarget slave) returns (Empty) {}
}
```

## Listing chain lock slaves on a file

```
service FileService {
   rpc ListChainLocks(LockTarget) returns (repeated LockTarget) {}
}
```