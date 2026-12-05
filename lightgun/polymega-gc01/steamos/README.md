# Polymega GC01 light gun: Open Raven on SteamOS

Play Open Raven with the Polymega GC01 light gun on SteamOS: a Steam Deck in its dock
on a TV, or a Steam Machine. Plug the gun in and start the game from Steam as usual.
The launcher finds the gun, runs the calibration, and the gun plays player 1. Without
the gun the game starts exactly as before.

| | |
|---|---|
| Tested (2026-12-05) | Steam Deck OLED docked to a 4K TV, SteamOS, Desktop Mode, started from a terminal and from Steam: gun found, calibration (9 targets), driver, white frame drawn by the game, aim (reported accurate), trigger, reload, grenade, start, coin. Player 2 joining through a used gamepad (virtual test pad). Game without the gun unchanged |
| Gaming Mode (2026-12-05) | Calibration screen shown on the TV, calibration OK (mean error 21 px); a real Steam Controller joined as player 2 and aimed with its gyro. The gun's aim and buttons did not reach the game: another program's serial port scan hung up the gun's port. Fixed (see Troubleshooting); retest pending |
| Not yet tested | Gaming Mode gun play after that fix; a Steam Machine |
| Players | The gun is player 1. Gamepads start at player 2 |

## How it works on SteamOS

The Windows add-on draws the white frame as an always-on-top window and moves the
system mouse pointer. Neither works well in Gaming Mode. Gamescope shows only the game's
own windows, and the mouse is needed for a second player. On SteamOS, two small changes to
Open Raven take their place:

- **The game draws the frame itself** (`RAVEN_GUN_BORDER`, or F1 > Input > *Light gun
  border*): a white frame, 3.5% of the picture's short side, with a 3% black gap inside it.
  These are the settings proven with the gun on Windows.
- **The driver talks straight to the game** through a small "gun feed" file on a RAM disk
  (`/run/user/<uid>/openraven-gunfeed`, `RIO2PAD_GUNFEED`). The gun gets its own player,
  and the system pointer is never touched.
- While the gun is live, **the mouse aims for the player whose gamepad was used last**
  (player 2 until then). A Steam Controller or the Deck itself, with its gyro set to *mouse*
  in Steam Input, can therefore aim player 2 while the gun plays player 1.
- With a Deck docked, its own controls are gamepad 1. A gamepad that is **used** takes over
  the lowest player slot whose pad has not been used, so a Steam Controller becomes player 2
  as soon as you press a button on it.

`start_linux.sh` hands over to `gc01-openraven.sh`, which runs these steps:

1. `detect`: is the gun plugged in (camera `16d0:1097`, serial `0403:6015`), can the user
   open its serial port and camera, and does the Python environment work? It takes well
   under a second and does nothing when the gun is not plugged in.
2. Calibration: the driver's full-screen calibration screen. Sweep the gun across the
   screen, then shoot 9 targets (about a minute). In Gaming Mode the screen is labelled
   with the game's Steam app id (`steam_window.py`) so Gamescope shows it. After 180 s
   without a result the last calibration is used.
3. The driver starts (`gundriver.py --feed ... --no-overlay`), then the game starts with
   `RIO2PAD_GUNFEED`, `RAVEN_GUN_BORDER`, `RIO2PAD_PADSTART=2` and `RIO2PAD_PLAYERS=2`.
4. When the game ends, the driver is stopped.

