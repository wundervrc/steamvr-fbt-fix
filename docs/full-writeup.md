# SteamVR full-body tracking on Linux with a non-lighthouse HMD

Solved 2026-08-23 on CachyOS. SteamVR 2.17.7, on the SteamVR beta and the Steam
client beta. Quest 2 over Steam Link, 4x Watchman dongles, 2x VIVE Tracker 3.0 MV,
2x Tundra Tracker, 2x base stations.

## Symptom

Lighthouse trackers do not appear in SteamVR at all. The same trackers work
perfectly under the WiVRn stack.

## Root cause

**SteamVR only completes device activation for the driver that provides the HMD.**
With Steam Link the HMD comes from `driver_vrlink`, so `driver_lighthouse` is left
half-initialised.

This is *not* "the lighthouse driver fails to load", which was the wrong theory.
The driver loads fine and does real work: it opens every dongle, negotiates with
the tracker, reads its firmware config, and parses `lighthousedb.json`. What never
happens is the final activation handshake.

### How to recognise it in the log

`~/.local/share/Steam/logs/vrserver.txt`. The signature is an activation that
starts and never finishes:

```
[Info] - Driver 'lighthouse' started activation of tracked device with serial number 'LHR-XXXXXXXX'
                      ... and no matching "finished adding tracked device" line
```

Compare a healthy driver, which always pairs the two:

```
[Info] - Driver 'vrlink' started activation of tracked device with serial number 'VRLINKHMDQUEST2'
[Info] - Driver 'vrlink' finished adding tracked device with serial number 'VRLINKHMDQUEST2'
```

The secondary tell is the tracker's radio link resetting once per second, forever,
because the device never attaches:

```
lighthouse: LHR-XXXXXXXX: Transition to protocol version 0
lighthouse: LHR-XXXXXXXX: Protocol versioning supported, requesting 1
lighthouse: LHR-XXXXXXXX: Transition to protocol version 1
   (repeats every ~1s indefinitely)
```

`Driver lighthouse has no suitable devices.` also appears at startup. That one is a
red herring on its own. It just means the driver provides no HMD, and it shows up
even in a working configuration.

## Fix

With **SteamVR fully closed**, because it rewrites this file on exit, in
`~/.local/share/Steam/config/steamvr.vrsettings`:

```json
"steamvr" : {
   "activateMultipleDrivers" : true
},
"driver_lighthouse" : {
   "enable" : true
}
```

`activateMultipleDrivers` is the one that does the work. `driver_lighthouse.enable`
was a no-op here: the key was absent from `steamvr.vrsettings`, absent from
SteamVR's global `default.vrsettings`, and absent from the lighthouse driver's own
`default.vrsettings`. SteamVR uses `enable` only to turn drivers *off* (`driver_imu`,
`driver_knuckles`, `driver_utah`, `driver_gamepad` and `driver_amdwvr` all ship
`enable: false`), so an absent key means enabled, and the lighthouse driver was
already loading before the fix. It is set anyway as a defensive measure, for anyone
who disabled the driver by hand while troubleshooting.

## Verifying

Trackers activate **only once an HMD is actually connected**. Launching SteamVR
with the headset off shows the trackers still stuck in the pending state, which
looks identical to the original bug. Connect the headset before concluding
anything.

A healthy result looks like this:

```
Driver 'lighthouse' finished adding tracked device with serial number 'LHR-XXXXXXXX'
Driver 'lighthouse' finished adding tracked device with serial number 'LHB-XXXXXXXX'
Driver 'lighthouse' finished adding tracked device with serial number 'LHB-YYYYYYYY'
lighthouse: LHR-XXXXXXXX C: ----- BOOTSTRAPPED base XXXXXXXX (immediate) distance 2.95m -----
lighthouse: LHR-XXXXXXXX C: ----- CALIBRATED base XXXXXXXX at pitch 40.94 deg roll 4.59 deg -----
lighthouse: LHR-XXXXXXXX C: ----- RELATIONSHIP bases XXXXXXXX <-> yyyyyyyy distance 4.30m, angle 169.61 deg -----
```

