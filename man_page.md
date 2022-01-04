The output of `vland --help-more` is:

```
usage:  vland  --create  distro  [userland]  [overlay]
        vland  userland  [overlay]  [option ...]  [-- command ...]

To create a userland and overlay, run:
$  vland  --create  distro  [userland]  [overlay]
If not specified, userland=distro and overlay=userland.

To run a shell (or a commend) in a userland, run:
$  vland  overlay  [userland]  [option ...]  [-- command [arg ...]]
If userland is absent, the overlay's default userland will be used.
Any specified options are simply passed through to lxroot.
Please refer to Lxroot's documentation for details.

Supported Distros
alpine     Alpine Linux
arch       Arch Linux
void       Void Linux
void-musl  Void Linux (musl libc)

An Example
$  vland  --create  arch    #  Create an Arch Linux userland.
$  vland  arch  -nr         #  Enter the arch userland as root.

Fyi, the default location for userlands and overlays is either:
$HOME/vland  or  /vland

undocumented commands (read the source to see what they do)
  vland  --alpine-sdk  userland
  vland  --download  distro
  vland  --list
  vland  --overlay  overlay  userland
```
