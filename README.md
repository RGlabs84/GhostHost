<p align="center"><img src="images/ghosthost.png" width="140" alt="GhostHost"></p>

<h1 align="center">GhostHost</h1>

<p align="center"><b>Turn a spare PC into a server for your games and websites. Then forget it is there.</b></p>

<p align="center"><a href="https://github.com/RGlabs84/GhostHost/releases/latest"><b>Download</b></a> · <a href="#first-start">First start</a> · <a href="skills/ghosthost/SKILL.md">Skill for AI agents</a> · <a href="CHANGELOG.md">What is new</a></p>

![Two machines in the GhostHost app](images/overview.png)

GhostHost is a small operating system for home servers. You start a PC from a stick, and from then on it needs no screen, no keyboard and no Linux
knowledge. You run it from an app, a small ghost on your desktop, or the command line.

**It was made for one job: that nobody loses a world, and nobody has to get up for it.**

## Why it is different

**The system is one file of 71 MB.** No package manager, no shell, no login, no leftovers. An update replaces that one file. Extras for graphics cards, Python and ordinary
Linux programs are five more, and are never changed in place. There is nothing to maintain, and very little to break into.

**An update cannot lock you out.** The new version is on trial for 90 seconds. If it does not come up on the network, the machine goes back to the old one by itself.

**It never says "done" on trust.** Every backup is read back from the disk and compared, file by file, before it counts. When a server moves to another machine, every file
is compared before the new one starts, and the old copy stays.

**It knows when somebody is playing.** A restart waits, or is refused, while players are online. A server is stopped the gentle way, and the machine waits for the
line that says the world is saved.

**Servers cannot reach each other.** Each has walls of its own and sees only its own folders. A bad mod in one game cannot read the passwords of another.

**It works on the PC you have.** The machine that runs our websites, a Discord bot and an AI service is a small Celeron from 2018. Sixteen programs together use about 6% of it.

## What it can do

| | |
|---|---|
| **Game servers** | Valheim runs on it with real players: one server with 72 mods and a world of six million objects, one with crossplay. Player counts, restarts when empty, bans, logs, the processor cores each one may use, or a pair of cores for itself while people play |
| **Backups** | On a schedule, after saves, after every stop and before every change. Older saves are tidied away. Putting one back is one command |
| **Websites and tools** | Most programs made for Linux, and anything in Python or Node.js. Secrets lie in a vault and never in a settings file |
| **Several machines as one** | Move a server from one to the other. Players keep the same address: one machine passes them on to where the server runs now |
| **Files** | Network folders for Windows and Linux, also straight into a server's own settings and worlds |
| **From outside** | A built-in VPN (WireGuard). Nothing else has to be open but the games themselves |
| **Hardware** | Fans that follow the graphics cards, disk health, temperatures, processor power. Graphics cards for AI work: each kept for one program, with its own limits, and it says why it is slow |
| **Power cuts and cables** | One machine watches over another and switches it on again over the network. Two network cables stand in for each other |

![One game server in the app](images/server.png)

## The ghost on your desktop

A small window that tells you how everybody is, in one look. Three designs, and a ghost that shows its mood.

<p align="center"><img src="images/widget-night-watch.png" width="300" alt="The widget: The Night Watch"> <img src="images/widget-control-room.png" width="300" alt="The widget: Control Room"></p>

## Let an AI agent run it

GhostHost was built to be run by AI agents as well as by people. The commands answer in plain sentences, dangerous ones show first what they would do, and a machine refuses
to stop a server with players on it.

**[skills/ghosthost/SKILL.md](skills/ghosthost/SKILL.md)** teaches an agent all of it: the commands, the order of things, what it must never do, and when it has to
ask you. For Claude Code, copy the folder to `~/.claude/skills/ghosthost`. Other agents can read the same file. It also comes with the Linux download.

Then just say it: *"Put my Valheim server on the box in the cellar and back it up every hour."*

## Measured, not promised