Base stations (`LHB-*`) attach as tracked devices too, and `BOOTSTRAPPED`,
`CALIBRATED` and `RELATIONSHIP` mean real optical lock, not just enumeration.

## Remaining step: space calibration

Steam Link tracks inside-out, so the trackers arrive in a completely different
coordinate universe. They will appear offset or drifting even when tracking
perfectly. Run **OpenVR-SpaceCalibrator** (`openvr-space-calibrator-linux`, AUR)
once per room setup.

It worked out of the box here with no configuration needed. One wrinkle: installing
it **registers a new OpenVR driver with SteamVR**, so SteamVR must be restarted
before it shows up. If SteamVR was already running, restart it and reconnect your
headset. With Steam Link that means reconnecting from inside the headset too.
Nothing is broken if it does not appear immediately, it just has not been picked up
yet.

Note `motoc` does *not* help here. It calibrates against monado and WiVRn, not a
SteamVR session. (`~/.config/motoc/last.json` holds the WiVRn side calibration:
`WiVRn HMD` to `LHR-YYYYYYYY`.)

## Playspace mover (optional)

Not required for tracking, but part of a complete FBT setup. OVR Advanced Settings
runs fine under Proton, and applying a playspace mover binding to it works.

Configure it in **desktop mode** rather than from inside VR. In-headset interaction
with its panel was unreliable, while the desktop window worked perfectly. That is
the part worth knowing.

On why OVRAS: playspace mover did not show up in the list of binding options at a
glance, so OVRAS was the familiar fallback from Windows. Adding it to Steam as an
external application might have surfaced it, but that was never tested, and since it
does appear in the Steam overlay in VR that may not be the explanation either. Read
this as one route that works, not as a recommendation over the native options.

## Things that turned out not to be the problem

- **udev, permissions, pairing.** Provably fine. WiVRn runs Valve's lighthouse
  binary in-process (`use-steamvr-lh: true` in `~/.config/wivrn/config.json`) and
  the trackers work there.
- **WiVRn holding the dongles.** A real hazard in general, since two processes
  cannot own the same lighthouse USB devices, but WiVRn was not running here.
- **Dongles hotplugged after SteamVR started.** SteamVR enumerates receivers once
  at init, so this *is* a real failure mode, but all four were present at startup.
- **Tracker role assignment.** Not required. VRChat's own FBT calibration handles
  unassigned trackers. SteamVR logs `Not autobinding role for device path:
  /devices/htc/vive_trackerLHR-XXXXXXXX`, which is harmless.

## Script

Installed as `steamvr-fbt-fix`, see the README.

```
steamvr-fbt-fix            # patch settings (stops SteamVR first)
steamvr-fbt-fix --launch   # patch, launch SteamVR, watch the log for activation
steamvr-fbt-fix --check    # report state, change nothing
steamvr-fbt-fix --revert   # restore the newest backup
```

It backs up `steamvr.vrsettings` before editing, stops SteamVR first and waits for
all of its processes to exit (since SteamVR would overwrite it), checks for the dongles, warns if WiVRn
or monado is holding them, and in `--check` mode detects the started but never
finished signature directly.

## The other option

`xrizer` (at `/opt/xrizer`) reimplements OpenVR on OpenXR, so OpenVR games run
through WiVRn with no SteamVR at all. FBT support landed in v0.4. The LVRA wiki
currently marks SteamVR as "not recommended" for trackers on Linux. Given the
above, that guidance may be worth revisiting, since the fix is a single settings
key.

## Provenance

Diagnosed and written by AI (Claude) :3 working from live logs on the machine
described above, then verified end to end on that hardware by its owner. The log
excerpts are real output with serials redacted, not illustrative examples.
