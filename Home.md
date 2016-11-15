# Container/Overlay
leverage overlayfs with lxd containers

### WORK IN PROGRESS; ROUGH DRAFT
Will likely malfunction on your system. Happy tinkering!

___

## Container/Overlay
`Container/Overlay` builds a `base` container and leverages `overlayfs` to re-use the base-system's `rootfs` for additional containers. Changes respective to this [read-only] rootfs (`/lower`) will be stored seperately, in a configurable directory (`/upper`) 

For now, it simply calls the `lxc` client and `sudo mount` to take care of the overlay - so can be used alongside your existing environment.

lxd cannot distinguish between normal and overlaid containers.

> usage: cor action|help [containerName|topic]


1. [Gains](#gains)
2. [Goals](#goals)
3. [OverlayFS](#overlayfs)
4. [Base-system](#base-system)
5. [Empty](#empty)

___

## Gains
`Container/Overlay` effectively layers an OS - with its binaries, libraries and interpreters - from individual applications and/or their configuration. This does not mean you should swap an OS out from under an app and expect it to work, but -- there are myriad gains.

some highlights:
- near-instant, easily automated system updates across thousands of containers
- single shared rootfs saves ~5GB per container
- overlayfs' efficient memory usage saves ~512MB per container by keeping a single rootfs in-memory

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

## OverlayFS
`OverlayFS` takes the `/lower` directory, merges it with the `/upper` directory, and mounts the end-result at `/merged`. Changes made under `/merged` will be persistently stored under `/upper`.

`OverlayFS` is efficient with in-memory file caches. Every `read()` on any `/merged` where the end-result is a file from `/lower`, the file will be loaded into memory only once. Multiple containers doing a `read()` on the same file in `/lower` will result in a single file in memory, which will be referenced by all other containers - unless overwritten in `/upper`.

___

## Base-system
The base-system built by `Container/Overlay` is conveniently called `base`. Can't miss it.
It's a normal lxd container. You can interact with it as you would any other;
- lxc start base
- lxc exec base /bin/bash
-	# update system, install tools, etc
- etc ..

The base-system's rootfs is used as the `lower/` directory, so changes made to the `base` container will be reflected in every overlay-enabled container -- as long as the container in question has not made a local copy, thus storing it in the `upper/` directory.

___

## Empty
That leaves one more default container. called `empty`. As you'd guess, it's empty. It serves a single purpose - to be copied around without having to copy an entire rootfs.
