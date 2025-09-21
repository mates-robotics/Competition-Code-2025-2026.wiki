<h3>Table of Contents</h3>

- [Implementation](#implementation)
- [Information](#information)
- [Nested Classes / Enums](#nested-classes--enums)
- [Shared Methods](#shared-methods)
- [`Servo`-Exclusive Methods](#servo-exclusive-methods)
- [`CRServo`-Exclusive Methods](#crservo-exclusive-methods)

## Implementation
```java
public interface Servo
extends HardwareDevice
```
```java
public interface CRServo
extends DcMotorSimple
```

## Information
'Servo' is the term for a small DC motor attached to servo gears, which make them very finely controllable. This means that servos are very good in applications where precision is needed and the task is not too intensive: think claws, grabbers, and arms. They also are limited in its range of motion, with the majority of servos only being able to travel 180°.

'CRServo' stands for 'continuous rotation servos,' which are basically small, weaker motors in a servo form. They have unlimited range of motion and can travel past the 180° limit.

> [!WARNING]
> This documentation puts both `Servo` and `CRServo` in the same document because many servos on the market are considered **Dual Mode**, which means they can switch between both. However, if you notice from the [Implementation](#implementation), you notice that `CRServo` actually inherits, or uses, the methods and enums from `DcMotorSimple` while `Servo` is a *completely* different interface with different methods. Make sure you know the difference.

## Nested Classes / Enums

> [!NOTE]
> This enum exists in both interfaces, although the location where both interfaces get this method are different.

### `Direction`
<details>
<summary>More information</summary>

#### Implementation:
```java
// CRServo implementation
public static enum DcMotorSimple.Direction
```
```java
// Servo implementation
public static enum Servo.Direction
```

#### Description:
Should be self-explanatory. These values set the direction the servos move.

#### Values:
`FORWARD`, `REVERSE`

</details>

## Shared Methods

### `setDirection(direction)`
<details>
<summary>More information</summary>

#### Implementation:
```java
// CRServo implementation
void setDirection(DcMotorSimple.Direction direction)
```
```java
// Servo implementation
void setDirection(Servo.Direction direction)
```

#### Description
Sets the direction of the servo. 

#### Parameters
`DcMotorSimple.Direction direction`  
`Servo.Direction direction`

The direction you want the servo to go (either `FORWARD` or `REVERSE`).

</details>

### `getDirection()`
<details>
<summary>More information</summary>

#### Implementation:
```java
// CRServo implementation
DcMotorSimple.Direction getDirection()
```
```java
// Servo implementation
Servo.Direction getDirection()
```

#### Description
Gets the current direction of the servo. 

#### Returns
The direction that the servo is set to go (either `FORWARD` or `REVERSE`).

</details>

## `Servo`-Exclusive Methods

### `setPosition(position)`
<details>
<summary>More information</summary>

#### Implementation:
```java
void setPosition(double position)
```

#### Description
Instructs the servo to move to the specified position, expressed as a fraction of its available range.

#### Parameters
`double position`

The position to where the servo should move, which is expressed as a fraction of its available range. This value should between the range `[0.0, 1.0]`.

</details>

### `getPosition()`
<details>
<summary>More information</summary>

#### Implementation:
```java
double getPosition()
```

#### Description
Returns the position where the servo was last instructed to move. This does **NOT** get the current servo position.
> [!NOTE]
> This is due to the majority of servos not supporting a mechanism that can do this. This should not be a problem for servos because it has a limited range and travels to its destination fairly quickly.

#### Returns
This returns the last position the servo was commanded to move. If this does not exist yet (like, for instance, just after instantiating the `Servo` object), this method returns `Double.NaN` (not a number).

</details>

## `CRServo`-Exclusive Methods

### `setPower(power)`
<details>
<summary>More information</summary>

#### Implementation
```java
void setPower(double power)
```

#### Description
Sets the power level of the servo relative to the maximum possible power the servo can provide.

#### Parameters
`double power`

The power as a fraction of the maximum power or speed the `CRServo` can provide. Accepts a value between `-1.0` and `1.0`.

</details>

### `getPower()`
<details>
<summary>More information</summary>

#### Implementation
```java
double getPower()
```

#### Description
Gets the power level of the servo.

#### Returns
The power level of the `CRServo`, as a fraction of the maximum power or speed the `CRServo` can provide. This value is between `0.0` and `1.0`.

> [!NOTE]
> If you set a negative value for `setPower()`, such as `setPower(-0.5)`, `getPower()` returns its absolute value, `0.5`. Negative power is essentially turning the `CRServo` in the opposite direction and essentially does not affect the power.

</details>