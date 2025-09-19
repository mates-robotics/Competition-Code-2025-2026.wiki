<h3>Table of Contents</h3>

## Implementation
```java
public interface DcMotor
extends DcMotorSimple

public interface DcMotorEx
extends DcMotor
```

##  Information
The `DcMotor` interface provides access to full-featured motor functionality. 

The `DcMotorEx` interface contains everything in DCMotor, with enhanced motor functionality.

> [!IMPORTANT]
> All motors used in the First Tech Challenge support the `DcMotorEx` interface. `DcMotor` objects can be *cast*, or turned into, a `DcMotorEx` object.

## Classes and Methods

> [!NOTE]
> Because `DcMotorEx` is a subinterface (or inherits all methods and classes) from `DcMotor`, all methods listed below as `DcMotor` can be used interchangeably with `DcMotorEx`; for instance, `DcMotor.RunMode` and `DcMotorEx.RunMode` **are fundamentally the same**.

> [!NOTE]
> If you had a sharp eye, you may ask, "If `DcMotorEx` contains all methods and enums from `DcMotor` and all FTC motors are `DcMotorEx`, could I just use `DcMotorEx`?" **Yes, absolutely**. However, the majority of example code and documentation use `DcMotor`, so it is here for reference.

> [!WARNING]
> However, methods listed below with `DcMotorEx`, such as `DcMotorEx.setVelocity()`, **CANNOT** be referenced by `DcMotor`. `DcMotor.setVelocity()` does **NOT** exist.

### Nested Enums

### `DcMotor.RunMode`
<details>
<summary>More information</summary>

#### Implementation:
`public static enum DcMotor.RunMode`

#### Description:
The values in this enum represent the different run modes of the motor, which affects how the motor interprets its parameter settings passed through power- and encoder-related methods.

#### Values:
`RUN_WITHOUT_ENCODER` - Do not use the encoder. What that means is that the motor will be controlled by the provided power (a number between -1.0 and 1.0). **This is an unpredictable mode, as the power methods do not account for battery power and friction, making the actual distance traveled vary EVERY RUN.**

`RUN_USING_ENCODER` - The motor will move at the provided velocity in *ticks per second*, or TPS. **The motor will account for friction, battery voltage, and other factors, allowing for accurate movement. This should always be used in autonomous programs.** For more information on encoders, visit [here]().
> [!WARNING]
> `RUN_USING_ENCODER` will only work if the motor is implemented as `DcMotorEx`. Otherwise, the velocity methods do not exist.

`STOP_AND_RESET_ENCODER` - Resets the encoder position back to 0. **99% of the time, this mode is used at the beginning or the end of the program and used in conjunction with `RUN_TO_POSITION`.** This is useful for motors attached to lifts or arms, which has a zero position and allows `RUN_TO_POSITION` to work properly.

`RUN_TO_POSITION` - The motor will move to the target location provided, in ticks. Useful for motors in lifts or arms, which have specific heights and angles it needs to move to. The target locations usually require some trial and error to perfect.
</details>

### `DcMotor.ZeroPowerBehavior`
<details>
<summary>More information</summary>

#### Implementation:
`public static enum DcMotor.ZeroPowerBehavior`

#### Description:
This controls the behavior when you set the motor to a power/velocity of 0. Note that this **does not disable** the motor.

#### Values:
`BRAKE` - The motor stops and then brakes, and it **actively resists any external force** that tries to turn the motor: it's locked in place.
> [!NOTE]
> What really happens at 0 power/velocity is that the inside the motor actively shorts (or connects electrically) the motor's terminals together. When it tries to spin, the motor generates back electromagnetic force, creating torque.

`FLOAT` - The motor stops and then floats: external forces that attempts to turn the motor is **met with no resistance**, like it is floating.

`UNKNOWN` - Basically saying that I do not know what the motor will do when it stops.
</details>

### `DcMotor.Direction`
<details>
<summary>More information</summary>

#### Implementation:
`public static enum DcMotorSimple.Direction`

> [!NOTE]
> Why `DcMotorSimple`? Because `DcMotor` inherits everything from `DcMotorSimple`, `DcMotor.Direction` is a valid statement, and so is `DcMotorEx.Direction`. The enum is just implemented with `DcMotorSimple`. However, never in a million years would you ever need to use `DcMotorSimple` in your programs because there are no consequences to using `DcMotor` and `DcMotorEx` and both contain more functionality than `DcMotorSimple`.

#### Description:
Should be self-explanatory. These values set the direction the motors move.

#### Values:
`FORWARD`, `BACKWARD`
</details>

### Methods
> [!NOTE]
> Depreciated (or unsupported) methods and methods that are almost never used are not included.

WIP