# Switchyard

![Read the train · Destination A to D  /  Set the route · Four switches  /  Deliver · Solo 10  /  Co-op 20](.github/images/guide.svg)

Switchyard is a railway dispatch game written in 16-bit x86 assembly for DOS. Route incoming trains to stations **A**, **B**, **C**, and **D** by changing the switches before a train reaches the junction.

[**Download the DOS build**](https://github.com/aliabdullah-se/Railway-Controller-AssemblyLanguage/releases/tag/v1.0.0)

## Screenshots

<img src=".github/images/gameplay.png" alt="Solo run in DOSBox. Lettered trains move along the track between two entries and stations A to D, with switch states listed on the right." width="640">

Each train shows its destination letter. The panel on the right lists where every switch currently points.

<img src=".github/images/menu.png" alt="Switchyard main menu with single player, two-player co-op and exit options" width="640">

## Build and run

Use NASM to assemble [`RC.asm`](RC.asm) and DOSBox to run the resulting DOS program. From the repository root, assemble a fresh executable named `SWITCH.COM`.

```text
nasm -f bin RC.asm -o SWITCH.COM
```

In DOSBox, mount the checkout and launch the executable. Replace the example path with your local repository path.

```text
mount c "C:\path\to\Railway-Controller-AssemblyLanguage"
c:
SWITCH.COM
```

The release includes an assembled `SWITCH.COM`. Build from `RC.asm` if you change the source.

## Controls

| Screen | Input |
| --- | --- |
| Main menu | Use the arrow keys and `Enter`, or press `1` for solo and `2` for co-op. `Esc` exits. |
| Solo | Press `1`, `2`, `3`, or `4` to toggle the corresponding switch. |
| Two-player co-op | Player 1 uses `1` and `2`. Player 2 uses `J` and `K`. |
| Active run | `Esc` returns to the main menu. |
| Results | `R` replays, `M` returns to the menu, and `Esc` exits. |

A correct delivery adds a point. Five mistakes end the run. Solo mode needs ten deliveries to win, and co-op needs twenty. Trains speed up once per run as deliveries accumulate.

## Dispatch reference

Read the train letter first. For a shared route, set the downstream exit before the train reaches it.

| Switch | First position | Alternate position |
| --- | --- | --- |
| 1 | Direct to A | Shared track |
| 2 | Direct to D | Shared track |
| 3 | Exit to B | Continue toward switch 4 |
| 4 | Station C | Station D |

The speed change comes at **6 of 10** correct deliveries in solo mode and **12 of 20** in co-op. In co-op, call out the destination when sending a train onto the shared track so the other player can prepare the exit.

## One route to practise

For a train entering at switch 1 with destination C, set switch 4 toward C and switch 3 toward switch 4. Then send the train from switch 1 onto the shared track. Watch for another train before changing the downstream switches again.

The keyboard queue uses 16 positions and reserves one to distinguish full from empty. It can hold 15 unread events while the main loop processes timer ticks.

## How the source is organized

- **Display.** The program writes character and attribute cells to DOS text-mode video memory. The track grid and destination labels come from tables in `RC.asm`.
- **Input and timing.** The keyboard interrupt feeds a small key queue. The timer interrupt advances the clock, and the main loop consumes pending ticks.
- **Train movement.** Each update first reserves available cells, then commits the granted moves and checks deliveries.

[MIT License](LICENSE)