If anything fails (no calibration, the driver doesn't start, a broken Python environment),
the game starts **without** the gun, exactly as it would with the gun unplugged. The reason
is written to `../logs/steamos.log`.

## One-time set-up (per machine)

In Desktop Mode, in Konsole, from the Open Raven folder:

```bash
bash lightgun/polymega-gc01/steamos/setup-steamos.sh
```

- It makes `lightgun/polymega-gc01/.venv` with numpy 2.4.4 and OpenCV 4.13.0, the versions
  the driver was tested with (about 280 MB, needs internet). The environment sits next to
  the game, so it travels with the SD card. If it was made on a machine with a different
  Python version, the script makes it again.
- It installs `70-pmgun-lightgun.rules` into `/etc/udev/rules.d/`, which needs `sudo`. On a
  Deck, set a password first with `passwd`. The rule lets the user open the gun's serial port
  and sets a 1 ms latency timer. It belongs to the machine, so run the script again on a new
  Steam Machine. (On the test Deck, SteamOS already gave the user access to the port and set
  the 1 ms timer without the rule.)

Check:

```bash
bash lightgun/polymega-gc01/steamos/gc01-openraven.sh check
```

You want `ready: yes`.

## Playing

- **Gaming Mode:** plug the gun into the dock, then start Halo: Fireteam Raven from Steam.
  Calibrate, then press side button 3 (start) to join.
- **Desktop Mode / other Linux:** `start_linux.sh` does the same; the game uses its
  `graphics.ini` resolution. Keep the picture large on the screen: the gun's camera must see
  the whole frame.
- Calibration is per gun and screen. It runs at every start by default: set
  `calibrate=if-needed` in `gc01.conf` to reuse the last one.
- `OPENRAVEN_GC01=0` starts the game without the gun even when it is plugged in.

| Gun | In the game |
|---|---|
| Trigger | Fire |
| Trigger aimed off the screen | Reload |
| Side button 1 | Reload |
| Side button 2 | Grenade |
| Side button 3 | Start / join |
| Side button 4 | Coin |
| Side buttons 3 + 4 held 1.5 s | Pause / resume the driver |

The stick has no use in the game here.

**Player 2:** press a button on the second controller to claim player 2, then press Start to
join. With the game's Steam Input layout (gyro → mouse, as set up on the Deck), the gyro
aims player 2. In Desktop Mode, a game started from a terminal gets Steam's *desktop*
controller layout, so the controller sends keyboard and mouse there, not gamepad buttons.

## Settings: `gc01.conf`

| Key | Default | |
|---|---|---|
| `calibrate` | `always` | `always`, `if-needed` or `never` |
| `calibration_timeout` | `180` | seconds before the last calibration is used instead |
| `border`, `gap` | `0.035`, `0.03` | frame and black gap. Change only one thing at a time |
| `resolution`, `max_width` | `screen`, `1920` | Gaming Mode: the game runs at the display's shape, at most 1920 pixels wide (a 4K TV gives 1920x1080), so the frame sits on the screen's edge as in calibration. Or `WxH` |
| `players` | `2` | the 2-player cabinet |
| `gun_player` | `1` | |

## Logs and trouble

`lightgun/polymega-gc01/logs/` holds `steamos.log` (each decision), `calibration.log`
(includes the fit error) and `driver.log` (lock %, aim and camera fps every 2 s). The game's
own log, `openraven/run_logs/last_play.log`, shows `light gun live`, `gun buttons ...` and
which pad is which player.

| Symptom | Look at |
|---|---|
| Game starts without the gun | `steamos.log`: the reason is in the `detect:` line |
| No calibration screen in Gaming Mode | `calibration.log`: `STEAM_GAME=... on window` must appear |
| Aim offset | Calibrate again from where you will play; stand far enough back that the whole frame stays in the camera's view |
| Gaming Mode: calibration works, but no aim or buttons in the game | `driver.log`: `gun serial: [Errno 5] Input/output error`. Another program (Wine/Proton's COM port scan, e.g. a Proton app starting with Gaming Mode) opened the gun's port and hung it up when it exited. The driver now opens the port for itself only and reopens it if it fails anyway (`(reopened Nx)` in `driver.log`) |
| Player 2 does not join | `last_play.log`: `light gun: ... is now player 2` after pressing a button on that pad |

The camera runs at 60 fps on SteamOS. (The first Desktop test ran at 30 fps: the driver asked
for a single capture buffer, which halves the rate on Linux. It now asks for two.) The feed can drop for a moment while the game loads
(`light gun feed stopped` followed by `live` again), which has no effect on play.

## Files

| File | |
|---|---|
| `gc01-openraven.sh` | detect / check / play, called by Open Raven's launchers |
| `gc01.conf` | settings |
| `setup-steamos.sh` | one-time set-up: Python environment + udev rule |
| `70-pmgun-lightgun.rules` | udev rule (serial port, latency, camera; no `/dev/uinput`) |
| `steam_window.py` | labels the calibration window for Gamescope |
| `feed_test.py` | a simulated gun for testing the game side without a gun (`GC01_TEST=sim`) |
| `../pmgun/feedout.py` | the driver's gun feed output (`gundriver.py --feed`) |
| `../profiles/openraven-steamos.json` | buttons for the feed |
