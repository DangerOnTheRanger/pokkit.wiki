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

## Listing branches

```
service BranchService {
    rpc ListBranches(RepositoryResource) (repeated BranchResource) {}
}
```

# File operations

## Getting a hash

```
message FileDiff {
    string diff_url;
    string parent_hash;
}
message FileContents {
    string hash;
    oneof content_info {
        FileDiff diff;
        string content_url;
    }
}
message FileResource {
    string filename;
    optional FileContents contents;
    BranchResource branch;
}
service FileService {
    rpc GetHash(FileResource) returns (string) {}
}
```

File hashes should be stored on the server and not computed lazily or on-demand, though clients should send a computed hash whenever they send a new commit.

## Getting a file

```
service FileService {
    rpc GetFile(FileResource) returns (FileContents) {}
    rpc GetFileFromHash(string hash) returns (FileContents) {}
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
    string name;
}
message DirectoryListing {
    oneof entry {
        Directory directory;
        FileResource file;
    }
}
service FileService {
    rpc ListDirectory(string path) returns (repeated DirectoryListing) {}
}
```