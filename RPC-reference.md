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

```
message BranchResource {
    string name;
    RepositoryResource repository;
    BranchResource base;
}
service BranchService {
    rpc CreateBranch(BranchResource) (Empty) {}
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
    rpc ListBranches(RepositoryResource) (repeated BranchResource) {}
}
```

# File operations

## Getting a file

```
message FileDiff {
    string diff_url;
    FileContents parent;
}
message FileContents {
    oneof content_info {
        FileDiff diff;
        string content_url;
    }
}
messaged LockStatus {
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
message AddFileOp {
    FileResource contents;
}
message RemoveFileOp {
    FileResource resource;
}
message AmendFileOp {
    FileResource resource;
}
message CommitData {
    oneof commit_info {
        AddFileOp add_info;
        RemoveFileOp remove_info;
        AmendFileOp amend_info;
    }
}
message CommitOp {
   repeated CommitData data;
}
service FileService {
    rpc AddCommit(CommitOp) returns (Empty) {}
}
```

## Listing a directory

```
message Directory {
    repeated string path;
    LockStatus lock_status;
    DirectoryListing contents;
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