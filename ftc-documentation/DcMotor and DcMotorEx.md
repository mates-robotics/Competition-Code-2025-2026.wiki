<h3>Table of Contents</h3>

- [Implementation](#implementation)
- [Information](#information)
- [Nested Classes / Enums](#nested-classes--enums)
- [Methods](#methods)

## Implementation
```java
public interface DcMotor
extends DcMotorSimple
```
```java
public interface DcMotorEx
extends DcMotor
```

## Information
The `DcMotor` interface provides access to full-featured motor functionality, such as setting and getting the power and direction of the motor. 

The `DcMotorEx` interface contains everything in DCMotor, with enhanced motor functionality such as setting and getting the velocity of the motor.

By estimation, **40-50%** of all TeleOp and Auto programs configures motors. That includes the wheels and appendages like arms and lifts.

> [!IMPORTANT]
> All motors used in the First Tech Challenge support the `DcMotorEx` interface. `DcMotor` objects can be *cast*, or turned into, a `DcMotorEx` object.

## Nested Classes / Enums

> [!NOTE]
> Because `DcMotorEx` is a subinterface (or inherits all methods and classes) from `DcMotor`, all methods listed below as `DcMotor` can be used interchangeably with `DcMotorEx`; for instance, `DcMotor.RunMode` and `DcMotorEx.RunMode` **are fundamentally the same**.

> [!WARNING]
> However, methods listed below with `DcMotorEx`, such as `DcMotorEx.setVelocity()`, **CANNOT** be referenced by `DcMotor`. `DcMotor.setVelocity()` does **NOT** exist.

> [!NOTE]
> If you had a sharp eye, you may ask, "If `DcMotorEx` contains all methods and enums from `DcMotor` (plus more) and all FTC motors are `DcMotorEx`, could I just use `DcMotorEx`?" **Yes, absolutely**. However, the majority of example code and documentation use `DcMotor`, so it is here for reference.

### `RunMode`
<details>
<summary>More information</summary>

#### Implementation:
```java
public static enum DcMotor.RunMode
```

#### Description:
The values in this enum represent the different run modes of the motor, which affects how the motor interprets its parameter settings passed through power- and encoder-related methods.

#### Values:
`RUN_WITHOUT_ENCODER`

This disables the encoder. What that means is that the motor will be controlled by the provided power. **This is an unpredictable mode, as the power methods do not account for battery power and friction, making the actual distance traveled vary EVERY RUN.**

`RUN_USING_ENCODER`

The motor will move at the provided velocity in *ticks per second*, or TPS. **The motor will account for friction, battery voltage, and other factors, allowing for accurate movement. This should always be used in autonomous programs.** For more information on encoders and ticks, visit [here]().
> [!WARNING]
> `RUN_USING_ENCODER` will only work if the motor is implemented as `DcMotorEx`. Otherwise, the velocity methods do not exist.

`STOP_AND_RESET_ENCODER`

Resets the encoder position back to 0. **99% of the time, this mode is used at the beginning or the end of the program and used in conjunction with** `RUN_TO_POSITION`. This is useful for motors attached to lifts or arms, to set a zero position that can be referenced to turn the motors to the accurate location.

`RUN_TO_POSITION`

The motor will move to the target location provided, in ticks. Useful for motors in lifts or arms, which have specific heights and angles it needs to move to. The target locations usually require some trial and error to perfect.
</details>

### `ZeroPowerBehavior`
<details>
<summary>More information</summary>

#### Implementation:
```java
public static enum DcMotor.ZeroPowerBehavior
```

#### Description:
This controls the behavior when you set the motor to a power/velocity of 0. Note that this **does not disable** the motor.

#### Values:
`BRAKE`

The motor stops and then brakes, and it **actively resists any external force** that tries to turn the motor: it's locked in place.
> [!NOTE]
> What really happens is that the inside the motor actively shorts (or connects electrically) the motor's terminals together. When it tries to spin, the motor generates back electromagnetic force, creating torque.

`FLOAT`

The motor stops and then floats: external forces that attempts to turn the motor is **met with no resistance**, like it is floating.

`UNKNOWN`

Basically saying that I do not know what the motor will do when it stops.
</details>

### `Direction`
<details>
<summary>More information</summary>

#### Implementation:
```java
public static enum DcMotorSimple.Direction
```

> [!NOTE]
> Because `DcMotor` inherits everything from `DcMotorSimple`, `DcMotor.Direction` is a valid statement, and so is `DcMotorEx.Direction` because `Direction` was implemented in `DcMotorSimple`.
> 
> However, never in a million years would you ever need to use `DcMotorSimple` in your programs because there are no consequences to using `DcMotor` and `DcMotorEx`, and both contain more functionality than `DcMotorSimple`.

#### Description:
Should be self-explanatory. These values set the direction the motors move.

#### Values:
`FORWARD`, `REVERSE`
</details>

## Methods
> [!NOTE]
> Depreciated (or unsupported) methods and methods that are almost never used are not included.

### `setMode(mode)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setMode(DcMotor.RunMode mode)
```

#### Description
Sets the run mode of the motor. See [`RunMode`](#runmode) for more information.

#### Parameters
`DcMotor.RunMode mode`

The run mode to set.

</details>


### `getMode()`
<details>
<summary>More information</summary>

#### Implementation
```java
DcMotor.RunMode getMode()
```

#### Description
Gets the current run mode. See [`RunMode`](#runmode) for more information.

#### Returns
The current run mode.

</details>

### `setZeroPowerBehavior(zeroPowerBehavior)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setZeroPowerBehavior(DcMotor.ZeroPowerBehavior zeroPowerBehavior)
```

#### Description
Sets the behavior of the motor when a power level of zero is applied.

#### Parameters
`DcMotor.ZeroPowerBehavior zeroPowerBehavior`

The zero-power behavior to be set.

</details>

### `getZeroPowerBehavior()`
<details>
<summary>More information</summary>

#### Implementation
```java
DcMotor.ZeroPowerBehavior getZeroPowerBehavior()
```

#### Description
Gets the current behavior when a power level of zero is applied.

#### Returns
The current zero-power behavior.

</details>

### Used with `RUN_WITHOUT_ENCODER` Run Mode

### `setPower(power)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setPower(double power)
```

#### Description
Sets the power level of the motor relative to the maximum possible power the motor can provide.
> [!NOTE]
> The maximum possible power the motor can provide depends on a few factors, including the type of motor, the battery voltage, and the friction. Due to this, it is **NOT** an accurate way to move a certain distance on the field.

#### Parameters
`double power`

The power as a fraction of the maximum power or speed the motor can provide. Accepts a value between `-1.0` and `1.0`.

</details>

### `getPower()`
<details>
<summary>More information</summary>

#### Implementation
```java
double getPower()
```

#### Description
Gets the power level of the motor.

#### Returns
The power level of the motor, as a fraction of the maximum power or speed the motor can provide. This value is between `0.0` and `1.0`.

> [!NOTE]
> If you set a negative value for `setPower()`, such as `setPower(-0.5)`, `getPower()` returns its absolute value, `0.5`. Negative power is essentially turning the motor in the opposite direction and essentially does not affect the power.

</details>

### `setDirection(direction)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setDirection(DcMotorSimple.Direction direction)
```

#### Description
Sets the direction of the motor. 

#### Parameters
`DcMotorSimple.Direction direction`

The direction you want the motor to go. See above for possible values.

</details>

### `getDirection()`
<details>
<summary>More information</summary>

#### Implementation
```java
DcMotorSimple.Direction getDirection()
```

#### Description
Gets the direction of the motor.

#### Returns
The direction that the motor is currently facing.

</details>


### Used with `RUN_TO_POSITION` Run Mode

### `setTargetPosition(position)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setTargetPosition(int position)
```

#### Description
Sets the target position for the motor to advance / retreat, then actively hold.

#### Parameters
`int position`

The target encoder position that the motor should go to, in ticks. This may take trial and error to get correct. This value can be negative, which would move the motor in the reverse direction.

</details>

### `getTargetPosition()`
<details>
<summary>More information</summary>

#### Implementation
```java
int getTargetPosition()
```

#### Description
Gets the target position that the motor is moving to.

#### Returns
The target encoder position of the motor, in ticks.

</details>

### `getCurrentPosition()`

<details>
<summary>More information</summary>

#### Implementation
```java
int getCurrentPosition()
```

#### Description
As the name implies, gets the current position of the motor when the method is called.

#### Returns
The current encoder position of the motor, in ticks.

</details>

### `isBusy()`
<details>
<summary>More information</summary>

#### Implementation
```java
boolean isBusy()
```

#### Description
Checks if the motor is currently advancing or retreating to a target position. 

#### Returns
True if the motor is currently turning to a target position, false if it is not moving and idle.

</details>

### Used with `RUN_WITH_ENCODER` Run Mode
> [!WARNING]
> All methods in this section are **only** part of the `DcMotorEx` class.

### `setVelocity(angularRate)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setVelocity(double angularRate)
```

#### Description
Sets the velocity of the motor.

#### Parameters
`double angularRate`

The desired velocity, in ticks per second (TPS).

</details>

### `setVelocity(angularRate, unit)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setVelocity(double angularRate, AngleUnit unit)
```

#### Description
Sets the velocity of the motor. In addition, you can specify the unit that the provided value is expressed.

#### Parameters
`double angularRate`

The desired velocity, in the specific units per second.

`AngleUnit unit`

The desired angle unit. This can be two values: `AngleUnit.DEGREES` and `AngleUnit.RADIANS`.

</details>

### `getVelocity()`
<details>
<summary>More information</summary>

#### Implementation
```java
double getVelocity()
```

#### Description
Gets the current velocity of the motor in ticks per second.

#### Returns
The current velocity of the motor, in ticks per second (TPS).

</details>

### `getVelocity(unit)`
<details>
<summary>More information</summary>

#### Implementation
```java
double getVelocity(AngleUnit unit)
```

#### Description
Gets the current velocity of the motor in the specified angular unit per second.

#### Parameters
`AngleUnit unit`

The desired angle unit that the velocity should be expressed in. This can be two values: `AngleUnit.DEGREES` and `AngleUnit.RADIANS`.

#### Returns
The current velocity of the motor, in the specified angular unit per second (degrees or radians).

</details>