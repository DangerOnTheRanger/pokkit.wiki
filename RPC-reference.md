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

