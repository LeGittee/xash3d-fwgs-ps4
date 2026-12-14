# PS2-style gameplay and PS4 fixes

This fork of [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs) carries a few changes made while
playing Half-Life and its mods on a jailbroken PS4. Everything else builds and behaves as upstream,
see [ps4.md](ps4.md) for the port itself.

## Crouch-jump when the jump button is held

Gearbox's crouch-jump (the one used by the PS2 version and by `sv_cjump_style` in some mods) is
reproduced on the client side, so it works with any mod and any game library:

* pressing jump while on ground only jumps, nothing else happens;
* if the button is still held after 0.20 s, `+duck` is injected while it stays held, which gives the
  long, low jump;
* releasing the button stops crouching immediately, a short tap never crouches.

`cl_auto_duckjump 1` (archived, enabled by default) controls it, the checkbox is in
**Configuration → Gamepad → Auto duck-jump**.

## PS2 stick response curves

`joy_ps2_curves 1` (archived, enabled by default) applies the Gearbox PS2 response curves to the
sticks: cubic on the look axes (yaw/pitch) and a signed quadratic on the movement axes
(forward/side). The curve is applied after the deadzone and before the sensitivity, and a value of
`0` restores the linear response. The checkbox is **Configuration → Gamepad → PS2 stick curves**.

## PS2 double-tap Long Jump

The crouch-jump above is client-side, but the Long Jump requires the game library: only
`CBasePlayer::Jump()` knows whether the player picked up the Long Jump module. The `hlsdk-portable`
sources in this workspace implement the PS2 behaviour there:

* the first jump from the ground records the time;
* a second press of jump while in mid-air, between 0.05 s and 0.50 s after the first one, launches the
  player along the view direction with the original Long Jump velocity (560 u/s along the view
  direction, 299 u/s vertical, as in the Gearbox code) and plays the long-jump sound;
* only one double-tap is allowed per jump, and the attempt is reset on the next ground jump.

`sv_ps2_doublejump 1` (archived) controls it; the checkbox is
**Configuration → Gamepad → PS2 double-tap Long Jump**. The engine keeps an archived copy of that
cvar so the menu shows and saves it before a map is loaded, but it does not inject any buttons: the
game library checks `m_fLongJump` itself, so mods without the module are unaffected. This needs the
rebuilt `valve/dlls/hl_ps4_amd64.prx` (and its `.sym`) in `/data/xash`; game libraries are not part
of the package.

## Gamepad deadzones

**Configuration → Gamepad** has *Left stick deadzone* and *Right stick deadzone* sliders. They write
`joy_side_deadzone`/`joy_forward_deadzone` and `joy_pitch_deadzone`/`joy_yaw_deadzone` (0 to 16000,
step 500), which is useful for worn sticks that drift while idle.

## Video options

* *Enable HD models* checkbox bound to `fs_mount_hd`, next to the other video options.
* The checkbox column is laid out to fit the 768 px tall virtual UI, so the last entry is not hidden
  behind the bottom of the screen.

## Mods

* Choosing a mod in **Custom game** writes it to `/data/xash/xash3d.cmdline` and restarts through the
  launcher, so the selection survives a reboot instead of being lost when `Sys_NewInstance()` is not
  available.
* Game libraries are loaded from the mod directory (`<mod>/cl_dlls`, `<mod>/dlls`) even when the mod
  lives outside `/app0`; the packaged copy is used as a fallback.
* The engine also accepts the legacy `xash3d_cmdline` file name next to `xash3d.cmdline`.

## Controls

The default `playstation` preset binds R3 to `impulse 100` (flashlight) instead of `+duck`; crouch stays
on L1. This only affects newly created configs, existing `config.cfg` files keep their bindings.

## Installing

Release packages are built from this fork and install over the existing Xash3D FWGS PS4 package
(same content ID, so the console replaces the previous installation and `/data/xash` is kept).
Game data and game libraries are *not* part of the package: `valve/` and the `cl_dlls`/`dlls`
libraries must already be in `/data/xash`, see [ps4.md](ps4.md).
