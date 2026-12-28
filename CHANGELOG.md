# What is new

## 0.1.23

**Graphics cards**

- Every card by itself, in the app, in the widget and in `ghost-ctl gpus <node>`: load, the clock of the core and of the memory, temperatures, power against its limit, memory in
  use.
- **Why a card is slow, and since when:** at its power limit, warm, resting, held down because it got too hot, a fan that is not right. With the averages of the last minute.
- **To try: a power limit that follows the heat,** for passive cards (AMD Instinct MI25): full power while a card is cool, less as it warms up. Off until you ask for it
  (`ghost-ctl gpus <node> set all ramp on`), because it is not finished: at 165 W our own two cards still got warm enough to take a rest.
- Limits for one card, in force within a second and kept: `ghost-ctl gpus <node> set <n> watts 130`. The power limit also for AMD cards with a fan of their own.
- A card that got too hot can be freed once it has cooled, without a restart. A card that hangs or rests raises an alarm.
- A program on the machine can read the cards' numbers from a file, for a status page for example. Read only, without a key and without the network.

**Game servers**

- **Super Core:** while somebody plays, a server can have processor cores for itself: its busiest thread alone on the first, everything else of it on the core beside it. Five minutes
  after the last player they are given back. Off until you ask for it: `ghost-ctl supercore <node> add <server> 2`. **New:** tested by itself, not yet on a long evening with players.

**Safer**

- A library of the widget, which talks to the desktop, had a hole (a program on your computer could cut the widget off from the desktop). Fixed.
- Linux kernel 7.3.11.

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
