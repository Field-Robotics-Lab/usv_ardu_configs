# usv_ardu_configs

ArduRover parameter files for the Field Robotics Lab USVs used in the ME2801 labs. This repository is the configuration-management record for the fleet: one shared baseline, plus a snapshot for each boat.

Course reference pages: [ME2801 Autopilot](https://bsb808.github.io/me2801/autopilot/index.html) and the [USV startup and shutdown checklist](https://bsb808.github.io/me2801/autopilot/checklist.html).

## Layout

| Path | Contents |
|---|---|
| [`common/usv_generic.param`](common/usv_generic.param) | The baseline configuration for every USV and every lab. Configuration settings only. |
| [`auk/`](auk/), [`fulmar/`](fulmar/), [`gannet/`](gannet/), [`murre/`](murre/), [`puffin/`](puffin/) | Full parameter snapshot from each team's boat, saved from Mission Planner. |

## The baseline: `common/usv_generic.param`

Use this file to return a boat to the baseline configuration, for example at the start of a lab or after a tuning session has gone sideways.

It was derived from the Murre snapshot with all calibration and read-only values removed: compass offsets and scales, accelerometer and gyro offsets, barometer ground pressure, and statistics counters. Loading it therefore changes only the configuration settings (controller gains, rate limits, failsafes, navigation settings) and leaves the boat's sensor calibration in place.

Two things it still sets that can be boat-specific:

- **RC channel endpoints** (`RCn_MIN`, `RCn_MAX`, `RCn_TRIM`). If a boat's transmitter was calibrated separately, re-run the radio calibration after loading.
- **Compass selection** (`COMPASS_USE`, `COMPASS_USE2`, `COMPASS_EXTERN*`). Puffin and Gannet use different compass settings from the baseline (see their snapshots). Check these after loading, or re-apply the boat's values.

### Loading it in Mission Planner

1. Connect to the autopilot and open **CONFIG → Full Parameter List**.
2. **Load from file** and select `usv_generic.param`. Mission Planner shows the parameters that will change.
3. **Write Params** to save them to the autopilot. Nothing changes on the boat until you write.
4. Reboot the autopilot.

## Per-boat snapshots

Each boat folder holds a full parameter dump from that boat, including its calibration values. These are records, not files to load: a snapshot's calibration belongs to the boat it was taken from and is wrong for any other boat. To restore a boat's own configuration, load its own snapshot; to get any boat back to the baseline, load `common/usv_generic.param`.

To add or update a snapshot: in Mission Planner, **CONFIG → Full Parameter List → Save to file**, save it into the boat's folder, and commit with a message that says what changed and why. Date-prefixed names (e.g. `2026_11_30_murre.param`) make the history easier to follow.

## Changing the baseline

Edit `common/usv_generic.param` directly and commit with a message that names each parameter changed and the reason. Keep calibration and read-only values out of it, so it stays safe to load on any boat.
