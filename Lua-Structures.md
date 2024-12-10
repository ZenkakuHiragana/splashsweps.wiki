
Some structural tables used in SplashSWEPs,
which are too big and I need this document for myself.

## Projectile

Structure to define projectiles fired from weapons and sprinklers.
Projectiles may also spawn projectiles as its splashes (typical case is ones from Shooters).

The structure is constructed and initialized by default values in `SplashSWEPs.MakeProjectileStructure()`.

### Behavior

Projectiles fly along the following steps:

1. Spawns at $t = 0$ with initial velocity $\vec{v_0}$.
    - Now let $\vec{v_x}$ be horizontal component of $\vec{v_0}$, and $\vec{v_z}$ be vertical one.
1. Flies straight, without being affected by gravity while $t \le T$, where $T$ is `StraightFrame`.
1. After $t = T$, $\vec{v_x}$ is multiplied by $\alpha = $`AirResist`$(0 < \alpha \le 1)$ per frame.
    - Gravity is also applied.

We get the following equations with these behavior:

$$
\vec{v_x} (t) =
\begin{cases}
\vec{v_0}                & (t \le T) \\
\vec{v_0} \alpha^{t - T} & (t  >  T)
\end{cases}, \quad
\vec{v_z} (t) =
\begin{cases}
\vec{v_z}                   & (t \le T) \\
\vec{v_z} + \vec{g} (t - T) & (t  >  T)
\end{cases},
$$

where $\vec{g}$ is `Gravity`.  
We can also get horizontal position $\vec{x}(t)$ by integrating $\vec{v_x}$ with respect to $t$:

$$
\begin{align}
\vec{x}(t) &= \vec{x_0} + \vec{v_0} T + \int_0^{t - T} \vec{v_0} \alpha^u du \\
           &= \vec{v_0} T + \vec{v_0} \frac{\alpha^{t - T} - 1}{\ln \alpha},
\end{align}
$$

where $\vec{x_0}$ is `InitPos`.  

As an aside, a theoretical weapon range is obtained from $\vec{x}(t)$:

$$
\begin{align}
\vec{x_\infty}
&= \lim_{t \rightarrow \infty} \vec{x}(t) - \vec{x_0} \\
&= \vec{v_0}T + \vec{v_0} \frac{-1}{\ln \alpha} \\
&= \vec{v_0} \left( T - \frac{1}{\ln \alpha} \right),
\end{align}
$$

