# Container/Overlay
`Container/Overlay` builds a `base` container and leverages `overlayfs` to re-use the base-system's `/rootfs` for additional containers. Overlays building on top of a base filesystem allow for near-instant horizontal scaling, as well as near-instant global system updates.

Changes respective to the [read-only] rootfs (`/lower`) will be persistently stored in a configurable directory (`/upper`). For now, `cor` simply calls the `lxc` client and `sudo mount` to take care of the overlay - so can be used alongside your existing environment.

lxd cannot distinguish between normal and overlaid containers.   
> usage: cor action|help [containerName|topic]

1. [Gains](#gains)
2. [Goals](#goals)
3. [Base-system](#base-system)
4. [OverlayFS](#overlayfs)
5. [Empty](#empty)

___
## Gains
`Container/Overlay` effectively layers an OS - with its binaries, libraries and interpreters - from individual applications and/or their configuration. This does not mean you should swap an OS out from under an app and expect it to work, but -- there are myriad gains. Some highlights:
- [x] near-instant, one-shot system updates across thousands of containers
- [x] single shared rootfs saves ~5GB per container
- [x] overlayfs' efficient memory usage saves ~512MB per container by keeping a single rootfs in-memory

___
# Goals
- [x] compatible with vanilla lxd
- [x] survive hypervisor reboots
- [x] rebuild base-system
- [x] remount overlay per container
- [ ] conditional 'remount all' feature (simplifies reboots)
- [ ] clone feature -- new container with `/upper` copied from ..
- [ ] link clone feature -- for clusters: new container with `/upper` linked to ..
- [ ] rewrite to use lxd API rather than the binary client
- [ ] rewrite to client/daemon model (python?)

___
## Base-system
The base-system built by `Container/Overlay` is conveniently called `base`. Can't miss it.  
It's a normal lxd container. You can interact with it as you would any other;
- lxc start base
- lxc exec base /bin/bash
-	update system, install tools, etc

The base-system's rootfs is used as the `/lower` directory for `overlayfs`, so changes made to the `base` container will be reflected in every overlay-enabled container -- as long as the container has not made a local copy, storing it in the `/upper` directory.

___
## OverlayFS
`OverlayFS` merges a container's `/upper` directory - which contains its persistent storage - with the base system's rootfs (`/lower`). The result is mounted at `/merged` -- in this case, the container's rootfs. Changes made under `/merged` will be persistently stored under `/upper`.

`OverlayFS` is very efficient with in-memory file caches. Every `read()` on a `/merged` where the end-result is a file from `/lower`, the file is loaded into memory once. Multiple containers doing a `read()` on the same file in `/lower` will result in a single file in memory, which will be referenced by all containers - unless explicitly overwritten in `/upper`.

___
## Empty
That leaves one more default container. called `empty`. As you'd guess, it's empty.  
It serves a single purpose - to be copied around without having to copy an entire rootfs.
