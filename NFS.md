## Menuconfig

```
File systems  --->
  Network File Systems  --->
    <M> NFS file system support
    [*]   Provide NFSv3 client support
    [ ]     Provide client support for the NFSv3 ACL protocol extension
    [ ]   Provide NFSv4 client support (EXPERIMENTAL)
    [*]   Allow direct I/O on NFS files
    <M> NFS server support
    [*]   Provide NFSv3 server support
    [ ]     Provide server support for the NFSv3 ACL protocol extension
    [ ]     Provide NFSv4 server support (EXPERIMENTAL)
    [*]   Provide NFS server over TCP support
    [ ] Support for rpcbind versions 3 & 4 (EXPERIMENTAL)
```

## Files

* fs/exportfs/exportfs.ko
* fs/nfsd/nfsd.ko
* fs/nfs/nfs.ko
* net/sunrpc/sunrpc.ko