and we can estimate the air resistance $\alpha$ by measuring weapon range
(as it's not parameterized for Shooters for example):

$$
\begin{align}
\ln \alpha &= \frac{\|\vec{v_0}\|}{\|\vec{v_0}\| T - \|\vec{x_\infty}\|} \\
    \alpha &= \exp{\left( \frac{\|\vec{v_0}\|}{\|\vec{v_0}\| T - \|\vec{x_\infty}\|} \right)}
\end{align}
$$

### Structure Members

All the units should be already converted into Source Engine style.

| Type | Name | Description |
| ---  | ---  | ---         |
| **float**  | `AirResist`              | Air resistance that the projectile will receive after it flies longer than `StraightFrame` seconds.             |
| **int**    | `InkColor`               | Index of projectile's color. Passing this to `SplashSWEPs.GetColor()` to get actual [Color][color] structure. |
| **float**  | `ColRadiusEntity`        | Collision size against entities. This is not radius but half of hull size for util.TraceHull.                   |
| **float**  | `ColRadiusWorld`         | Collision size against the world. |
| **bool**   | `DoDamage`               | Indicated whether this projectile deals damage to entity or not. |
| **int**    | `DamageMax`              | Maximum damage by this projectile.                               |
| **float**  | `DamageMaxDistance`      | Damage starts decaying after travelling this distance.<br>Some projectiles calculates their damage using horizontal distance instead of three-dimensional distance. |
| **int**    | `DamageMin`              | Minimum damage by this projectile.                    |
| **float**  | `DamageMinDistance`      | Damage ends decaying after traveilling this distance. |
| **float**  | `Gravity`                | Amount of gravity acceleration in Hammer Units<sup>2</sup> per second. |
| **float**  | `ID`                     | Identifier of this projectile by time to avoid multiple hits. |
| **Vector** | `InitDir`                | Initial direction, i.e. $\displaystyle \frac{\vec{v_0}}{\|\vec{v_0}\|}$. |
| **Vector** | `InitPos`                | Initial position.                                                        |
| **float**  | `InitSpeed`              | Initial speed, i.e. $\|\vec{v_0}\|$.                                     |
| **Vector** | `InitVel`                | Initial velocity, i.e. $\vec{v_0}$.                                      |
| **bool**   | `IsCritical`             | For Chargers except Bamboozler, Blasters, and Sloshing Machine: indicates whether this projectile emits critical hit effect. |
| **float**  | `PaintFarDistance`       | Paint size is also affected by travel distance.<br>This is the end value of the interpolation. |
| **float**  | `PaintFarRadius`         | Indicates farthest paint size.                                                                 |
| **float**  | `PaintFarRatio`          | Indicates farthest paint aspect ratio.                                                         |
| **float**  | `PaintNearDistance`      | The start value of the paint size interpolation.                                               |
| **float**  | `PaintNearRadius`        | Indicates nearest paint size.                                                                  |
| **float**  | `PaintNearRatio`         | Indicates nearest paint aspect ratio.                                                          |
| **float**  | `PaintRatioFarDistance`  | The end value of the paint aspect ratio interpolation.                                         |
| **float**  | `PaintRatioNearDistance` | The start value of the paint aspect ratio interpolation.                                       |
| **float**  | `Range`                  | For Chargers: ink travel distance limit. |
| **float**  | `SplashColRadius`        | Collision size against entities and the world for spawned drops from this projectile. |
| **int**    | `SplashCount`            | _This is a variable_ indicating current number of already spawned drops.              |
| **float**  | `SplashInitRate`         | Indicates the first drop's spawn point as multiplier of `SplashLength`.               |
| **float**  | `SplashLength`           | Length between two drops created by this projectile.                                  |
| **int**    | `SplashNum`              | Total number of drops this projectile will spawn.                                     |
| **float**  | `SplashPaintRadius`      | Size of the paint that each drop will draw on the world.                              |
| **float**  | `SplashRatio`            | Aspect ratio of the paint that each drop will draw on the world.                      |
| **int**    | `Type`                   | Indicates the shape of paintings. |
| **float**  | `WallPaintFirstLength`   | For Chargers: |
| **float**  | `WallPaintLength`        | For Chargers: Length between two vertical wall paints.                                                            |
| **int**    | `WallPaintMaxNum`        | For Chargers: Total number of vertical wall paints.                                                               |
| **float**  | `WallPaintRadius`        | For Chargers: Paint size of vertical wall paints.                                                                 |
| **bool**   | `WallPaintUseSplashNum`  | For Chargers: True to use the rest of `SplashCount` (= `SplashNum` - `SplashCount`) instead of `WallPaintMaxNum`. |
| **Entity** | `Weapon`                 | The weapon entity which created this projectile.              |
| **float**  | `Yaw`                    | The angle of the paint this projectile will draw, in degrees. |

[color]: https://wiki.facepunch.com/gmod/Color

## InkQueue

_(Name should be changed as it's not a queue)_  
Holds ink projectiles and some additional data to be processed in a coroutine.

Constructed in `SplashSWEPs.MakeInkQueueStructure()`.

| Type | Name | Description |
| ---  | ---  | ---         |
| **Projectile**    | `Data`                   | The projectile info.                                    |
| **float**         | `InitTime`               | The time this projectile was created.                   |
| **bool**          | `IsCarriedByLocalPlayer` | Self-explanatory.                                       |
| **table**         | `Parameters`             | Various parameters the weapon has for later reference.  |
| **InkQueueTrace** | `Trace`                  | The Trace structure to be passed to `util.TraceHull()`. |

## InkQueueTrace

_(Name should be changed as it's not part of a queue)_  
Holds Trace structure to be passed to `util.TraceHull()` and some additional info.

Constructed in `SplashSWEPs.MakeInkQueueTraceStructure()`.

| Type | Name | Description |
| ---  | ---  | ---         |
| **float** | `LengthSum` | Total length travelled.                                         |
| **float** | `LifeTime`  | How long this projectile exists, i.e. `CurTime()` - `InitTime`. |

## Explosion

Represents various explosion such as Burst Bomb, Splat Bomb, death explosion, and Blaster's explosion.

Constructed in `SplashSWEPs.MakeExplosionStructure()`.

| Type | Name | Description |
| ---  | ---  | ---         |
| **Entity** | `BombEntity`    | Self-explanatory. |
| **string** | `ClassName`     | Probably identical to `BombEntity:GetClass()`. |
| **float**  | `DamageRadius`  | Entities within this range will take damage.   |
| **bool**   | `DoDamage`      | Indicates whether this explosion deals damage or not. |
| **bool**   | `DoGroundPaint` | Indicates whether this explosion paints the ground or not. |
| **int**    | `EffectFlags`   |  |
| ...        | ...             | (to be added) |
