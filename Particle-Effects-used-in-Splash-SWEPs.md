This is a list of particle effects I made for Splash SWEPs.  

Usage of control points (CPs) is as follows:

- #0 ... Origin
- #1 ... Color tint
- #2 ... Size multiplier (Z-component, some of them don't use this)

| Name | Description |
| --- | --- |
| `splashsweps_blaster_trail`         | Ring effect emit from a Blaster shot. |
| `splashsweps_bomb_explosion`        | Explosion effect for bombs such as Splat bomb and death explosion. |
| `splashsweps_charger_flash`         | Flash at the muzzle when a Charger fully charges ink. CP2 is unused. |
| `splashsweps_echolocator`           | Activating effect of the Echolocator. CP2 is unused. |
| `splashsweps_echolocator_squid`     | Black squid flying toward an enemy when activating the Echolocator.  CP3 is used for target position. |
| `splashsweps_explosion`             | Blaster explosion. |
| `splashsweps_explosion_impact`      | A part of `splashsweps_explosion`, but also used as muzzle flash of a Charger when it fires ink. |
| `splashsweps_disruptor`             | Disruptor's explosion. CP2 is unused. |
| `splashsweps_disruptor_marker`      | The effect around players getting disrupted. CP2 is unused. |
| <code>splashsweps_marker_off[_big&#124;_half]_1</code> | Black squid going away from an enemy.<br>- CP2 is scaling vector (scalable along x, y, z individually) instead of using only Z component.<br>- CP3 must be set to Vector(0, 0, 0).<br>- Orientation of the effect can be specified by setting angles of both CP0 and CP3.<br>- Due to constant texture size, there are two more variant of this effect depending on desired scale.<br>  - `splashsweps_marker_off_1` is for 1x scale.<br>- `splashsweps_marker_off_big_1` is for 1.5x scale.<br>- `splashsweps_marker_off_small_1` is for 0.5x scale. |
| <code>splashsweps_marker_off[_big&#124;_half]_2</code> | Same as <code>splashsweps_marker_off[_big&#124;_half]_1</code> but the squid goes differently. |
| `splashsweps_muzzlemist`            | Mist at the muzzle for firing some Shooters like N-ZAP '85, Splash-o-matic, etc. CP3 for blowing direction. |
| `splashsweps_pointsensor`           | Point Sensor explosion. |
| `splashsweps_roller_rolling`        | Splashes at the sides of a Roller when it's pushed along the ground. CP2 ranges from 0 to 1. |
| `splashsweps_roller_rolling_brush`  | Same as `splashsweps_roller_rolling`, but for Brushes. CP2 is unused. |
| `splashsweps_roller_splash`         | Splashes of a Roller and a Slosher when it flings ink. CP2 is unused. |
| `splashsweps_roller_splash_brush`   | Same as `splashsweps_roller_splash`, but for Brushes. CP2 is unused. |
| `splashsweps_special_ready`         | The flash on the head when the special just gets ready. CP2 is unused. |
| `splashsweps_splatling_muzzleflash` | Muzzle flash for a Splatling. |
| `splashsweps_splash_wall`           | Splashes from Splash Wall. |
