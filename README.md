# Switchyard

Switchyard is a railway dispatch game written in 16-bit x86 assembly for DOS. Route incoming trains to stations **A**, **B**, **C**, and **D** by changing the switches before a train reaches the junction.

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

The repository also includes a checked-in `RC.COM`. Build from `RC.asm` to run the source documented here.

## Controls

| Screen | Input |
| --- | --- |
| Main menu | Use the arrow keys and `Enter`, or press `1` for solo and `2` for co-op. `Esc` exits. |
| Solo | Press `1`, `2`, `3`, or `4` to toggle the corresponding switch. |
| Two-player co-op | Player 1 uses `1` and `2`. Player 2 uses `J` and `K`. |
| Active run | `Esc` returns to the main menu. |
| Results | `R` replays, `M` returns to the menu, and `Esc` exits. |

A correct delivery adds a point. Five mistakes end the run. Solo mode needs ten deliveries to win, and co-op needs twenty. Trains speed up once per run as deliveries accumulate.

## How the source is organized

- **Display.** The program writes character and attribute cells to DOS text-mode video memory. The track grid and destination labels come from tables in `RC.asm`.
- **Input and timing.** The keyboard interrupt feeds a small key queue. The timer interrupt advances the clock, and the main loop consumes pending ticks.
- **Train movement.** Each update first reserves available cells, then commits the granted moves and checks deliveries.

[MIT License](LICENSE)
