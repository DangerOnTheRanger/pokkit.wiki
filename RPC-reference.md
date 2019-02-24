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

# Branch operations

## Creating a branch

```
message BranchResource {
    string name;
    string repository;
    string owner;
    optional BranchResource base;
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

# File operations

## Getting a hash

```
message FileResource {
    string filename;
    string branch;
    string repository;
    string owner;
}
message FileHash {
    string hash;
}
service FileService {
    rpc GetHash(FileResource) returns (FileHash) {}
}
```

File hashes should be stored on the server and not computed lazily or on-demand, though clients should send a computed hash whenever they send a new commit.

## Getting a file

```
message FileUrl {
    string url;
}
service FileService {
    rpc GetFileUrl(FileResource) returns (FileUrl) {}
}
```

## Committing

```
message FileData {
    string data;
}
message AddFileOp {
    FileResource resource;
    FileHash hash;
    FileData data;
}
message RemoveFileOp {
    FileResource resource;
}
message FileDiff {
    string diff;
}

message AmendFileOp {
    FileResource resource;
    FileDiff diff;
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
    rpc AddCommit(CommitData) returns (Empty) {}
}
```

