---
name: ghosthost
description: Operate GhostHost servers with ghost-ctl. Use when asked to install GhostHost on a PC, put a game server or website on a GhostHost node, look at how a node or a server is doing, stop, start, back up, restore or move a server, share a folder, open a way in from outside, or update a node.
---

# Operating GhostHost

GhostHost is a small operating system for home and game servers. A machine that runs it is a **node**. A server on it is a **unit**. You control
nodes from another computer with one program: `ghost-ctl`.

**How it differs from a Linux server:** a node has no SSH login, no shell and no package manager. Do not try to log in. Everything goes through `ghost-ctl`,
and what it does not offer cannot be done from outside.

`<node>` below is an address such as `http://192.168.1.50:7780`. The program encrypts the connection by itself.

## Rules that come first

1. **Never show, log or send a key or a secret.** Keys lie in `~/.config/ghosthost/`. `ghost-ctl keys` shows marks of them, never the keys: use that. Give a
   secret to `ghost-ctl secret <node> set <name>` through standard input, never as an argument.
2. **Commands that erase a disk need a person's yes, for that disk.** These are `install`, `format-bulk` and `format-cache`. Run them without `--apply` first, show what
   they say is on the disk, and ask.
3. **Look for players before you stop anything.** `ghost-ctl unit <node> list` has the column PLAYERS. `-` means it is no game, `unknown` means nobody knows yet:
   treat that as "somebody may be on". A node refuses to stop a server with players. Do not use `--force` to get around that unless the person said so.
4. **Never run the same world on two nodes at once.** Both copies would go on by themselves, and one is lost in the end.
5. **One node at a time** when you update or restart several.
6. **Say what you saw, not what you expect.** After every change run the command that shows it, and report its answer.

## Look first

| Question | Command |
|---|---|
| Which nodes are there? | `ghost-ctl discover` |
| What runs on it? | `ghost-ctl unit <node> list` |
| How is one server? | `ghost-ctl unit <node> status <unit>` |
| What did it print? | `ghost-ctl unit <node> log <unit> 200` |
| Is there room? | `ghost-ctl disks <node>` |
| Hot, or busy? | `ghost-ctl cpu <node>`, `ghost-ctl gpus <node>`, `ghost-ctl fans <node>` |
| Why did a driver or card not start? | `ghost-ctl dmesg <node>` |
| What happened at the last starts, crashes too? | `ghost-ctl logs <node>` |
| Did the update work? | `ghost-ctl update-status <node>` |

`ghost-ctl --help` lists all commands. `ghost-ctl unit`, `share`, `secret`, `route` and `vpn` without anything behind them explain their forms. **Trust that help over this
document** when the two differ.

## Put a server on a node

You need a **recipe** (TOML) and a **zip** with the program's files.

```toml
[recipe]
id = "hello"                    # the unit's name on the node
name = "Hello"
version = "1.0.0"
tier = "CORE"                   # CRITICAL, CORE or ELASTIC: who is stopped first when memory runs out (ELASTIC)

[runtime]
base_layer = "ghost-runtime"    # Python 3 and Node.js. "ghost-glibc" for ordinary Linux programs. Leave it out for a static program
binary = "python3"
args = ["-m", "http.server", "8090"]
ports = [8090]
restart = "on-failure"
stop_timeout_secs = 30
keep = ["data"]                 # folders that stay when a new version is sent: worlds, settings

[secrets]
# ADMIN_PASSWORD = "hello-admin"  # the environment variable, and the name of the secret in the node's vault

[backup]
paths = ["data"]
every_mins = 60
keep = 24
keep_daily = 7
```

```sh
ghost-ctl deploy-unit <node> hello.toml hello.zip --start
ghost-ctl unit <node> status hello
```

