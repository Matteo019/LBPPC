# PlayStation Move from the mouse or the controller's touchpad

`move_from_mouse = on` in `input.ini` gives LBP3 one PlayStation Move (user 1) and a PlayStation Camera,
pointed and twisted with the mouse or the controller's touchpad, so the Move Pack levels can be played
without either device. Code: `src/runtime_extra.c` (camera, Move, Move tracker) and `move_pointer_sample` in
`src/runtime_pad.c` (the pointer). Off by default; with it off nothing changes.

Addresses below are LBP3 US 1.28 (CUSA00473) eboot addresses, image based at 0.

## What the game does

**Opening (0x62860).** For 4 users, `sceMoveOpen(userId, 0, 0)`. `sceMoveGetDeviceInfo` returning 0 marks the
handle connected (1 is "no controller").

**Reading (0x62ae0, every frame).** For each connected handle, `sceMoveReadStateRecent(handle, lastTimestamp,
buf, &count)` into 32 records of 0x40 bytes (`OrbisMoveData` in shadPS4: accel[3], gyro[3], u16 buttons at
+0x18, u16 trigger at +0x1a, extension port data, s64 timestamp at +0x30). The last record is kept. Then
`sceMoveTrackerControllersUpdate` with 4 entries of 0x18 bytes {handle, records, count}.

**Tracker thread (0x624d0).** Waits for `sceCameraIsAttached(0)`, opens and starts the camera, and while
`sceCameraGetFrameData` succeeds calls `sceMoveTrackerCameraUpdate`, then `sceMoveTrackerGetState(handle, -1,
&state)` for each connected Move. Without a camera that gives frames, the tracker is never read.

**Per-controller object (0x1c0 bytes, 4 of them).** The tracker state is copied raw to +0x120, then (0x61550)
memcpy'd to +0x00, so the object's first 0xa0 bytes are `SceMoveTrackerState`. +0x118 is "connected".

## SceMoveTrackerState (0xa0 bytes), as far as LBP3 uses it

| Offset | What | Evidence |
|---|---|---|
| +0x00 | position x, y, z (float, mm by analogy with the PS3's CellGemState) | read by 0x62170, scaled 1/256 |
| +0x24 | orientation quaternion x, y, z, w | read by 0x61520; the pointer and twist come from it |
| +0x60 | a 0x40-byte SceMoveData (buttons at +0x78) | 0x62ec0 maps +0x78 to the game's buttons |
| +0x98 | bit 0 set: the Move is tracked | 0x62fe0; a connected Move with it clear gets the Move icon with a red X (0x530ba0) |

Everything else is left zero. No public description of this struct was found (shadPS4, RPCS3, homebrew SDKs).

Move button bits follow the PS3 layout (RPCS3 `cellGem.h`): Select 0x01, T 0x02, Move 0x04, Start 0x08,
Triangle 0x10, Circle 0x20, Cross 0x40, Square 0x80. LBP3's mapping (0x62ec0) treats bits 0..7 that way.

## Tuning (environment variables)

`BB_MOVE_REACH_X` / `BB_MOVE_REACH_Y` (mm, 400 / 250), `BB_MOVE_DISTANCE` (mm, 1500), `BB_MOVE_TURN` (radians at
the pointer's edge, 0.6), `BB_MOVE_ROLL_AXIS` (0/1/2, default 2) and `BB_MOVE_ROLL_SIGN` (1 or -1) for the
twist, `BB_MOVE_LOG=1` to log what the game is given once a second.

## Tested

Move Pack levels on Windows: the Move icon without the red X, pointing, grabbing with T, twisting objects (two
fingers on a DualSense touchpad, and a laptop touchpad's two-finger scroll). Not tested: a real mouse, Linux,
the European version, two Moves.
