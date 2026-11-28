<div align="center">

```
██████╗ ██╗  ██╗ █████╗ ████████╗ ██████╗  ██╗
██╔══██╗╚██╗██╔╝██╔══██╗╚══██╔══╝██╔═████╗███║
██████╔╝ ╚███╔╝ ███████║   ██║   ██║██╔██║╚██║
██╔══██╗ ██╔██╗ ██╔══██║   ██║   ████╔╝██║ ██║
██████╔╝██╔╝ ██╗██║  ██║   ██║   ╚██████╔╝ ██║
╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝    ╚═════╝  ╚═╝
          ░▒▓  S  E  C  -  D  E  V  ▓▒░
```

**`[ BACKUP NODE · LINKED TO BXAT01 ]`**

</div>

```console
$ ssh bxat01sec-dev@github.com
Connection established.

┌─────────────────────────────────────────────────────────┐
│  NODE ........ bxat01sec-dev                            │
│  PARENT ...... Bxat01                                   │
│  TYPE ........ backup / alternate account               │
│  MODE ........ standby + exclusive projects             │
└─────────────────────────────────────────────────────────┘

$ cat /etc/motd
```

> ### This is the backup account of [Bxat01](https://github.com/Bxat01).
> Same owner. If the main account ever has a problem, this is where everything continues.
> Some projects live here and nowhere else.

---

### `$ ls -la ./`

```text
drwxr-xr-x  projects/      projects that exist only on this account
drwxr-xr-x  mirror/        copies of work from the main account
-rw-------  README.md      you are here
```

---

### `$ ./status --verbose`

```text
[✓] main account ........ Bxat01
[✓] this account ........ bxat01sec-dev
[✓] relationship ........ same owner, linked
[✓] role ................ backup, with its own projects
[~] main account ........ side projects & tools
[~] this account ........ exclusive projects + fallback
```

---

### `$ cat ./which-account.txt`

```text
Looking for the side projects and tools?   →  Bxat01
Looking for projects not found elsewhere?  →  you're in the right place
Main account unreachable?                  →  this is the fallback
```

---

### `$ ./contact`

```text
main account → https://github.com/Bxat01
```

<div align="center">

```
> session closed_
```

</div>
