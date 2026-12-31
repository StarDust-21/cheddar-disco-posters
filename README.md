# Cheddar Disco: posters

The live posters of **Cheddar Disco**, a nightclub world in VRChat. The world reads this repository while it runs: a new poster here hangs in the club within half an hour, without a new upload of the world.

| File | What it does |
|---|---|
| `poster1.jpg` to `poster8.jpg` | the posters. They take turns in the three frames at the entrance and the two above the pond in the VIP. Eight is the most, and Quest shows the first six |
| `posters.txt` | the VRChat group that opens when you click a poster |
| `lineup.txt` | the board **TONIGHT** at the entrance: who is playing |
| `guests.txt` | the guest DJs: who gets **GUEST DJ** above their name on the stage |

## Replace or add a poster

1. Make the poster upright, 1024 x 1448 pixels, as a jpg. Never larger than 2048 pixels.
2. To replace one, give it exactly the same name, such as `poster2.jpg`. To add one, use the next number, such as `poster6.jpg`.
3. Choose **Add file > Upload files**, drop it in and click **Commit changes**.

## Link a group

In `posters.txt`, line 1 belongs to poster 1, line 2 to poster 2, and so on.

- Write the ID of the group (`grp_...`). You find it in the address of the group's page on vrchat.com. A name may follow it: `grp_... Friday Crew`.
- Write a dash if there is no group. That poster cannot be clicked.

## Change the line-up

Open `lineup.txt`, click the pencil, change the lines and click **Commit changes**.

- One line per DJ, written the way you want to read it, such as `FRI 22:00  DJ NAME`. Six lines at most, 38 characters each.
- A line that starts with `#` is a note for yourself and is not shown.
- A line that starts with `grp_` is the group that the button **JOIN OUR GROUP** opens.

## Make somebody a guest DJ

Open `guests.txt`, click the pencil, add a line and click **Commit changes**.

- One line per guest DJ: the last day, then the name in VRChat, such as `2027-01-31 DJ NAME`.
- The name must be the same letter for letter. Copy it from the DJ's profile on vrchat.com; capitals do not matter. If the DJ changes their name, the new name must be on the list.
- Write the day as `2027-01-31` (or `31-01-2027`). It runs until noon (UTC) of the day after. Without a day in front, the DJ stays a guest DJ until you take the line away.
- A line that starts with `#` is a note for yourself.
- Add a DJ a day ahead: the club looks for a new list every half hour.

A guest DJ who presses LOCK on the stage gets **GUEST DJ** above their name, and CHEDDAR TIME and BLACKOUT rest shorter for as long as they play. Nothing else changes.

## Please note

This repository is public: everybody can see what is in it. Only add posters that are yours, or that the group gave permission for. In `guests.txt` and `lineup.txt`, write only names from VRChat, never real names.