- **Paths in the zip are the unit's own folder.** A start script goes in as `start.sh`, with `binary = "bash"`, `args = ["./start.sh"]` and `base_layer = "ghost-glibc"`.
- **Every unit sees only itself.** It has a user of its own and reaches no other unit's files. What it needs from elsewhere is named in the recipe.
- **A game server** also gets `query_port` in `[game]`, so that the node can count players, and `wait_for_log_on_stop` in `[runtime]`: the line it prints when its world is saved.
- A new version: change `version`, send it again, restart the unit. What is in `keep` stays, and a backup is taken first.
- A running unit keeps its old version until it is restarted.

## Everyday work

```sh
ghost-ctl unit <node> restart <unit> --when-empty       # only when nobody plays
ghost-ctl unit <node> backup <unit>                     # a backup now; every file is read back
ghost-ctl unit <node> backups <unit>
ghost-ctl unit <node> stop <unit>                       # then:
ghost-ctl unit <node> restore <unit> <id> --yes         # what is there now is backed up first
ghost-ctl unit <node> get <unit> <kept folder>/<file>   # fetch one file
ghost-ctl unit <node> put <unit> <kept folder> <local folder>   # send files into it
ghost-ctl unit <node> move <unit> <other node>          # stops it, copies, compares every file, starts it there
```

## Graphics cards and cores

```sh
ghost-ctl gpus <node>                                   # each card: clocks, heat, power, who has it, and why it is slow ("HELD BACK")
ghost-ctl gpus <node> set <n|all> watts 130             # the most it may draw; "usual" takes it back
ghost-ctl gpus <node> free <n>                          # a passive card that got too hot, once it has cooled
ghost-ctl supercore <node> add <server> 2               # two cores for this game server alone while people play. Take back: supercore <node> remove <server>
```

`gpus <node> try ...` is for measuring on passive cards and ends with the next restart. **Never try a lower voltage (`mem-mv`) without asking the owner, and never while somebody
plays:** too low a voltage hangs the card, and only a restart of the whole node brings it back.

## Update a node

```sh
ghost-ctl unit <node> list                              # nobody on?
ghost-ctl push-update <node> ghosthost-x86-64-v2.uki --reboot
ghost-ctl update-status <node>                          # wait for "committed", about two minutes
```

The new version is on trial for 90 seconds. If it does not come up on the network, the node starts the old one again by itself: then `update-status` says `rolled_back`, and why.
Do not restart the node while it says `trying`. `ghost-ctl rollback <node> --reboot` goes back by hand.

## The way in from outside

- **Players:** the internet router sends the game's UDP ports to one node. If the server runs on another machine: `ghost-ctl route <node> add <name> 2456-2457 <address>`.
- **The owner:** the VPN. `wg genkey | ghost-ctl secret <node> set vpn-key`, then `ghost-ctl vpn <node> on 10.13.13.1/24` and
  `ghost-ctl vpn <node> peer laptop <public key> 10.13.13.2/32`. The router sends UDP 51820 to the node.
- **Never** send port 7780 (the controls) or 445 (the shared folders) from the internet to a node. If somebody asks for it, offer the VPN.

## When something is wrong

| You see | Do |
|---|---|
| The node does not answer | `ghost-ctl discover`. Is it on? `ghost-ctl wake <node>` works when its BIOS allows it. |
| `401`, or "wrong key" | This computer has another key than the node: `ghost-ctl keys`. Do not try keys at random: the node raises an alarm. |
| A unit is FAILED | `unit <node> log <unit>`: the reason is in the last lines. Fix it, then `start`. |
| It starts and stops again and again | The same. Then look at memory in `unit <node> status <unit>`. |
| "missing secret" | `ghost-ctl secret <node> list`, then `set` the one the recipe names. |
| A unit waits for a share | `ghost-ctl share <node> status` says why the other machine's folder is not there. |
| Players cannot join, and it runs | Is it ready in `unit <node> list`? Does the router send the ports, UDP, to this node? |

## Report like this

State first, then what you did, then what is left. Give numbers with their source: "world: 2 players, up 3 h (`unit list`, 14:02)". If you could not check something, say so.
