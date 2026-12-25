# What is new

## 0.1.21

The first public version since 0.1.0. Nearly everything is new or rebuilt.

**Safer**

- Every connection is encrypted. **0.1.0 sent its key over the network in the open: please do not use it any more.**
- Each server has walls of its own: another user, only its own folders, no view of the others.
- Machines can have different keys, and a key can be replaced over the network.
- The library that unpacks server packages is up to date (six known holes in the old one).

**Backups and worlds**

- Backups on a schedule, after saves and after every stop. Every file is read back before a backup counts. Old saves are tidied away.
- A server moves to another machine with one command: every file is compared, and the old copy stays.
- Game servers can have a part of the drive of their own.

**Network**

- One machine takes the players for all of them and passes them on to where the server runs.
- Shared folders for Windows and Linux, and other computers' folders for your servers.
- A built-in VPN (WireGuard) as the way in from outside.
- Two network cables as a safety line for each other.

**Hardware**

- One machine switches another on again after a power cut.
- Fans that follow the graphics cards, disk health, processor power and clock.
- Faulty updates are taken back by the machine itself.

**New programs**

- The app and `ghost-ctl` for Linux, and the GhostHost widget: a small ghost that shows how your machines are.
- A skill document, so that an AI agent can run your servers.

**Terms:** free to use, closed source. 0.1.0 was under the AGPL, and copies of it stay so.
