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
get file (takes branch and filename, returns URL to the file, not the file itself)
new file (raw file data)
change file (single diff)
delete file (name/path of the file)