| | |
|---|---|
| Off the network during an update | **34 seconds** on a small Celeron with 17 programs, **53** on a Ryzen 7600X with three game servers |
| Start-up in a virtual machine | **16 seconds** |
| Called over the network, from fully off to answering | **66 seconds** |
| Automatic tests every version has to pass | **641**, and whole start-ups in virtual machines |
| Commands that work without your key | **2 of 73**: "are you there", and the question machines ask to recognise each other |
| Known security holes in the libraries inside that can be reached | **0** (28 December 2026) |

## Safe by default

- Every connection is encrypted, and a machine takes orders only from someone with its key. Wrong keys raise an alarm.
- Passwords and keys go into a vault. They can be replaced, never read out.
- It does not call home. The only thing a machine asks the internet by itself is the time. There is no account and nothing to sign up for.

## First start

**The stick is erased, and so is the disk you install GhostHost on. Start it only on a PC whose disks hold nothing you need.**

**You need:** a 64-bit PC (about 2009 or newer) that starts with UEFI, with Secure Boot off · a network cable · 4 GB of memory or more · a USB stick of 4 GB or more · a
computer with a current Linux to control it from (glibc 2.44 or newer, as in Arch and its relatives).

1. Download `ghosthost-usb.img`, `GhostHost-Linux-x64-<version>.tar.zst` and `SHA256SUMS`, and check them: `sha256sum -c SHA256SUMS`
2. Unpack the archive and run `./install.sh`. It installs the app, the widget and `ghost-ctl` for you alone, without root.
3. Write the image to the stick. **Check the name twice:**
   `sudo dd if=ghosthost-usb.img of=/dev/sdX bs=4M conv=fsync status=progress`
4. Put the stick in again, open it, and give it a key of its own: `ghost-ctl prepare-usb /path/to/the/stick`
5. Start the PC from the stick. `ghost-ctl discover` finds it, and the app shows it.
6. To put it on the PC's disk: `ghost-ctl install <address> /dev/<disk>` shows what would happen. With `--apply` it does it.

`ghost-ctl --help` lists everything else.

## Tested on

GhostHost is made for any 64-bit PC with UEFI. This is what it has really run on so far:

| | |
|---|---|
| **Boards and processors** | ASRock J4105M (Intel Celeron J4105) · ASUS TUF GAMING B650E-PLUS WIFI (AMD Ryzen 5 7600X) · virtual machines (KVM) |
| **Graphics cards** | AMD Instinct MI25 · AMD BC-160. The drivers for Intel cards, and for NVIDIA from the GTX 16 and RTX 20 series on, are in the image |
| **Drives** | NVMe SSD · SATA SSD · SATA hard disk · USB stick |
| **Network** | cable up to 2.5 Gb/s, and two cables as a safety line |
| **Servers** | Valheim with crossplay · Valheim with 72 mods and six million objects · websites · a Discord bot · an AI service |
| **Controlled from** | an Arch-based Linux |
| **In virtual machines** | moving a server to another machine with one command · switching a machine on when a player knocks |

**It runs on something that is not in this list? [Tell us](https://github.com/RGlabs84/GhostHost/issues), and it goes in.**

## Good to know

- Keep a copy of your worlds somewhere else too, as with every server.
- The key on your computer opens your machines. Keep it safe: `~/.config/ghosthost/`.
- Never send port 7780 from the internet to a GhostHost machine. For access from outside there is the VPN.
- **Do not use version 0.1.0.** It sent its key over your network unencrypted. Fixed since 0.1.14.

## Terms

Free to use, at home and in a business. This page has the downloads; the source is not public, and changed versions may not be published: [LICENSE](LICENSE.txt). The Linux kernel
and the other programs inside keep their own licences: [THIRD-PARTY.md](THIRD-PARTY.md).

Found a security problem? [SECURITY.md](SECURITY.md). Anything else: open an [issue](https://github.com/RGlabs84/GhostHost/issues).

<p align="center">Made by Ross Gilson / RGlabs</p>
