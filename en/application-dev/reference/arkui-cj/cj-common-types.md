# Basic Type Definitions

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

This page documents the public type definitions used by the UI framework.

## Import Module

```cangjie
import kit.ArkUI.*
```

## interface CollectionEx\<T>

```cangjie
public interface CollectionEx<T>
```

**Functionality:** Collection extension interface.

**Extensions:**

- [extend\<T> Array\<T> <: CollectionEx\<T>](#extendt-arrayt--collectionext)
- [extend\<T> ArrayList\<T> <: CollectionEx\<T>](#extendt-arraylistt--collectionext)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop size

```cangjie
prop size: Int64
```

**Functionality:** Collection size.

**Type:** Int64

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## interface Length

```cangjie
public interface Length
```

**Functionality:** Float64, Int64, and AppResource all implement the Length interface type.

**Extensions:**

- [extend Float64 <: LengthProp & Length](#extend-float64--lengthprop--length)
- [extend Int64 <: LengthProp & Length](#extend-int64--lengthprop--length)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop value

```cangjie
prop value: Float64
```

**Functionality:** Value of the length property.

**Type:** Float64

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop unitType

```cangjie
prop unitType: LengthUnit
```

**Functionality:** Unit of the length property.

**Type:** [LengthUnit](#enum-lengthunit)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## interface LengthProp

```cangjie
public interface LengthProp
```

**Functionality:** Standard interface for length properties.

**Extensions:**

- [extend Float64 <: LengthProp & Length](#extend-float64--lengthprop--length)
- [extend Int64 <: LengthProp & Length](#extend-int64--lengthprop--length)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop px

```cangjie
prop px: Length
```

**Functionality:** Length property in px units.

**Type:** [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop vp

```cangjie
prop vp: Length
```

**Functionality:** Length property in vp units.

**Type:** [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop fp

```cangjie
prop fp: Length
```

**Functionality:** Length property in fp units.

**Type:** [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop percent

```cangjie
prop percent: Length
```

**Functionality:** Length property in percentage units.

**Type:** [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop lpx

```cangjie
prop lpx: Length
```

**Functionality:** Length property in lpx units.

**Type:** [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## Float64

**Functionality:** The description of the Float64 type definition.

## Int64

**Functionality:** Description of the Int64 type definition.

## interface ResourceColor

```cangjie
public interface ResourceColor
```

**Functionality:** Color, UInt32, Int64, and AppResource all implement the ResourceColor interface type.

**Extensions:**

- [extend Int64 <: ResourceColor](#extend-int64--resourcecolor)
- [extend UInt32 <: ResourceColor](#extend-uint32--resourcecolor)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### func toUInt32()

```cangjie
func toUInt32(): UInt32
```

**Functionality:** Converts to UInt32 color value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Return Value:**

| Type | Description |
|:-----|:-----------|
| UInt32 | UInt32 value of ResourceColor. |

## interface ResourceStr

```cangjie
public interface ResourceStr
```

**Functionality:** String type, used to describe the types that can be used for string parameters.

**Extensions:**

- [extend String <: ResourceStr](#extend-string--resourcestr)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## interface TextContentControllerBase

```cangjie
public interface TextContentControllerBase
```

**Functionality:** Base interface for text content controllers.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## class Bindable\<T>

```cangjie
public class Bindable<T>
```

**Functionality:** Defines bindable properties.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### init(T, (T) -> Unit)

```cangjie
public init(value: T, onChange: (T) -> Unit)
```

**Functionality:** Bindable constructor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---------|:-----|:--------|:-------------|:------------|
| value | T | Yes | - | Value of the bindable property. |
| onChange | (T) -> Unit | Yes | - | Callback function for the bindable property, which will be called when the property changes. |

### let value

```cangjie
public let value: T
```

**Functionality:** Defines the value of the bindable property.

**Type:** T

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### let onChange

```cangjie
public let onChange: (T) -> Unit
```

**Functionality:** Callback function for the bindable property, which will be called when the property changes.

**Type:** (T) -> Unit

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## class LengthMetrics

```cangjie
public class LengthMetrics <: Length
```

**Description:** Represents length attributes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [Length](#interface-length)

### init(Float64, LengthUnit)

```cangjie
public init(value: Float64, unit!: LengthUnit = LengthUnit.Vp)
```

**Description:** Constructor for length attributes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| value | Float64 | Yes | - | Length value. |
| unit | [LengthUnit](#enum-lengthunit) | No | LengthUnit.Vp | **Named parameter.** Unit of length. |

### prop value

```cangjie
public prop value: Float64
```

**Description:** The value of the length attribute.

**Type:** Float64

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**Description:** The unit of the length attribute.

**Type:** [LengthUnit](#enum-lengthunit)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let AUTO

```cangjie
public static let AUTO: Length
```

**Description:** Adaptive length.

**Type:** [Length](#interface-Length)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.0.0

## class Color

```cangjie
public class Color <: ResourceColor
```

**Description:** Color type.

**Extensions:**

- [extend Color <: FillStyle](cj-canvas-drawing-canvasrenderingcontext2d.md#extend-color--fillstyle)
- [extend Color <: StrokeStyle](cj-canvas-drawing-canvasrenderingcontext2d.md#extend-color--strokestyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [ResourceColor](#interface-resourcecolor)

### static let Black

```cangjie
public static let Black: Color = Color(0xff000000)
```

**Description:** Black color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Blue

```cangjie
public static let Blue: Color = Color(0xff0000ff)
```

**Description:** Blue color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Gray

```cangjie
public static let Gray: Color = Color(0xff808080)
```

**Description:** Gray color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Green

```cangjie
public static let Green: Color = Color(0xff008000)
```

**Description:** Green color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Red

```cangjie
public static let Red: Color = Color(0xffff0000)
```

**Description:** Red color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let White

```cangjie
public static let White: Color = Color(0xffffffff)
```

**Description:** White color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Transparent

```cangjie
public static let Transparent: Color = Color(0, 0, 0, alpha: 0.0)
```

**Description:** Transparent color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### static let Grey

```cangjie
public static let Grey: Color = Color(0xff808080)
```

**Description:** Grey color, equivalent to Gray.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### static let Orange

```cangjie
public static let Orange: Color = Color(0xffffa500)
```

**Description:** Orange color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### static let Yellow

```cangjie
public static let Yellow: Color = Color(0xffffff00)
```

**Description:** Yellow color.

**Type:** [Color](#class-color)

**Read/Write Permission:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### init(UInt8, UInt8, UInt8, ?Float32)

```cangjie
public init(red: UInt8, green: UInt8, blue: UInt8, alpha!: ?Float32 = None)
```

**Description:** Creates a color using red, green, blue, and alpha values.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| red | UInt8 | Yes | - | Red channel value in RGB. |
| green | UInt8 | Yes | - | Green channel value in RGB. |
| blue | UInt8 | Yes | - | Blue channel value in RGB. |
| alpha | ?Float32 | No | None | **Named parameter.** Alpha channel value, range [0.0-1.0]. |

### init(UInt32)

```cangjie
public init(value: UInt32)
```

**Description:** Creates a color using a 32-bit unsigned integer value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| value | UInt32 | Yes | - | Uint32 color value. The alpha, R, G, and B channels each occupy 8 bits of the input in sequence. If only R, G, and B channels are input, the alpha channel defaults to 0xff. |

### func toUInt32()

```cangjie
public func toUInt32(): UInt32
```

**Description:** Converts to a UInt32 color value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Return Value:**

| Type | Description |
|:----|:----|
| UInt32 | UInt32 color value. |

## class ReuseParams

```cangjie
public class ReuseParams
```

**Description:** Parameters for the aboutToReuse lifecycle function, from which developers can obtain the construction parameters of reusable components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(Array\<(String, Any)>)

```cangjie
public init(arr: Array<(String, Any)>)
```

**Description:** Creates a ReuseParams object. Typically, developers will not call this.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| arr | Array\<(String, Any)> | Yes | - | Array containing tuples of component construction parameters. |

### func get\<T>(String)

```cangjie
public func get<T>(key: String): ?T
```

**Description:** Retrieves the corresponding construction parameter by key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| key | String | Yes | - | Name of the construction parameter. |

**Return Value:**

| Type | Description |
|:----|:----|
| ?T | Value of the construction parameter. |

## class KeyEvent

```cangjie
public class KeyEvent
```

**Description:** Key event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var keyText

```cangjie
public var keyText: String
```

**Description:** Key value of the pressed key.

**Type:** String

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var keyType

```cangjie
public var keyType: KeyType
```

**Description:** Type of the pressed key.

**Type:** [KeyType](./cj-common-types.md#enum-keytype)

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var keyCode

```cangjie
public var keyCode: Int32
```

**Description:** Key code of the pressed key.

**Type:** Int32

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var keySource

```cangjie
public var keySource: KeySource
```

**Description:** Type of input device that triggered the current key event.

**Type:** [KeySource](./cj-common-types.md#enum-keysource)

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var metaKey

```cangjie
public var metaKey: Int32
```

**Description:** State of the meta key when the key event occurred. 1 indicates pressed state, 0 indicates unpressed state.

**Type:** Int32

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var deviceId

```cangjie
public var deviceId: Int64
```

**Description:** ID of the input device that triggered the current key event.

**Type:** Int64

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var timestamp

```cangjie
public var timestamp: Int64
```

**Description:** Timestamp when the key event occurred.

**Type:** Int64

**Read/Write Permission:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(String, KeyType, Int32, KeySource, Int32, Int64, Int64)

```cangjie
public init(keyText: String, keyType: KeyType, keyCode: Int32, keySource: KeySource, metaKey: Int32,
        deviceId: Int64, timestamp: Int64)
```

**Description:** Constructs an object of the key event type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| keyText | String | Yes | - | Key value of the pressed key. |
| keyType | [KeyType](./cj-common-types.md#enum-keytype) | Yes | - | Type of the pressed key. |
| keyCode | Int32 | Yes | - | Key code of the pressed key. |
| keySource | [KeySource](./cj-common-types.md#enum-keysource) | Yes | - | Type of input device that triggered the current key event. |
| metaKey | Int32 | Yes | - | State of the meta key when the key event occurred. 1 indicates pressed state, 0 indicates unpressed state. |
| deviceId | Int64 | Yes | - | ID of the input device that triggered the current key event. |
| timestamp | Int64 | Yes | - | Timestamp when the key event occurred. |

## class TouchObject

```cangjie
public class TouchObject
```

**Description:** Represents the type of finger information that has changed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var id

```cangjie
public var id: Int32
```

**Description:** Unique identifier for the finger.

**Type:** Int32

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var screenX

```cangjie
public var screenX: Float64
```

**Description:** X-coordinate of the touch point relative to the left edge of the device screen.

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var screenY

```cangjie
public var screenY: Float64
```

**Description:** Y-coordinate of the touch point relative to the top edge of the device screen.

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var touchType

```cangjie
public var touchType: TouchType
```

**Description:** Type of touch event.

**Type:** [TouchType](cj-common-types.md#enum-touchtype)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var x

```cangjie
public var x: Float64
```

**Description:** X-coordinate of the touch point relative to the left edge of the touched element.

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var y

```cangjie
public var y: Float64
```

**Description:** Y-coordinate of the touch point relative to the top edge of the touched element.

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(TouchType, Int32, Float64, Float64, Float64, Float64)

```cangjie
public init(touchType: TouchType, id: Int32, screenX: Float64, screenY: Float64, x: Float64, y: Float64)
```

**Description:** Constructs a touch event type object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| touchType | [TouchType](cj-common-types.md#enum-touchtype) | Yes | - | Type of touch event. |
| id | Int32 | Yes | - | Unique identifier for the finger. |
| screenX | Float64 | Yes | - | X-coordinate relative to the left edge of the device screen. |
| screenY | Float64 | Yes | - | Y-coordinate relative to the top edge of the device screen. |
| x | Float64 | Yes | - | X-coordinate relative to the left edge of the touched element. |
| y | Float64 | Yes | - | Y-coordinate relative to the top edge of the touched element. |

## class BaseEvent

```cangjie
abstract sealed class BaseEvent
```

**Description:** Base event type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var target

```cangjie
public var target: ?EventTarget
```

**Description:** The element object that triggered the event.

**Type:** ?[EventTarget](#class-eventtarget)

**Access:** Read-write

**Since:** 22

### var timestamp

```cangjie
public var timestamp: Int64
```

**Description:** Event timestamp, representing the time interval since system startup when the event was triggered. Unit: ns.

**Type:** Int64

**Access:** Read-write

**Since:** 22

### var source

```cangjie
public var source: ?SourceType
```

**Description:** Type of input device that generated the event.

**Type:** ?[SourceType](#enum-sourcetype)

**Access:** Read-write

**Since:** 22

### var deviceId

```cangjie
public var deviceId: ?Int64
```

**Description:** ID of the input device that triggered the current event. Initial value: 0, valid range: [0, +∞).

**Type:** ?Int64

**Access:** Read-write

**Since:** 22

## class ClickEvent

```cangjie
public class ClickEvent <: BaseEvent
```

**Description:** Describes the type of click event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [BaseEvent](#class-baseevent)

### var displayX

```cangjie
public var displayX: Float64
```

**Description:** Marks the absolute horizontal coordinate of the click point relative to the top-left corner of the screen.

**Type:** Float64

**Access:** Read-write

**Since:** 22

### var displayY

```cangjie
public var displayY: Float64
```

**Description:** Marks the absolute vertical coordinate of the click point relative to the top-left corner of the screen.

**Type:** Float64

**Access:** Read-write

**Since:** 22

### var windowX

```cangjie
public var windowX: Float64
```

**Description:** Locates the horizontal coordinate of the click point relative to the top-left corner of the application window.

**Type:** Float64

**Access:** Read-write

**Since:** 22

### var windowY

```cangjie
public var windowY: Float64
```

**Description:** Locates the vertical coordinate of the click point relative to the top-left corner of the application window.

**Type:** Float64

**Access:** Read-write

**Since:** 22

### var x

```cangjie
public var x: Float64
```

**Description:** Records the horizontal position coordinate of the click point within the element.

**Type:** Float64

**Access:** Read-write

**Since:** 22

### var y

```cangjie
public var y: Float64
```

**Description:** Records the vertical position coordinate of the click point within the element.

**Type:** Float64

**Access:** Read-write

**Since:** 22

## class MouseEvent

```cangjie
public class MouseEvent <: BaseEvent
```

**Description:** An object used to describe mouse events.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [BaseEvent](#class-baseevent)

### var action

```cangjie
public var action: MouseAction
```

**Description:** The event action.

**Type:** [MouseAction](./cj-common-types.md#enum-mouseaction)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var button

```cangjie
public var button: MouseButton
```

**Description:** The mouse button.

**Type:** [MouseButton](./cj-common-types.md#enum-mousebutton)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var screenX

```cangjie
public var screenX: Float64
```

**Description:** The x-coordinate of the touch point relative to the top-left corner of the screen.

**Type:** Float64

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var screenY

```cangjie
public var screenY: Float64
```

**Description:** The y-coordinate of the touch point relative to the top-left corner of the screen.

**Type:** Float64

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var x

```cangjie
public var x: Float64
```

**Description:** The x-coordinate of the touch point relative to the top-left corner of the current component.

**Type:** Float64

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var y

```cangjie
public var y: Float64
```

**Description:** The y-coordinate of the touch point relative to the top-left corner of the current component.

**Type:** Float64

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var action

```cangjie
public var action: MouseAction
```

**Description:** The event action.

**Type:** [MouseAction](./cj-common-types.md#enum-mouseaction)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(Int64, Float64, Float64, Float64, Float64, MouseButton, MouseAction)

```cangjie
public init(timestamp: Int64, screenX: Float64, screenY: Float64, x: Float64, y: Float64, button: MouseButton,action: MouseAction)
```

**Description:** Constructs an object of the mouse event type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|timestamp|Int64|Yes|-|The timestamp when the event was triggered.|
|screenX|Float64|Yes|-|The x-coordinate of the touch point relative to the top-left corner of the screen.|
|screenY|Float64|Yes|-|The y-coordinate of the touch point relative to the top-left corner of the screen.|
|x|Float64|Yes|-|The x-coordinate of the touch point relative to the top-left corner of the current component.|
|y|Float64|Yes|-|The y-coordinate of the touch point relative to the top-left corner of the current component.|
|button|[MouseButton](./cj-common-types.md#enum-mousebutton)|Yes|-|The mouse button.|
|action|[MouseAction](./cj-common-types.md#enum-mouseaction)|Yes|-|The event action.|

## class TouchEvent

```cangjie
public class TouchEvent <: BaseEvent
```

**Description:** In non-event injection scenarios, `changedTouches` contains points resampled at the screen refresh rate, while `touches` contains points reported at the device refresh rate. The data in `changedTouches` may differ from that in `touches`.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [BaseEvent](#class-baseevent)

### var eventType

```cangjie
public var eventType: TouchType
```

**Description:** The type of the touch event.

**Type:** [TouchType](cj-common-types.md#enum-touchtype)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var touches

```cangjie
public var touches: ArrayList<TouchObject>
```

**Description:** Information about all fingers.

**Type:** ArrayList\<[TouchObject](#class-touchobject)>

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var changedTouches

```cangjie
public var changedTouches: ArrayList<TouchObject>
```

**Description:** Information about the currently changed fingers.

**Type:** ArrayList\<[TouchObject](#class-touchobject)>

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func stopPropagation

```cangjie
public func stopPropagation(): Unit
```

**Description:** Stops event propagation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## class GestureType

```cangjie
sealed abstract class GestureType
```

**Description:** Defines the gesture type. It is the base class of all gesture types, and all concrete gestures inherit from this class. It can be bound to components through [gesture](./cj-universal-attribute-gesture.md) or [parallelGesture](./cj-universal-attribute-gesture.md#func-parallelgesturegesturetype).

> **Note:**
>
> The only concrete gesture type in the current version is [PanGesture](./cj-basic-gestures-pangesture.md).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## class GestureEvent

```cangjie
public class GestureEvent <: BaseEvent
```

**Description:** Defines the gesture event information. Inherits from [BaseEvent](#class-baseevent).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parent Type:**

- [BaseEvent](#class-baseevent)

### var offsetX

```cangjie
public var offsetX: Float64
```

**Description:** X-axis offset of the gesture event relative to the finger press position, in vp. Used in PanGesture scenarios. A positive value means to pan from left to right, and a negative value means the opposite. Value range: (-∞, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var offsetY

```cangjie
public var offsetY: Float64
```

**Description:** Y-axis offset of the gesture event relative to the finger press position, in vp. Used in PanGesture scenarios. A positive value means to pan from top to bottom, and a negative value means the opposite. Value range: (-∞, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var repeat

```cangjie
public var repeat: Bool
```

**Description:** Whether the event is a repeated trigger event, used in LongPressGesture scenarios. The value true means that the event is a repeated trigger event, and false means the opposite.

**Type:** Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var fingerList

```cangjie
public var fingerList: Array<FingerInfo>
```

**Description:** List of touch points of the gesture event. If the event input device is a touchscreen, the list includes all touch points. If the event input device is a mouse or touchpad, the list contains only one touch point.

> **Note:**
> 1. The index of a finger corresponds to its position, that is, the ID of the finger in fingerList[index] is index. If a finger is pressed first and does not participate in triggering the current gesture, its position in fingerList is left empty.
> 2. fingerList is empty when gestures are triggered using a keyboard or game controller and no finger information exists.

**Type:** Array\<[FingerInfo](#class-fingerinfo)>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var fingerInfos

```cangjie
public var fingerInfos: ?Array<FingerInfo>
```

**Description:** Information about touch points of the gesture event. For gesture events initiated by a touchscreen, fingerInfos includes information about all touch points. For gesture events initiated by a mouse or touchpad, fingerInfos contains only one touch point.

> **Note:**
> fingerInfos only records information about effective fingers that participate in the touch. Fingers that are pressed first but do not participate in triggering the current gesture will not be shown in fingerInfos. The default value is an empty array [], and an empty array indicates no effective touch point information.

**Type:** ?Array\<[FingerInfo](#class-fingerinfo)>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var angle

```cangjie
public var angle: Float64
```

**Description:** Rotation angle for the RotationGesture event, in deg. Angle of the swipe gesture for the SwipeGesture event, that is, the angle between the instantaneous direction of finger sliding and the positive horizontal direction, in deg.

> **Note:**
> Rotation gesture angle calculation: When a rotation gesture is detected, the line connecting the two fingers is identified as the starting line. As the fingers slide, the line between them rotates. Based on the coordinates of the end points of the starting line and the current line, the arctangent function is used to calculate the included angles relative to the horizontal direction. The rotation angle is calculated as arctan2(cy2-cy1, cx2-cx1) - arctan2(y2-y1, x2-x1). With the starting line as the reference axis, clockwise rotation ranges from 0 to 180 degrees, and counterclockwise rotation ranges from 0 to –180 degrees. Value range: [-180, 180].

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var speed

```cangjie
public var speed: Float64
```

**Description:** Swipe gesture speed, that is, the average swipe speed of all fingers relative to the original area of the current component, in vp/s. Used for the SwipeGesture event. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var scale

```cangjie
public var scale: Float64
```

**Description:** Scale ratio. This attribute is used for the pinch gesture. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var pinchCenterX

```cangjie
public var pinchCenterX: Float64
```

**Description:** X-coordinate of the center of the pinch gesture, in vp, relative to the original area of the current component. This attribute is used for the PinchGesture event. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var pinchCenterY

```cangjie
public var pinchCenterY: Float64
```

**Description:** Y-coordinate of the center of the pinch gesture, in vp, relative to the original area of the current component. This attribute is used for the PinchGesture event. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var velocityX

```cangjie
public var velocityX: Float64
```

**Description:** Velocity along the x-axis. This parameter is used in PanGesture. The origin of the coordinate axis is the upper left corner of the screen. The velocity is positive if the movement is from left to right, and it is negative if the movement is from right to left. The unit is vp/s. Value range: (-∞, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var velocityY

```cangjie
public var velocityY: Float64
```

**Description:** Velocity along the y-axis. This parameter is used in PanGesture. The origin of the coordinate axis is the upper left corner of the screen. The velocity is positive if the movement is from top to bottom, and it is negative if the movement is from bottom to top. The unit is vp/s. Value range: (-∞, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var velocity

```cangjie
public var velocity: Float64
```

**Description:** Velocity along the main axis. This parameter is used in PanGesture. The value is the arithmetic square root of the sum of squares of the velocity along the x- and y-axes. The unit is vp/s. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var tapLocation

```cangjie
public var tapLocation: ?EventLocationInfo
```

**Description:** Coordinate information of the current tap gesture. For non-tap gestures, the return value of tapLocation is None.

**Type:** ?[EventLocationInfo](#class-eventlocationinfo)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## class FingerInfo

```cangjie
public class FingerInfo
```

**Description:** Defines the finger information type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var id

```cangjie
public var id: Int32
```

**Description:** Index of the finger, determined by the number of fingers pressed. The first pressed finger is assigned 0, with the index incrementing by one for each subsequent finger.

> **Note:**
> Indexes for other input sources (mouse: 1001, mouse wheel: 0, two-finger trackpad slide: 0) are also converted to finger indexes. Value range: [0, 9).

**Type:** Int32

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalDisplayX

```cangjie
public var globalDisplayX: ?Float64
```

**Description:** X-coordinate relative to the upper left corner of the global display, in vp. If not returned (the value is None), no global display X-coordinate information is available. Value range: [0, +∞).

**Type:** ?Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalDisplayY

```cangjie
public var globalDisplayY: ?Float64
```

**Description:** Y-coordinate relative to the upper left corner of the global display, in vp. If not returned (the value is None), no global display Y-coordinate information is available. Value range: [0, +∞).

**Type:** ?Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalX

```cangjie
public var globalX: Float64
```

**Description:** X-coordinate relative to the upper left corner of the application window, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalY

```cangjie
public var globalY: Float64
```

**Description:** Y-coordinate relative to the upper left corner of the application window, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var localX

```cangjie
public var localX: Float64
```

**Description:** X-coordinate relative to the upper left corner of the current component's original area, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var localY

```cangjie
public var localY: Float64
```

**Description:** Y-coordinate relative to the upper left corner of the current component's original area, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var displayX

```cangjie
public var displayX: Float64
```

**Description:** X-coordinate relative to the upper left corner of the screen, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var displayY

```cangjie
public var displayY: Float64
```

**Description:** Y-coordinate relative to the upper left corner of the screen, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var hand

```cangjie
public var hand: ?InteractionHand
```

**Description:** Whether the event is triggered by a left-hand or right-hand tap. If not returned (the value is None), no left-hand or right-hand tap information is available for the current event.

**Type:** ?[InteractionHand](#enum-interactionhand)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## class EventLocationInfo

```cangjie
public class EventLocationInfo
```

**Description:** Provides coordinate information for tap gestures.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var x

```cangjie
public var x: Float64
```

**Description:** X coordinate relative to the upper left corner of the component, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var y

```cangjie
public var y: Float64
```

**Description:** Y coordinate relative to the upper left corner of the component, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var windowX

```cangjie
public var windowX: Float64
```

**Description:** X coordinate relative to the upper left corner of the window, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var windowY

```cangjie
public var windowY: Float64
```

**Description:** Y coordinate relative to the upper left corner of the window, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var displayX

```cangjie
public var displayX: Float64
```

**Description:** X coordinate relative to the upper left corner of the screen, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var displayY

```cangjie
public var displayY: Float64
```

**Description:** Y coordinate relative to the upper left corner of the screen, in vp. Value range: [0, +∞).

**Type:** Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalDisplayX

```cangjie
public var globalDisplayX: ?Float64
```

**Description:** X-coordinate in the coordinate system with the upper left corner of the main screen as the origin, in vp. If not returned (the value is None), no global screen X-coordinate information is available. Value range: [0, +∞).

**Type:** ?Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var globalDisplayY

```cangjie
public var globalDisplayY: ?Float64
```

**Description:** Y-coordinate in the coordinate system with the upper left corner of the main screen as the origin, in vp. If not returned (the value is None), no global screen Y-coordinate information is available. Value range: [0, +∞).

**Type:** ?Float64

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## class EventTarget

```cangjie
public class EventTarget
```

**Description:** The event target object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var area

```cangjie
public var area: Area
```

**Description:** The target area of the event.

**Type:** [Area](#class-area)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(Area)

```cangjie
public init(area: Area)
```

**Description:** Constructs an EventTarget object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|area|[Area](#class-area)|Yes|-|The target area of the event.|

## class Area

```cangjie
public class Area
```

**Description:** The current target area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var width

```cangjie
public var width: Length
```

**Description:** Defines the width of the target element.

**Type:** [Length](./cj-common-types.md#interface-length)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var height

```cangjie
public var height: Length
```

**Description:** Defines the height of the target element.

**Type:** [Length](./cj-common-types.md#interface-length)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var position

```cangjie
public var position: Position
```

**Description:** Defines the relative position of the top-left corner of the target element to the top-left corner of its parent element.

**Type:** [Position](#class-position)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var globalPosition

```cangjie
public var globalPosition: Position
```

**Description:** Defines the position of the top-left corner of the target element relative to the top-left corner of the screen.

**Type:** [Position](#class-position)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(Length, Length, Position, Position)

```cangjie
public init(width: Length, height: Length, position: Position, globalPosition: Position)
```

**Description:** Constructs an object of the Area type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|width|[Length](./cj-common-types.md#interface-length)|Yes|-|The width of the target element, in vp.|
|height|[Length](./cj-common-types.md#interface-length)|Yes|-|The height of the target element, in vp.|
|position|[Position](#class-position)|Yes|-|The position of the top-left corner of the target element relative to the top-left corner of its parent element.|
|globalPosition|[Position](#class-position)|Yes|-|The position of the top-left corner of the target element relative to the top-left corner of the page.|

## class Position

```cangjie
public class Position
```

**Description:** Position information.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var x

```cangjie
public var x: ?Length
```

**Description:** Defines the x-coordinate.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var y

```cangjie
public var y: ?Length
```

**Description:** Defines the y-coordinate.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Readable/Writable:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length)

```cangjie
public init(x!: ?Length = None, y!: ?Length = None)
```

**Description:** Constructs an object of the Position type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|x|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** The x-coordinate, in vp.|
|y|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** The y-coordinate, in vp.|

## class MotionPathOptions

```cangjie
public class MotionPathOptions
```

**Function:** Configures animation path options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var path

```cangjie
public var path: ?String
```

**Function:** Sets the animation path.

**Type:** ?String

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var from

```cangjie
public var from: ?Float64
```

**Function:** Sets the starting position of the animation path.

**Type:** ?Float64

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var to

```cangjie
public var to: ?Float64
```

**Function:** Sets the ending position of the animation path.

**Type:** ?Float64

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var rotatable

```cangjie
public var rotatable: ?Bool
```

**Function:** Sets whether the animation path is rotatable.

**Type:** ?Bool

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?String, ?Float64, ?Float64, ?Bool)

```cangjie
public init(path!: ?String, from!: ?Float64 = None, to!: ?Float64 = None, rotatable!: ?Bool = None)
```

**Function:** Constructs a MotionPathOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| path | ?String | Yes | - | **Named parameter.** Sets the starting position of the animation path. |
| from | ?Float64 | No | None | **Named parameter.** Sets the starting position of the animation path. Initial value is 0.0. |
| to | ?Float64 | No | None | **Named parameter.** Sets the ending position of the animation path. Initial value is 1.0. |
| rotatable | ?Bool | No | None | **Named parameter.** Sets whether the animation path is rotatable. Initial value is false. |

## class SharedTransitionOptions

```cangjie
public class SharedTransitionOptions
```

**Function:** Shared transition options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var duration

```cangjie
public var duration: ?Int32
```

**Function:** Describes the playback duration of the shared element transition animation.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var curve

```cangjie
public var curve: ?Curve
```

**Function:** The animation curve.

**Type:** ?[Curve](#enum-curve)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var delay

```cangjie
public var delay: ?Int32
```

**Function:** Delay before playback.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var motionPath

```cangjie
public var motionPath: ?MotionPathOptions
```

**Function:** Sets the motion path for the shared transition.

**Type:** ?[MotionPathOptions](#class-motionpathoptions)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var zIndex

```cangjie
public var zIndex: ?Int32
```

**Function:** Sets the z-index.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var effectType

```cangjie
public var effectType: ?SharedTransitionEffectType
```

**Function:** The animation effect type.

**Type:** ?[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Int32, ?Curve, ?Int32, ?MotionPathOptions, ?Int32, ?SharedTransitionEffectType)

```cangjie
public init(duration!: ?Int32 = None, curve!: ?Curve = None, delay!: ?Int32 = None, motionPath!: ?MotionPathOptions = None, zIndex!: ?Int32 = None, effectType!: ?SharedTransitionEffectType = None)
```

**Function:** Constructs a SharedTransitionOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| duration | ?Int32 | No | None | **Named parameter.** Describes the playback duration of the shared element transition animation.<br>Initial value: 1000.<br>Unit: milliseconds.<br>Value range: [0, +∞). |
| curve | ?[Curve](./cj-common-types.md#enum-curve) | No | None | **Named parameter.** The animation curve.<br>Initial value: Curve.Linear. |
| delay | ?Int32 | No | None | **Named parameter.** Delay before playback.<br>Initial value: 0.<br>Unit: milliseconds. |
| motionPath | ?[MotionPathOptions](#class-motionpathoptions) | No | None | **Named parameter.** Sets the motion path for the shared transition.<br>Initial value: MotionPathOptions(path: ""). |
| zIndex | ?Int32 | No | None | **Named parameter.** Sets the z-index.<br>Value range: (−∞, +∞).<br>Initial value: 0. |
| effectType | ?[SharedTransitionEffectType](./cj-common-types.md#enum-sharedtransitioneffecttype) | No | None | **Named parameter.** The animation effect type.<br>Initial value: SharedTransitionEffectType.Exchange. |

## class AnimateParam

```cangjie
public class AnimateParam
```

**Function:** Configures animation effect parameters.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var duration

```cangjie
public var duration: ?Int32
```

**Function:** Animation duration in milliseconds. Values less than 0 are treated as 0.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var tempo

```cangjie
public var tempo: ?Float32
```

**Function:** Animation playback speed. Higher values play faster, lower values play slower. A value of 0 disables animation.

**Type:** ?Float32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var curve

```cangjie
public var curve: ?Curve
```

**Function:** Animation curve.

**Type:** ?[Curve](#enum-curve)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var delay

```cangjie
public var delay: ?Int32
```

**Function:** Animation delay time in milliseconds. Default is no delay.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var iterations

```cangjie
public var iterations: ?Int32
```

**Function:** Number of animation iterations. Default is 1. -1 means infinite iterations. 0 disables animation.

**Type:** ?Int32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var playMode

```cangjie
public var playMode: ?PlayMode
```

**Function:** Animation play mode. Default is restart from beginning after completion.

**Type:** ?[PlayMode](#enum-playmode)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onFinish

```cangjie
public var onFinish: Option<() -> Unit>
```

**Function:** Callback when animation completes.

**Type:** Option\<() -> Unit>

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var finishCallbackType

```cangjie
public var finishCallbackType: ?FinishCallbackType
```

**Function:** Defines the type of onFinish callback in animations.

**Type:** ?[FinishCallbackType](#enum-finishcallbacktype)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var expectedFrameRateRange

```cangjie
public var expectedFrameRateRange: Option<ExpectedFrameRateRange>
```

**Function:** Sets the expected frame rate for animations.

**Type:** Option<[ExpectedFrameRateRange](#class-expectedframeraterange)>

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Int32, ?Float32, ?Curve, ?Int32, ?Int32, ?PlayMode, Option\<() -> Unit>, ?FinishCallbackType, Option\<ExpectedFrameRateRange>)

```cangjie
public init(duration!: ?Int32 = None, tempo!: ?Float32 = None, curve!: ?Curve = None, delay!: ?Int32 = None, iterations!: ?Int32 = None, playMode!: ?PlayMode = None, onFinish!: Option<() -> Unit> = Option.None, finishCallbackType!: ?FinishCallbackType = None, expectedFrameRateRange!: Option<ExpectedFrameRateRange> = Option.None)
```

**Function:** Constructs an AnimateParam object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| duration | ?Int32 | No | None | **Named parameter.** Animation duration in milliseconds. Values less than 0 are treated as 0.<br>Initial value: 1000.<br>**Note:**<br>1. You can change a property inside an animation closure with duration 0 to achieve the effect of stopping that property's animation.<br>2. Values less than 0 are treated as 0. |
| tempo | ?Float32 | No | None | **Named parameter.** Animation playback speed. Higher values play faster, lower values play slower. A value of 0 disables animation.<br>Initial value: 1.0.<br>Value range: [0, +∞). |
| curve | ?[Curve](./cj-common-types.md#enum-curve) | No | None | **Named parameter.** Animation curve. Initial value: Curve.EaseInOut. |
| delay | ?Int32 | No | None | **Named parameter.** Animation delay time in ms (milliseconds).<br>Initial value: 0.<br>Value range: (−∞, +∞).<br>**Note:**<br>delay≥0 means delayed playback; delay<0 means advanced playback. For delay<0: when the absolute value of delay is less than the actual animation duration, the animation will jump to the state at the time of the absolute value of delay in the first frame after start; when the absolute value of delay is greater than or equal to the actual animation duration, the animation will jump to the end state in the first frame after start. The actual animation duration equals the single animation duration multiplied by the number of iterations. |
| iterations | ?Int32 | No | None | **Named parameter.** Number of animation iterations. -1 means infinite playback. 0 disables animation.<br>Initial value: 1.<br>Value range: [-1, +∞). |
| playMode | ?[PlayMode](./cj-common-types.md#enum-playmode) | No | None | **Named parameter.** Animation play mode. By default, playback restarts from the beginning after completion.<br>Initial value: PlayMode.Normal. |
| onFinish | Option\<() -> Unit> | No | Option.None | **Named parameter.** Callback when animation completes. |
| finishCallbackType | ?[FinishCallbackType](./cj-common-types.md#enum-finishcallbacktype) | No | None | **Named parameter.** Defines the type of onFinish callback in animations.<br>Initial value: FinishCallbackType.Removed. |
| expectedFrameRateRange | Option<[ExpectedFrameRateRange](./cj-animation-animation.md#class-expectedframeraterange)> | No | Option.None | **Named parameter.** Sets the expected frame rate for animations. |

## class HorizontalAlignParam

```cangjie
public class HorizontalAlignParam
```

**Function:** Horizontal alignment configuration.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var anchor

```cangjie
public var anchor: ?String
```

**Function:** Sets the anchor point for horizontal alignment of components.

**Type:** ?String

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var align

```cangjie
public var align: ?HorizontalAlign
```

**Function:** Sets the horizontal alignment mode for components.

**Type:** ?[HorizontalAlign](#enum-horizontalalign)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?String, ?HorizontalAlign)

```cangjie
public init(anchor: ?String, align: ?HorizontalAlign)
```

**Function:** Constructs a HorizontalAlignment object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| anchor | ?String | Yes | - | Sets the anchor point for horizontal alignment of components. |
| align | ?[HorizontalAlign](#enum-horizontalalign) | Yes | - | Sets the horizontal alignment mode for components. |

## class VerticalAlignParam

```cangjie
public class VerticalAlignParam
```

**Function:** Vertical alignment configuration.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var anchor

```cangjie
public var anchor: ?String
```

**Function:** Sets the anchor point for vertical alignment of components.

**Type:** ?String

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var align

```cangjie
public var align: ?VerticalAlign
```

**Function:** Sets the vertical alignment mode for components.

**Type:** ?[VerticalAlign](#enum-verticalalign)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?String, ?VerticalAlign)

```cangjie
public init(anchor: ?String, align: ?VerticalAlign)
```

**Function:** Constructs a VerticalAlignment object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| anchor | ?String | Yes | - | Sets the anchor point for vertical alignment of components. |
| align | ?[VerticalAlign](#enum-verticalalign) | Yes | - | Sets the vertical alignment mode for components. |

## class Bias

```cangjie
public class Bias
```

**Function:** Sets the offset for component alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var horizontal

```cangjie
public var horizontal: ?Float32
```

**Function:** Sets the horizontal offset for components.

**Type:** ?Float32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var vertical

```cangjie
public var vertical: ?Float32
```

**Function:** Sets the vertical offset for components.

**Type:** ?Float32

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Float32, ?Float32)

```cangjie
public init(horizontal!: ?Float32 = None, vertical!: ?Float32 = None)
```

**Function:** Constructs a Bias object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| horizontal | ?Float32 | No | None | **Named parameter.** Sets the horizontal offset for components. Initial value is 0.5. |
| vertical | ?Float32 | No | None | **Named parameter.** Sets the vertical offset for components. Initial value is 0.5. |

## class Fonts

```cangjie
public class Fonts
```

**Function:** Text style configuration.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var size

```cangjie
public var size: ?Length
```

**Function:** Sets the text size in fp units.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var weight

```cangjie
public var weight: ?FontWeight
```

**Function:** Sets the font weight of the text.

**Type:** ?[FontWeight](#enum-fontweight)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var family

```cangjie
public var family: ?String
```

**Function:** Sets the font family list for the text.

**Type:** ?String

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var style

```cangjie
public var style: ?FontStyle
```

**Function:** Sets the font style of the text.

**Type:** ?[FontStyle](#enum-fontstyle)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?FontWeight, ?ResourceStr, ?FontStyle)

```cangjie
public init(size!: ?Length = None, weight!: ?FontWeight = None, family!: ?ResourceStr = None, style!: ?FontStyle = None)
```

**Function:** Constructs a Fonts object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| size | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Sets the text size in fp units when Length is Int64 or Float64. Percentage values are not supported. Initial value is 16.fp. |
| weight | ?[FontWeight](./cj-common-types.md#enum-fontweight) | No | None | **Named parameter.** Sets the font weight of the text. Initial value is FontWeight.Normal. |
| family | ?[ResourceStr](./cj-common-types.md#interface-resourcestr) | No | None | **Named parameter.** Sets the font family list for the text. Multiple fonts can be specified, separated by commas, with priority given in order. Example: 'Arial, HarmonyOS Sans'. Currently supports 'HarmonyOS Sans' font. Initial value is "HarmonyOS Sans". |
| style | ?[FontStyle](./cj-common-types.md#enum-fontstyle) | No | None | **Named parameter.** Sets the font style of the text. Initial value is FontStyle.Normal. |

## class BorderRadiuses

```cangjie
public class BorderRadiuses
```

**Function:** Border radius type, used to describe the corner radius of component borders.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var topLeft

```cangjie
public var topLeft: ?Length
```

**Function:** Top-left corner radius of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var topRight

```cangjie
public var topRight: ?Length
```

**Function:** Top-right corner radius of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bottomLeft

```cangjie
public var bottomLeft: ?Length
```

**Function:** Bottom-left corner radius of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bottomRight

```cangjie
public var bottomRight: ?Length
```

**Function:** Bottom-right corner radius of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-Write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(topLeft!: ?Length = None, topRight!: ?Length = None, bottomLeft!: ?Length = None, bottomRight!: ?Length = None)
```

**Function:** Initializes a BorderRadiuses object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| topLeft | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Top-left corner radius of the component. Initial value is 0.vp. |
| topRight | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Top-right corner radius of the component. Initial value is 0.vp. |
| bottomLeft | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Bottom-left corner radius of the component. Initial value is 0.v2. |
| bottomRight | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Bottom-right corner radius of the component. Initial value is 0.vp. |

## class Margin

```cangjie
public class Margin
```

**Function:** Margin type, used to describe the margins of a component in different directions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(top!: ?Length = None, right!: ?Length = None, bottom!: ?Length = None, left!: ?Length = None)
```

**Function:** Initializes a Margin object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| top | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Top margin, the distance from the component's top to external elements. Initial value is 0.vp. |
| right | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Right margin, the distance from the component's right boundary to external elements. Initial value is 0.vp. |
| bottom | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Bottom margin, the distance from the component's bottom to external elements. Initial value is 0.vp. |
| left | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Left margin, the distance from the component's left boundary to external elements. Initial value is 0.vp. |

## class ShadowOptions

```cangjie
public class ShadowOptions
```

**Function:** Shadow options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var radius

```cangjie
public var radius: ?Float64
```

**Function:** Sets the blur radius of the shadow.

**Type:** ?Float64

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var shadowType

```cangjie
public var shadowType: ?ShadowType
```

**Function:** Sets the shadow type.

**Type:** ?[ShadowType](#enum-shadowtype)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var color

```cangjie
public var color: ?ResourceColor
```

**Function:** Sets the shadow color.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offsetX

```cangjie
public var offsetX: ?Float64
```

**Function:** Sets the horizontal offset of the shadow.

**Type:** ?Float64

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offsetY

```cangjie
public var offsetY: ?Float64
```

**Function:** Sets the vertical offset of the shadow.

**Type:** ?Float64

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var fill

```cangjie
public var fill: ?Bool
```

**Function:** Whether to fill.

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Float64, ?ShadowType, ?ResourceColor, ?Float64, ?Float64, ?Bool)

```cangjie
public init(radius!: ?Float64, shadowType!: ?ShadowType = None, color!: ?ResourceColor = None, offsetX!: ?Float64 = None, offsetY!: ?Float64 = None, fill!: ?Bool = None)
```

**Function:** Constructs a ShadowOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| radius | ?Float64 | Yes | - | **Named parameter.** Sets the blur radius of the shadow.<br>Initial value:<br>Before API version 26, the initial value is 0.0; the shadow takes effect when the value is greater than 0.0.<br>From API version 26 onward, the initial value is -1.0; the shadow takes effect when the value is greater than or equal to 0.0. |
| shadowType | ?[ShadowType](./cj-common-types.md#enum-shadowtype) | No | None | **Named parameter.** Sets the shadow type. Initial value is ShadowType.Color. |
| color | ?[ResourceColor](./cj-common-types.md#interface-resourcecolor) | No | None | **Named parameter.** Sets the shadow color. Initial value is Color.Black. |
| offsetX | ?Float64 | No | None | **Named parameter.** Sets the horizontal offset of the shadow. Initial value is 0.0. |
| offsetY | ?Float64 | No | None | **Named parameter.** Sets the vertical offset of the shadow. Initial value is 0.0. |
| fill | ?Bool | No | None | **Named parameter.** Sets whether to fill the shadow. Initial value is false. |

## class Offset

```cangjie
public class Offset
```

**Function:** Coordinate offset for relative layout completion.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var dx

```cangjie
public var dx: ?Length
```

**Function:** Horizontal offset.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var dy

```cangjie
public var dy: ?Length
```

**Function:** Vertical offset.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length)

```cangjie
public init(dx: ?Length, dy: ?Length)
```

**Function:** Constructs an Offset object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| dx | ?[Length](./cj-common-types.md#interface-length) | Yes | - | X-coordinate. |
| dy | ?[Length](./cj-common-types.md#interface-length) | Yes | - | Y-coordinate. |

## class ExpectedFrameRateRange

```cangjie
public class ExpectedFrameRateRange
```

**Function:** Sets the expected frame rate range for animations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var min

```cangjie
public var min: ?Int32
```

**Function:** Minimum frame rate value.

**Type:** ?Int32

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var max

```cangjie
public var max: ?Int32
```

**Function:** Maximum frame rate value.

**Type:** ?Int32

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var expected

```cangjie
public var expected: ?Int32
```

**Function:** Expected frame rate value.

**Type:** ?Int32

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Int32, ?Int32, ?Int32)

```cangjie
public init(min!: ?Int32, max!: ?Int32, expected!: ?Int32)
```

**Function:** Constructs an ExpectedFrameRateRange object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| min | ?Int32 | Yes | - | **Named parameter.** Minimum frame rate value. |
| max | ?Int32 | Yes | - | **Named parameter.** Maximum frame rate value. |
| expected | ?Int32 | Yes | - | **Named parameter.** Expected frame rate value. |

## class AlignRuleOption

```cangjie
public class AlignRuleOption
```

**Function:** Sets component alignment rule options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var left

```cangjie
public var left: ?HorizontalAlignParam
```

**Function:** Sets the left alignment of the component.

**Type:** ?[HorizontalAlignParam](#class-horizontalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var right

```cangjie
public var right: ?HorizontalAlignParam
```

**Function:** Sets the right alignment of the component.

**Type:** ?[HorizontalAlignParam](#class-horizontalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var middle

```cangjie
public var middle: ?HorizontalAlignParam
```

**Function:** Sets the horizontal center alignment of the component.

**Type:** ?[HorizontalAlignParam](#class-horizontalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var top

```cangjie
public var top: ?VerticalAlignParam
```

**Function:** Sets the top alignment of the component.

**Type:** ?[VerticalAlignParam](#class-verticalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bottom

```cangjie
public var bottom: ?VerticalAlignParam
```

**Function:** Sets the bottom alignment of the component.

**Type:** ?[VerticalAlignParam](#class-verticalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var center

```cangjie
public var center: ?VerticalAlignParam
```

**Function:** Sets the vertical center alignment of the component.

**Type:** ?[VerticalAlignParam](#class-verticalalignparam)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bias

```cangjie
public var bias: ?Bias
```

**Function:** Sets the alignment offset of the component.

**Type:** ?[Bias](#class-bias)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?HorizontalAlignParam, ?HorizontalAlignParam, ?HorizontalAlignParam, ?VerticalAlignParam, ?VerticalAlignParam, ?VerticalAlignParam, ?Bias)

```cangjie
public init(left!: ?HorizontalAlignParam = None, right!: ?HorizontalAlignParam = None, middle!: ?HorizontalAlignParam = None, top!: ?VerticalAlignParam = None, bottom!: ?VerticalAlignParam = None, center!: ?VerticalAlignParam = None, bias!: ?Bias = None)
```

**Function:** Constructs an AlignRuleOption object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| left | ?[HorizontalAlignParam](#class-horizontalalignparam) | No | None | **Named parameter.** Sets the left alignment of the component. |
| right | ?[HorizontalAlignParam](#class-horizontalalignparam) | No | None | **Named parameter.** Sets the right alignment of the component. |
| middle | ?[HorizontalAlignParam](#class-horizontalalignparam) | No | None | **Named parameter.** Sets the horizontal center alignment of the component. |
| top | ?[VerticalAlignParam](#class-verticalalignparam) | No | None | **Named parameter.** Sets the top alignment of the component. |
| bottom | ?[VerticalAlignParam](#class-verticalalignparam) | No | None | **Named parameter.** Sets the bottom alignment of the component. |
| center | ?[VerticalAlignParam](#class-verticalalignparam) | No | None | **Named parameter.** Sets the vertical center alignment of the component. |
| bias | ?[Bias](#class-bias) | No | None | **Named parameter.** Sets the alignment offset of the component. Initial value is Bias(). |

## class EdgeEffectOptions

```cangjie
public class EdgeEffectOptions
```

**Function:** Implements an object used to configure the [edgeEffect](./cj-scroll-swipe-list.md#func-edgeeffectedgeeffect-edgeeffectoptions) attribute.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var alwaysEnabled

```cangjie
public var alwaysEnabled: Bool
```

**Function:** Whether to enable the sliding effect when the component content is smaller than the component itself. true: enable; false: disable.

**Type:** Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var effectEdge

```cangjie
public var effectEdge: ?Int32
```

**Function:** Sets the edges where the edge effect takes effect. A value of **1** means the effect takes effect only on the start edge, and a value of **2** means the effect takes effect only on the end edge. Default value: **None**, which means the effect takes effect on both the start and end edges. If an invalid value is set, the effect takes effect on both edges by default. If you want the effect to take effect on neither edge, set **edgeEffect** to **EdgeEffect.None**.

**Type:** ?Int32

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### init(Bool, ?Int32)

```cangjie
public init(
    alwaysEnabled: Bool,
    effectEdge!: ?Int32 = None
)
```

**Function:** Constructor used to create an EdgeEffectOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| alwaysEnabled | Bool | Yes | - | Whether to enable the sliding effect when the component content is smaller than the component itself. |
| effectEdge | ?Int32 | No | None | Sets the edges where the edge effect takes effect. A value of **1** means the effect takes effect only on the start edge, and a value of **2** means the effect takes effect only on the end edge. Default value: **None**, which means the effect takes effect on both the start and end edges. If an invalid value is set, the effect takes effect on both edges by default. If you want the effect to take effect on neither edge, set **edgeEffect** to **EdgeEffect.None**. |

## class EdgeStyles

```cangjie
public class EdgeStyles
```

**Function:** Border styles used to describe the styling of a component's four edges.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var top

```cangjie
public var top: ?BorderStyle
```

**Function:** Sets the top border style of a component.

**Type:** ?[BorderStyle](#enum-borderstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var right

```cangjie
public var right: ?BorderStyle
```

**Function:** Sets the right border style of a component.

**Type:** ?[BorderStyle](#enum-borderstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bottom

```cangjie
public var bottom: ?BorderStyle
```

**Function:** Sets the bottom border style of a component.

**Type:** ?[BorderStyle](#enum-borderstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var left

```cangjie
public var left: ?BorderStyle
```

**Function:** Sets the left border style of a component.

**Type:** ?[BorderStyle](#enum-borderstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?BorderStyle, ?BorderStyle, ?BorderStyle, ?BorderStyle)

```cangjie
public init(top!: ?BorderStyle = None, right!: ?BorderStyle = None, bottom!: ?BorderStyle = None, left!: ?BorderStyle = None)
```

**Function:** Constructs an EdgeStyles object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| top | ?[BorderStyle](./cj-common-types.md#enum-borderstyle) | No | None | **Named parameter.** Top border style of the component. Initial value is BorderStyle.Solid. |
| right | ?[BorderStyle](./cj-common-types.md#enum-borderstyle) | No | None | **Named parameter.** Right border style of the component. Initial value is BorderStyle.Solid. |
| bottom | ?[BorderStyle](./cj-common-types.md#enum-borderstyle) | No | None | **Named parameter.** Bottom border style of the component. Initial value is BorderStyle.Solid. |
| left | ?[BorderStyle](./cj-common-types.md#enum-borderstyle) | No | None | **Named parameter.** Left border style of the component. Initial value is BorderStyle.Solid. |

## class MultiShadowOptions

```cangjie
public open class MultiShadowOptions
```

**Function:** Multiple shadow options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var radius

```cangjie
public var radius: ?Length
```

**Function:** Shadow blur radius.
Unit: vp.

> **NOTE:**
>
> Values less than or equal to 0 will be treated as default values.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offsetX

```cangjie
public var offsetX: ?Length
```

**Function:** Sets the horizontal offset of the shadow.
Unit: vp.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offsetY

```cangjie
public var offsetY: ?Length
```

**Function:** Sets the vertical offset of the shadow.
Unit: vp.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## class PickerTextStyle

```cangjie
public class PickerTextStyle
```

**Function:** Picker text style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var color

```cangjie
public var color: ?ResourceColor
```

**Function:** Sets the text color of the picker.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var font

```cangjie
public var font: ?Font
```

**Function:** Sets the text font of the picker.

**Type:** ?[Font](#class-font)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?ResourceColor, ?Font)

```cangjie
public init(color!: ?ResourceColor = None, font!: ?Font = None)
```

**Function:** Constructs a PickerTextStyle object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| color | ?[ResourceColor](./cj-common-types.md#interface-resourcecolor) | No | None | **Named parameter.** Sets the text color of the picker. |
| font | ?[Font](#class-font) | No | None | **Named parameter.** Sets the text font of the picker. |

## class Font

```cangjie
public class Font
```

**Function:** Font style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var size

```cangjie
public var size: ?Length
```

**Function:** Sets the text size using fp units.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var weight

```cangjie
public var weight: ?FontWeight
```

**Function:** Sets the font weight of the text.

**Type:** ?[FontWeight](#enum-fontweight)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var family

```cangjie
public var family: ?ResourceStr
```

**Function:** Sets the font family list of the text.

**Type:** ?[ResourceStr](#interface-resourcestr)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var style

```cangjie
public var style: ?FontStyle
```

**Function:** Sets the font style of the text.

**Type:** ?[FontStyle](#enum-fontstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?FontWeight, ?ResourceStr, ?FontStyle)

```cangjie
public init(size!: ?Length = None, weight!: ?FontWeight = None, family!: ?ResourceStr = None, style!: ?FontStyle = None)
```

**Function:** Constructs a Font object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| size | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Sets the text size. When Length is Int64 or Float64, fp units are used. Percentage settings are not supported. Initial value is 16.fp. |
| weight | ?[FontWeight](./cj-common-types.md#enum-fontweight) | No | None | **Named parameter.** Sets the font weight of the text. Initial value is FontWeight.Normal. |
| family | ?[ResourceStr](./cj-common-types.md#interface-resourcestr) | No | None | **Named parameter.** Sets the font family list of the text. Multiple fonts can be specified, separated by commas, with priority given in order. Example: 'Arial, HarmonyOS Sans'. Initial value is "HarmonyOS Sans". |
| style | ?[FontStyle](./cj-common-types.md#enum-fontstyle) | No | None | **Named parameter.** Sets the font style of the text. Initial value is FontStyle.Normal. |

## class BlurOptions

```cangjie
public class BlurOptions
```

**Function:** Grayscale blur parameters.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var grayscale

```cangjie
public var grayscale: ?VArray<Float32, $2>
```

**Function:** Grayscale blur parameters, with value range [0, 127].

**Type:** ?VArray<Float32, $2>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(VArray\<Float32, $2>)

```cangjie
public init(grayscale: ?VArray<Float32, $2>)
```

**Function:** Constructs a BlurOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| grayscale | ?VArray<Float32, $2> | Yes | - | Grayscale blur parameters, with value range [0, 127]. |

## class ForegroundBlurStyleOptions

```cangjie
public class ForegroundBlurStyleOptions
```

**Function:** Content blur options.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var colorMode

```cangjie
public var colorMode: ?ThemeColorMode
```

**Function:** The dark/light color mode used for content blur effect.

**Type:** ?[ThemeColorMode](#enum-themecolormode)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var adaptiveColor

```cangjie
public var adaptiveColor: ?AdaptiveColor
```

**Function:** The color sampling mode used for content blur effect.

**Type:** ?[AdaptiveColor](#enum-adaptivecolor)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var blurOptions

```cangjie
public var blurOptions: ?BlurOptions
```

**Function:** Grayscale blur parameters.

**Type:** ?[BlurOptions](#class-bluroptions)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var scale

```cangjie
public var scale: ?Float32
```

**Function:** The intensity of content blur effect. Value range: [0.0, 1.0].

**Type:** ?Float32

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?ThemeColorMode, ?AdaptiveColor, ?BlurOptions, ?Float32)

```cangjie
public init(colorMode!: ?ThemeColorMode = None, adaptiveColor!: ?AdaptiveColor = None, blurOptions!: ?BlurOptions = None, scale!: ?Float32 = None)
```

**Function:** Constructs a ForegroundBlurStyleOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|colorMode|?[ThemeColorMode](./cj-common-types.md#enum-themecolormode)|No|None|**Named parameter.** The dark/light color mode used for content blur effect. Initial value: ThemeColorMode.System.|
|adaptiveColor|?[AdaptiveColor](./cj-common-types.md#enum-adaptivecolor)|No|None|**Named parameter.** The color sampling mode used for content blur effect. Initial value: AdaptiveColor.Default.|
|blurOptions|?[BlurOptions](#class-bluroptions)|No|None|**Named parameter.** Grayscale blur parameters. Initial value: BlurOptions([0.0, 0.0]).|
|scale|?Float32|No|None|**Named parameter.** The intensity of content blur effect.<br>Value range: [0.0, 1.0]. Initial value: 1.0.|

## class PopupButton

```cangjie
public class PopupButton
```

**Function:** Constructs a popup button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?String, () -> Unit)

```cangjie
public init(value!: ?String, action!: () -> Unit)
```

**Function:** Constructs a popup button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|value|?String|Yes|-|**Named parameter.** The text content of the button.|
|action|() -> Unit|Yes|-|**Named parameter.** The click event handler of the button.|

## class PopupStateChangeParam

```cangjie
public class PopupStateChangeParam
```

**Function:** The click event of the button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var isVisible

```cangjie
public var isVisible: Bool
```

**Function:** Whether the popup is visible.

**Type:** Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(Bool)

```cangjie
public init(value: Bool)
```

**Function:** Sets the popup state parameter.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|value|Bool|Yes|-|Whether the popup is visible.|

## class PopupOptions

```cangjie
public class PopupOptions
```

**Function:** Parameters for the popup.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var message

```cangjie
public var message: ?String
```

**Function:** Sets the content of the popup message.

**Type:** ?String

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var placement

```cangjie
public var placement: ?Placement
```

**Function:** Sets the display position of the popup component relative to the target. Default value: Placement.Bottom. If both placementOnTop and placement are set, the placement setting takes effect.

**Type:** ?[Placement](#enum-placement)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var primaryButton

```cangjie
public var primaryButton: ?PopupButton
```

**Function:** Sets the first button. value: The text of the primary button in the popup. action: The callback function when the primary button is clicked.

**Type:** ?[PopupButton](#class-popupbutton)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var secondaryButton

```cangjie
public var secondaryButton: ?PopupButton
```

**Function:** Sets the second button. value: The text of the secondary button in the popup. action: The callback function when the secondary button is clicked.

**Type:** ?[PopupButton](#class-popupbutton)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onStateChange

```cangjie
public var onStateChange: ?(PopupStateChangeParam) -> Unit
```

**Function:** Sets the callback for popup state changes, with the parameter being the current display state of the popup.

**Type:** ?([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**Function:** Sets the offset of the popup arrow at the popup position. When the arrow is above or below the bubble, a value of 0 means the arrow is at the far left, and the offset is the distance from the arrow to the far left, defaulting to center. When the arrow is to the left or right of the bubble, the offset is the distance from the arrow to the top, defaulting to center. If displayed at the screen edge, the bubble will automatically shift left or right, with the arrow always pointing to the bound component when the value is 0.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var showInSubWindow

```cangjie
public var showInSubWindow: ?Bool
```

**Function:** Sets whether to display the bubble in a sub-window. Default value: false (not displayed).

**Type:** ?Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var mask

```cangjie
public var mask: ?ResourceColor
```

**Function:** Sets the color of the mask layer.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var messageOptions

```cangjie
public var messageOptions: ?PopupMessageOptions
```

**Function:** Sets the text parameters for the popup message.

**Type:** ?[PopupMessageOptions](#class-popupmessageoptions)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var targetSpace

```cangjie
public var targetSpace: ?Length
```

**Function:** Sets the gap between the popup and the target.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**Function:** Sets whether to display the arrow. Default value: true. When there is insufficient space on the page to fully avoid the bubble, the bubble will cover the component and the arrow will not be displayed.

**Type:** ?Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offset

```cangjie
public var offset: ?Position
```

**Function:** Sets the offset of the popup component relative to the display position set by placement. Percentage values are not supported.

**Type:** ?[Position](#class-position)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var popupColor

```cangjie
public var popupColor: ?ResourceColor
```

**Function:** Sets the color of the tooltip bubble. To remove the blur background fill effect, set backgroundBlurStyle to BlurStyle.NONE.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var autoCancel

```cangjie
public var autoCancel: ?Bool
```

**Function:** Whether to automatically close the bubble when there is an operation on the page. Default value: true.

**Type:** ?Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var width

```cangjie
public var width: ?Length
```

**Function:** Sets the width of the popup window.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowPointPosition

```cangjie
public var arrowPointPosition: Option<ArrowPointPosition>
```

**Function:** Sets the display position of the bubble arrow relative to the parent component. The arrow can be positioned at "Start", "Center", or "End" in both vertical and horizontal directions. All these positions are within the bounds of the parent component area and will not exceed the parent component's boundaries.

**Type:** Option<[ArrowPointPosition](#enum-arrowpointposition)>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowWidth

```cangjie
public var arrowWidth: ?Length
```

**Function:** The width of the arrow.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowHeight

```cangjie
public var arrowHeight: ?Length
```

**Function:** The height of the arrow.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var radius

```cangjie
public var radius: ?Length
```

**Function:** The corner radius of the popup window.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var shadow

```cangjie
public var shadow: ?ShadowStyle
```

**Function:** Sets the shadow of the bubble.

**Type:** ?[ShadowStyle](#enum-shadowstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**Function:** Sets the blur background parameters for the bubble.

**Type:** ?[BlurStyle](#enum-blurstyle)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**Function:** Customizes the animation effects for popup display and exit.

> **Note:**
>
> - If not set, the default display/exit animations will be used.
> - Pressing the back key during the display animation will interrupt the display animation and execute the exit animation, with the effect being a combination of both animation curves.
> - Pressing the back key during the exit animation will not interrupt the exit animation, and the back key will not be responded to.

**Type:** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onWillDismiss

```cangjie
public var onWillDismiss: ?(DismissPopupAction) -> Unit
```

**Function:** Sets the callback function to intercept the exit event.

> **Note:**
>
> The onWillDismiss callback cannot perform another onWillDismiss interception.

**Type:** ?([DismissPopupAction](#class-dismisspopupaction)) -> Unit

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var followTransformOfTarget

```cangjie
public var followTransformOfTarget: ?Bool
```

**Function:** When the host component bound to the bubble or its parent container has transformations like rotation or scaling, sets whether the bubble can be displayed at the corresponding transformed position. Default value: false.

**Type:** ?Bool

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?String, ?Placement, ?PopupButton, ?PopupButton, Option\<(PopupStateChangeParam) -> Unit>, ?Length, ?Bool, ?Color, ?PopupMessageOptions, ?Length, ?Bool, ?Position, ?Color, ?Bool, ?Length, ?ArrowPointPosition, ?Length, ?Length, ?Length, ?ShadowStyle, ?BlurStyle, ?TransitionEffect, Option\<(DismissPopupAction) -> Unit>, ?Bool)

```cangjie
public init(
    message!: ?String,
    placement!: ?Placement = Option.None,
    primaryButton!: ?PopupButton = None,
    secondaryButton!: ?PopupButton = None,
    onStateChange!: Option<(PopupStateChangeParam) -> Unit> = Option.None,
    arrowOffset!: ?Length = None,
    showInSubWindow!: ?Bool = None,
    mask!: ?Color = None,
    messageOptions!: ?PopupMessageOptions = None,
    targetSpace!: ?Length = None,
    enableArrow!: ?Bool = None,
    offset!: ?Position = None,
    popupColor!: ?Color = None,
    autoCancel!: ?Bool = None,
    width!: ?Length = None,
    arrowPointPosition!: ?ArrowPointPosition = None,
    arrowWidth!: ?Length = None,
    arrowHeight!: ?Length = None,
    radius!: ?Length = None,
    shadow!: ?ShadowStyle = None,
    backgroundBlurStyle!: ?BlurStyle = Option.None,
    transition!: ?TransitionEffect = Option.None,
    onWillDismiss!: Option<(DismissPopupAction) -> Unit> = None,
    followTransformOfTarget!: ?Bool = None
)
```

**Function:** Creates a PopupOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
|message|?String|Yes|-|**Named parameter.** Sets the content of the popup message.|
|placement|?[Placement](#enum-placement)|No|Option.None|**Named parameter.** Sets the display position of the popup component relative to the target.|
|primaryButton|?[PopupButton](#class-popupbutton)|No|None|**Named parameter.** Sets the first button. Initial value is PopupButton(value: "", action: {=>}).|
|secondaryButton|?[PopupButton](#class-popupbutton)|No|None|**Named parameter.** Sets the second button. Initial value is PopupButton(value: "", action: {=>}).|
|onStateChange|Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit>|No|Option.None|**Named parameter.** Sets the callback for popup state change events.|
|arrowOffset|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Sets the offset of the popup arrow on the popup window. Initial value is 0.vp.|
|showInSubWindow|?Bool|No|None|**Named parameter.** Sets whether to display the bubble in a sub-window. Initial value is false.|
|mask|?[Color](./cj-common-types.md#class-color)|No|None|**Named parameter.** Sets the color of the mask layer. Initial value is Color(0x1000000).|
|messageOptions|?[PopupMessageOptions](#class-popupmessageoptions)|No|None|**Named parameter.** Sets the parameters for popup message text. Initial value is PopupMessageOptions().|
|targetSpace|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Sets the gap between the popup and the target. Initial value is 0.vp.|
|enableArrow|?Bool|No|None|**Named parameter.** Whether to enable the arrow. Initial value is true.|
|offset|?[Position](#class-position)|No|None|**Named parameter.** Sets the offset of the popup component relative to the display position set by placement. Initial value is Position(x:0.0, y: 0.0).|
|popupColor|?[Color](./cj-common-types.md#class-color)|No|None|**Named parameter.** Sets the color of the tooltip bubble. Initial value is Color(0x1000000).|
|autoCancel|?Bool|No|None|**Named parameter.** Sets whether to automatically close the bubble when there is an operation on the page. Initial value is true.|
|width|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Sets the popup width. Initial value is 0.vp.|
|arrowPointPosition|?[ArrowPointPosition](./cj-common-types.md#enum-arrowpointposition)|No|None|**Named parameter.** Sets the display position of the bubble arrow point relative to the parent component.|
|arrowWidth|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Arrow width. Initial value is 16.vp.|
|arrowHeight|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Arrow height. Initial value is 8.vp.|
|radius|?[Length](./cj-common-types.md#interface-length)|No|None|**Named parameter.** Sets the border radius of the bubble. Initial value is 20.vp.|
|shadow|?[ShadowStyle](./cj-common-types.md#enum-shadowstyle)|No|None|**Named parameter.** Sets the bubble shadow. Initial value is ShadowStyle.OuterDefaultMD.|
|backgroundBlurStyle|?[BlurStyle](#enum-blurstyle)|No|Option.None|**Named parameter.** Sets the blur background parameters for the bubble. Initial value is BlurStyle.ComponentUltraThick.|
|transition|?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)|No|Option.None|**Named parameter.** Customizes the animation effect for popup display and exit.|
|onWillDismiss|Option\<([DismissPopupAction](#class-dismisspopupaction)) -> Unit>|No|None|**Named parameter.** Sets the callback function to intercept the dismiss event.|
|followTransformOfTarget|?Bool|No|None|**Named parameter.** When the host component bound to the bubble or the parent container of the host component has transformations such as rotation or scaling applied, sets whether the bubble can be displayed at the corresponding transformed position.|

## class MenuElement

```cangjie
public class MenuElement
```

**Function:** Configures menu item icons and text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?ResourceStr, () -> Unit)

```cangjie
public init(value!: ?ResourceStr, action!: () -> Unit)
```

**Function:** Creates a MenuElement object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| value | ?[ResourceStr](./cj-common-types.md#interface-resourcestr) | Yes | - | **Named parameter.** Menu item text. |
| action | () -> Unit | Yes | - | **Named parameter.** Callback for menu item click events. |

## class CustomPopupOptions

```cangjie
public class CustomPopupOptions
```

**Function:** Parameters for displaying popup windows.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var builder

```cangjie
public var builder: CustomBuilder
```

**Function:** Builder for the content of the tooltip bubble.

> **Note:**
>
> popup is a common attribute, and nested popups are not supported in custom popups. The position property is not supported for the first-level container components under builder; using it will prevent the bubble from displaying. If custom components are used in the builder, the aboutToAppear and aboutToDisappear lifecycle methods of the custom components are unrelated to the visibility of the popup window and cannot be used to determine the popup's visibility.

**Type:** [CustomBuilder](#type-custombuilder)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var placement

```cangjie
public var placement: ?Placement
```

**Function:** Sets the preferred display position of the bubble component. If the current position cannot accommodate it, the position will be automatically adjusted.

**Type:** ?[Placement](#enum-placement)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var backgroundColor

```cangjie
public var backgroundColor: ?Color
```

**Function:** Sets the background color of the tooltip bubble.

**Type:** ?[Color](./cj-common-types.md#class-color)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**Function:** Sets whether to display the arrow. If the length of the bubble on the side where the arrow is located is insufficient to display the arrow, the arrow will not be shown by default. For example, if placement is set to Left and the bubble height is less than the sum of the arrow width (32.vp) and twice the bubble corner radius (48.vp) (80.vp), the arrow will not be displayed.

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var autoCancel

```cangjie
public var autoCancel: ?Bool
```

**Function:** Sets whether to automatically close the bubble when there is an operation on the page.

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onStateChange

```cangjie
public var onStateChange: Option<(PopupStateChangeParam) -> Unit>
```

**Function:** Sets the callback for popup state changes, with the parameter being the current display state of the popup.

**Type:** Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit>

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var popupColor

```cangjie
public var popupColor: ?Color
```

**Function:** Sets the color of the tooltip bubble. To remove the blur background effect, set backgroundBlurStyle to BlurStyle.NONE.

**Type:** ?[Color](./cj-common-types.md#class-color)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**Function:** Sets the offset of the popup arrow on the popup window. When the arrow is above or below the bubble, a value of 0 means the arrow is aligned to the far left, and the offset is the distance from the arrow to the far left, defaulting to center alignment. When the arrow is to the left or right of the bubble, the offset is the distance from the arrow to the top, defaulting to center alignment. If displayed at the edge of the screen, the bubble will automatically shift left or right, and a value of 0 means the arrow will always point to the bound component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var showInSubWindow

```cangjie
public var showInSubWindow: ?Bool
```

**Function:** Sets whether to display the bubble in a sub-window. The default value is false (not displayed).

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var mask

```cangjie
public var mask: ?Color
```

**Function:** Sets the color of the mask layer.

**Type:** ?[Color](./cj-common-types.md#class-color)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var targetSpace

```cangjie
public var targetSpace: ?Length
```

**Function:** Sets the gap between the popup and the target.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offset

```cangjie
public var offset: ?Position
```

**Function:** Sets the offset of the popup component relative to the display position set by placement. Percentage values are not supported.

**Type:** ?[Position](#class-position)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var width

```cangjie
public var width: ?Length
```

**Function:** Sets the width of the popup window.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowPointPosition

```cangjie
public var arrowPointPosition: Option<ArrowPointPosition>
```

**Function:** Sets the position of the bubble's arrow relative to the parent component's display position. The arrow can be positioned at "Start", "Center", or "End" in both vertical and horizontal directions. All these positions are within the bounds of the parent component and will not exceed its boundaries.

**Type:** Option<[ArrowPointPosition](#enum-arrowpointposition)>

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowWidth

```cangjie
public var arrowWidth: ?Length
```

**Function:** Sets the width of the arrow. If the set arrow width exceeds the length of the side minus twice the bubble's corner radius, the arrow will not be drawn.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowHeight

```cangjie
public var arrowHeight: ?Length
```

**Function:** Sets the height of the arrow.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var radius

```cangjie
public var radius: ?Length
```

**Function:** Sets the corner radius of the popup window.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var shadow

```cangjie
public var shadow: ?ShadowStyle
```

**Function:** Sets the shadow style of the popup window.

**Type:** ?[ShadowStyle](#enum-shadowstyle)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**Function:** Sets the background blur style of the popup window.

**Type:** ?[BlurStyle](#enum-blurstyle)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var focusable

```cangjie
public var focusable: ?Bool
```

**Function:** Sets whether the bubble gains focus after popping up.

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var transition

```cangjie
public var transition: Option<TransitionEffect>
```

**Function:** Customizes the animation effects for popup window display and exit.

**Type:** Option<[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)>

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onWillDismiss

```cangjie
public var onWillDismiss: Option<(DismissPopupAction) -> Unit>
```

**Function:** Sets the callback function to intercept the exit event.

> **Note:**
>
> Within the onWillDismiss callback, you cannot perform another onWillDismiss interception.

**Type:** Option<([DismissPopupAction](#class-dismisspopupaction)) -> Unit>

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var followTransformOfTarget

```cangjie
public var followTransformOfTarget: ?Bool
```

**Function:** Determines whether the bubble can be displayed at the transformed position when the host component it is bound to or the parent container of the host component has transformations such as rotation or scaling applied.

**Type:** ?Bool

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(() -> Unit, Option\<Placement>, ?Color, ?Bool, ?Bool, Option\<(PopupStateChangeParam) -> Unit>, ?Bool, ?Color, ?Length, ?Color, ?Length, ?Position, ?Length, ?ArrowPointPosition, ?Length, ?Length, ?Length, ?ShadowStyle, Option\<BlurStyle>, ?Bool, Option\<TransitionEffect>, Option\<(DismissPopupAction) -> Unit>, ?Bool)

```cangjie
public init(builder!: () -> Unit, placement!: ?Placement = Option.None, popupColor!: ?Color = None, enableArrow!: ?Bool = None, autoCancel!: ?Bool = None, onStateChange!: Option<(PopupStateChangeParam) -> Unit> = Option.None, showInSubWindow!: ?Bool = None, backgroundColor!: ?Color = None, arrowOffset!: ?Length = None, mask!: ?Color = None, targetSpace!: ?Length = None, offset!: ?Position = None, width!: ?Length = None, arrowPointPosition!: ?ArrowPointPosition = None, arrowWidth!: ?Length = None, arrowHeight!: ?Length = None, radius!: ?Length = None, shadow!: ?ShadowStyle = None, backgroundBlurStyle!: ?BlurStyle = Option.None, focusable!: ?Bool = None, transition!: Option<TransitionEffect> = Option.None, onWillDismiss!: Option<(DismissPopupAction) -> Unit> = None, followTransformOfTarget!: ?Bool = None)
```

**Function:** Constructor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| builder | () -> Unit | Yes | - | **Named parameter.** Builder for the content of the tooltip bubble.<br>**Note:** Only supports receiving custom builder functions decorated with @Builder. |
| placement | Option<[Placement](#enum-placement)> | No | Option.None | **Named parameter.** Preferred display position of the bubble component.<br>**Note:** If the current position cannot accommodate it, the position will be automatically adjusted. Initial value is Placement.Bottom. |
| popupColor | ?[Color](./cj-common-types.md#class-color) | No | None | **Named parameter.** Background color of the tooltip bubble. Initial value is Color(0x1000000). |
| enableArrow | ?Bool | No | None | **Named parameter.** Whether to display the arrow.<br>**Note:** If the length of the bubble on the side where the arrow is located is insufficient to display the arrow, the arrow will not be shown by default. For example, if placement is set to Left but the bubble height is less than the arrow width (32vp), the arrow will not be displayed. Initial value is true. |
| autoCancel | ?Bool | No | None | **Named parameter.** Whether to automatically close the bubble when there is an operation on the page. Initial value is true. |
| onStateChange | Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit> | No | Option.None | **Named parameter.** Callback for popup state changes, with the parameter being the current display state of the popup. |
| showInSubWindow | ?Bool | No | None | **Named parameter.** Whether to display the bubble in a sub-window. Initial value is false. |
| backgroundColor | ?[Color](./cj-common-types.md#class-color) | No | None | **Named parameter.** Background color of the tooltip bubble. Initial value is Color(0x1000000). |
| arrowOffset | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Offset of the popup arrow on the popup window.<br>**Note:** When the arrow is above or below the bubble, a value of 0 means the arrow is aligned to the far left, and the offset is the distance from the arrow to the far left, defaulting to center alignment. When the arrow is to the left or right of the bubble, the offset is the distance from the arrow to the top, defaulting to center alignment. If displayed at the edge of the screen, the bubble will automatically shift left or right, and a value of 0 means the arrow will always point to the bound component. Initial value is 0.vp. |
| mask | ?[Color](./cj-common-types.md#class-color) | No | None | **Named parameter.** Color of the tooltip bubble's mask layer. |
| targetSpace | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** Sets the gap between the popup and the target. Initial value is 0.vp.|

## class SheetOptions

```cangjie
public class SheetOptions <: BindOptions
```

**Function:** Configures optional properties for semi-modal pages.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:**

- [BindOptions](#class-bindoptions)

### init(Option\<ResourceColor>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<SheetSize>, Option\<Array\<SheetSize>>, Option\<SheetType>, Option\<Bool>, Option\<Bool>, Option\<BlurStyle>, Option\<Color>, Option\<() -> Unit>, Option\<Bool>, Option\<(SheetDismiss) -> Unit>, Option\<(DismissSheetAction) -> Unit>, Option\<(SpringBackAction) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<Length>, Option\<Color>, Option\<EdgeStyles>, Option\<Length>, Option\<ShadowOptions>, Option\<SheetMode>, Option\<ScrollSizeMode>)

```cangjie
public init(backgroundColor!: Option<ResourceColor> = Option.None, onAppear!: Option<() -> Unit> = Option.None, onDisappear!: Option<() -> Unit> = Option.None, onWillAppear!: Option<() -> Unit> = Option.None, onWillDisappear!: Option<() -> Unit> = Option.None, height!: Option<SheetSize> = Option.None, detents!: Option<Array<SheetSize>> = Option.None, preferType!: Option<SheetType> = Option.None, showClose!: Option<Bool> = Option.None, dragBar!: Option<Bool> = Option.None, blurStyle!: Option<BlurStyle> = Option.None, maskColor!: Option<Color> = Option.None, title!: Option<() -> Unit> = Option.None, enableOutsideInteractive!: Option<Bool> = Option.None, shouldDismiss!: Option<(SheetDismiss) -> Unit> = Option.None, onWillDismiss!: Option<(DismissSheetAction) -> Unit> = Option.None, onWillSpringBackWhenDismiss!: Option<(SpringBackAction) -> Unit> = Option.None, onHeightDidChange!: Option<(Float32) -> Unit> = Option.None, onDetentsDidChange!: Option<(Float32) -> Unit> = Option.None, onWidthDidChange!: Option<(Float32) -> Unit> = Option.None, onTypeDidChange!: Option<(Float32) -> Unit> = Option.None, borderWidth!: Option<Length> = None, borderColor!: Option<Color> = None, borderStyle!: Option<EdgeStyles> = None, width!: Option<Length> = None, shadow!: Option<ShadowOptions> = None, mode!: Option<SheetMode> = None, scrollSizeMode!: Option<ScrollSizeMode> = None)
```

**Function:** Constructor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| backgroundColor | Option<[ResourceColor](./cj-common-types.md#interface-resourcecolor)> | No | Option.None | **Named parameter.** Background color of the semi-modal page. Default value is Color.White. |
| onAppear | Option\<() -> Unit> | No | Option.None | **Named parameter.** Callback function when the semi-modal page appears (after animation ends). |
| onDisappear | Option\<() -> Unit> | No | Option.None | **Named parameter.** Callback function when the semi-modal page disappears (after animation ends). |
| onWillAppear | Option\<() -> Unit> | No | Option.None | **Named parameter.** Callback function when the semi-modal page is about to appear (before animation starts). |
| onWillDisappear | Option\<() -> Unit> | No | Option.None | **Named parameter.** Callback function when the semi-modal page is about to disappear (before animation starts).<br>**Note:**<br>Modifying state variables in the onWillDisappear function is not allowed, as it may cause unstable component behavior. |
| height | Option<[SheetSize](#enum-sheetsize)> | No | Option.None | **Named parameter.** Height of the semi-modal.<br>**Note:**<br>For bottom sheets in portrait mode, this property is invalid when detents is set.<br>For bottom sheets in portrait mode, the maximum height is 8vp from the signal bar.<br>For bottom sheets in landscape mode, this property is invalid, and the height is 8vp from the top of the screen.<br>For center sheets and follow sheets, setting the type to SheetSize.Large and SheetSize.Medium is invalid, and the default height is 560vp. The minimum height for center sheets and follow sheets is 320vp, and the maximum height is 90% of the window's short side. When using Length to set the height or SheetSize.FitContent for adaptive height, if the height exceeds the maximum, the maximum height is displayed; if it is less than the minimum, the minimum height is displayed. |
| detents | Option<Array<[SheetSize](#enum-sheetsize)>> | No | Option.None | **Named parameter.** Height presets for the semi-modal page.<br>**Note:**<br>Effective for bottom sheets in portrait mode. The first height in the array is the initial height.<br>The panel can be dragged to switch between presets. Whether it snaps to the target preset after release depends on two conditions: speed and distance. If the speed exceeds the threshold, it snaps to the target preset in the direction of the drag; if the speed is below the threshold, the distance condition is applied. If the displacement distance > 1/2 of the current position to the target position, it snaps to the target preset; otherwise, it returns to the current preset. Speed threshold: 1000, distance threshold: 50%. |
| preferType | Option<[SheetType](#enum-sheettype)> | No | Option.None | **Named parameter.** Style of the semi-modal page.<br>**Note:**<br>preferType cannot be set to SheetType.Bottom. |
| showClose | Option\<Bool> | No | Option.None | **Named parameter.** Whether to show the close icon. The close icon is displayed by default. When using the close icon to close the semi-modal page, set the isShow parameter to false in the onDisappear callback function. |
| dragBar | Option\<Bool> | No | Option.None | **Named parameter.** Whether to show the control bar.<br>**Note:**<br>The control bar is displayed by default when the detents property is set with multiple heights. Otherwise, the control bar is not displayed. |
| blurStyle | Option\<[BlurStyle](#enum-blurstyle)> | No | Option.None | **Named parameter.** Blur background for the semi-modal panel. |
| maskColor | Option<[Color](./cj-common-types.md#class-color)> | No | Option.None | **Named parameter.** Background mask color for the semi-modal page. |
| title | Option\<() -> Unit> | No | Option.None | **Named parameter.** Title of the semi-modal panel.<br>**Note:** Only supports receiving custom builder functions decorated with @Builder. |
| enableOutsideInteractive | Option\<Bool> | No | Option.None | **Named parameter.** Whether the page where the semi-modal is located allows interaction.<br>**Note:**<br>When set to true, interaction is allowed, and the mask is not displayed; when set to false, interaction is not allowed, and the mask is displayed. If not set, bottom sheets and center sheets do not allow interaction by default, while follow sheets allow interaction. When set to true, maskColor settings are invalid. |
| shouldDismiss | Option<([SheetDismiss](#class-sheetdismiss)) -> Unit> | No | Option.None | **Named parameter.** Callback function for interactive closing of the semi-modal page.<br>**Note:**<br>When the user performs actions like pull-down to close, back event, click mask to close, or close button to close, if this callback is registered, the page will not close immediately. |
| onWillDismiss | Option<([DismissSheetAction](#class-dismisssheetaction)) -> Unit> | No | Option.None | **Named parameter.** Callback function for interactive closing of the semi-modal page, allowing developers to register and obtain the type of closing operation to decide whether to close the semi-modal state.<br>**Note:**<br>When the user triggers a close operation, if this callback is registered, the page will not close immediately. Instead, the developer can determine the type of closing operation through the reason parameter in the callback and decide whether to close the semi-modal page. If this callback is not registered, the semi-modal page closes normally when the user performs a close operation. In the onWillDismiss callback, onWillDismiss interception cannot be performed again. Recommended for secondary confirmation scenarios. |
| onWillSpringBackWhenDismiss | Option<([SpringBackAction](#class-springbackaction)) -> Unit> | No | Option.None | **Named parameter.** Callback function to control the springback effect before interactive closing of the semi-modal page, allowing developers to register and control the springback effect during interactive closing.<br>Note:<br>When the user triggers a pull-down close operation and both this callback and shouldDismiss or onWillDismiss are registered, the developer can control whether to spring back during pull-down closing. The springBack method can be called in the callback to achieve the springback effect. Alternatively, not calling springBack cancels the springback effect.<br>If this callback is not registered but shouldDismiss or onWillDismiss is registered, the default behavior is to trigger a springback effect during pull-down closing, and then decide whether to close the semi-modal based on the behavior in shouldDismiss or onWillDismiss.<br>If this callback is not registered and neither shouldDismiss nor onWillDismiss is registered, the default behavior is to close the semi-modal during pull-down closing. |
| onHeightDidChange | Option\<(Float32) -> Unit> | No | Option.None | **Named parameter.** Callback function for height changes of the semi-modal page.<br>Note:<br>For bottom sheets, height changes are returned frame by frame only during preset changes and drag operations. For semi-modal pull-up and soft keyboard avoidance, only the final height is returned. For other sheets, only the final height is returned during pull-up. The return value is in px. |
| onDetentsDidChange | Option\<(Float32) -> Unit> | No | Option.None | **Named parameter.** Callback function for preset changes of the semi-modal page.<br>Note:<br>For bottom sheets, the final height is returned during preset changes. The return value is in px. |
| onWidthDidChange | Option\<(Float32) -> Unit> | No | Option.None | **Named parameter.** Callback function for width changes of the semi-modal page.<br>Note:<br>The final width is returned during width changes. The return value is in px. |
| onTypeDidChange | Option\<(Float32) -> Unit> | No | Option.None | **Named parameter.** Callback function for form changes of the semi-modal page.<br>Note:<br>The final form is returned during form changes. |
| borderWidth | Option<[Length](./cj-common-types.md#interface-length)> | No | None | **Named parameter.** Border width of the semi-modal page. The width of each of the four borders can be set separately.<br>Percentage parameter: Sets the border width of the semi-modal page as a percentage of the parent element's width.<br>When the left and right borders of the semi-modal page exceed its width, or the top and bottom borders exceed its height, the display may not meet expectations.<br>Note:<br>For bottom sheets, the bottom border width setting is invalid. |
| borderColor | Option<[Color](./cj-common-types.md#class-color)> | No | None | **Named parameter.** Border color of the semi-modal page. If using the borderColor property, it must be used together with the borderWidth property.<br>Note:<br>For bottom sheets, the bottom border color setting is invalid. |
| borderStyle | Option<[EdgeStyles](#class-edgestyles)> | No | None | **Named parameter.** Border style of the semi-modal page. If using the borderStyle property, it must be used together with the borderWidth property.<br>Note:<br>For bottom sheets, the bottom border style setting is invalid. |
| width | Option<[Length](./cj-common-types.md#interface-length)> | No | None | **Named parameter.** Width of the semi-modal page. Percentage parameter: Sets the width of the semi-modal page as a percentage of the parent element's width. |
| shadow | Option<[ShadowOptions](#class-shadowoptions)> | No | None | **Named parameter.** Shadow effect.<br>Initial value:<br>Before API version 26, the initial value is ShadowOptions(radius: 0.0);<br>From API version 26 onward, the initial value is ShadowOptions(radius: -1.0). |
| mode | Option<[SheetMode](#enum-sheetmode)> | No | None | **Named parameter.** Shadow of the semi-modal page. |
| scrollSizeMode | Option<[ScrollSizeMode](#enum-scrollsizemode)> | No | None | **Named parameter.** Refresh timing of the content area during semi-modal panel scrolling. |

## class PopupMessageOptions

```cangjie
public class PopupMessageOptions
```

**Function:** Parameters for popup message text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var textColor

```cangjie
public var textColor: ?ResourceColor
```

**Function:** Sets the text color of the popup message.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var font

```cangjie
public var font: ?Font
```

**Function:** Sets the font properties of the popup message. Does not support setting the family.

**Type:** ?[Font](#class-font)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?ResourceColor, ?Font)

```cangjie
public init(textColor!: ?ResourceColor = None, font!: ?Font = None)
```

**Function:** Constructor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| textColor | ?[ResourceColor](./cj-common-types.md#interface-resourcecolor) | No | None | **Named parameter.** Text color of the popup message. Initial value is Color(0x000000). |
| font | ?[Font](#class-font) | No | None | **Named parameter.** Font properties of the popup message. Initial value is Font(). |

## class OverlayOffset

```cangjie
public class OverlayOffset
```

**Function:** Sets the offset of the overlay.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var x

```cangjie
public var x: ?Float64
```

**Function:** Horizontal offset.

**Type:** ?Float64

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var y

```cangjie
public var y: ?Float64
```

**Function:** Vertical offset.

**Type:** ?Float64

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Float64, ?Float64)

```cangjie
public init(x!: ?Float64 = None, y!: ?Float64 = None)
```

**Function:** Constructs the overlay offset.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| x | ?Float64 |

## class SpringBackAction

```cangjie
public class SpringBackAction
```

**Function:** Controls the rebound type before semi-modal closure.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func springBack()

```cangjie
public func springBack(): Unit
```

**Function:** Controls the rebound function before semi-modal page closure. Developers should call this when semi-modal rebound is needed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## class EdgeWidths

```cangjie
public class EdgeWidths
```

**Function:** Sets the border width of the dialog background. At least one parameter must be passed in when this object is introduced.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var top

```cangjie
public var top: ?Length
```

**Function:** Width of the top border.

**Type:** ?[Length](#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var right

```cangjie
public var right: ?Length
```

**Function:** Width of the right border.

**Type:** ?[Length](#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var bottom

```cangjie
public var bottom: ?Length
```

**Function:** Width of the bottom border.

**Type:** ?[Length](#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var left

```cangjie
public var left: ?Length
```

**Function:** Width of the left border.

**Type:** ?[Length](#interface-length)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(top!: ?Length = None, right!: ?Length = None, bottom!: ?Length = None, left!: ?Length = None)
```

**Function:** Constructs an EdgeWidths object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|top|?[Length](#interface-length)|No|None|**Named parameter.** Width of the top border. The initial value is 0.vp.|
|right|?[Length](#interface-length)|No|None|**Named parameter.** Width of the right border. The initial value is 0.vp.|
|bottom|?[Length](#interface-length)|No|None|**Named parameter.** Width of the bottom border. The initial value is 0.vp.|
|left|?[Length](#interface-length)|No|None|**Named parameter.** Width of the left border. The initial value is 0.vp.|

## class ResizableOptions

```cangjie
public class ResizableOptions
```

**Function:** Resizable image options for image stretching, used to define the stretchable area and fixed area of the image.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### var slice

```cangjie
public var slice: ?EdgeWidths
```

**Function:** Edge widths type, used to describe the widths of a component border in different directions.

> **Note:**
>
> - This attribute takes effect only when both bottom and right are greater than 0.
> - When top is set, the top part of the image is stretched while the pixel values of the image remain unchanged.
> - When right is set, the right part of the image is stretched while the pixel values of the image remain unchanged.
> - When bottom is set, the bottom part of the image is stretched while the pixel values of the image remain unchanged.
> - When left is set, the left part of the image is stretched while the pixel values of the image remain unchanged.
> - The default width of each direction is 0. The default unit is vp when a number is passed in.

**Type:** ?[EdgeWidths](#class-edgewidths)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### init(?EdgeWidths)

```cangjie
public init(slice!: ?EdgeWidths)
```

**Function:** Constructs a ResizableOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|slice|?[EdgeWidths](#class-edgewidths)|Yes|-|**Named parameter.** Edge widths type, used to describe the widths of a component border in different directions.|

## class Rectangle

```cangjie
public class Rectangle
```

**Function:** Defines the region position type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var x

```cangjie
public var x: ?Length
```

**Function:** The x-axis coordinate of the touch point relative to the top-left corner of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var y

```cangjie
public var y: ?Length
```

**Function:** The y-axis coordinate of the touch point relative to the top-left corner of the component.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var width

```cangjie
public var width: ?Length
```

**Function:** The width of the touch hotspot.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var height

```cangjie
public var height: ?Length
```

**Function:** The height of the touch hotspot.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(x!: ?Length = None, y!: ?Length = None, width!: ?Length = None, height!: ?Length = None)
```

**Function:** Constructs a Rectangle-type object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| x | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** The x-axis coordinate of the touch point relative to the top-left corner of the component. Initial value is 0.vp. |
| y | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** The y-axis coordinate of the touch point relative to the top-left corner of the component. Initial value is 0.vp. |
| width | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** The width of the touch hotspot. Initial value is 100.percent. |
| height | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** The height of the touch hotspot. Initial value is 100.percent. |

## class DismissPopupAction

```cangjie
public class DismissPopupAction
```

**Function:** Sets the popup interactive closure interception switch and interception callback function.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### let reason

```cangjie
public let reason: DismissReason
```

**Function:** The closure reason, returns the event reason for intercepting popup disappearance.

**Type:** [DismissReason](#enum-dismissreason)

**Read-Write Access:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**Function:** The semi-modal page closure callback function. Developers should call this when exiting the page.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## class ContextMenuOptions

```cangjie
public class ContextMenuOptions
```

**Function:** Configures parameters for the popup menu.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var offset

```cangjie
public var offset: ?Position
```

**Function:** The offset of the popup menu position, which does not cause the menu to display beyond the screen boundaries.

**Type:** ?[Position](#class-position)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var placement

```cangjie
public var placement: Option<Placement>
```

**Function:** The preferred display position of the menu component. If the current position cannot accommodate it, the position will be automatically adjusted.

**Type:** Option<[Placement](#enum-placement)>

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**Function:** Whether to display the arrow. If the menu size and position are insufficient to place the arrow, it will not be displayed.

**Type:** ?Bool

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**Function:** The offset of the arrow at the menu. The offset must be valid and greater than 0 when converted to a specific value. Additionally, this value will not cause the arrow to exceed the safe distance around the menu when it takes effect.

**Type:** ?[Length](./cj-common-types.md#interface-length)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var preview

```cangjie
public var preview: ?CustomBuilder
```

**Function:** The preview content style for long-press floating menus or menus displayed using bindContextMenu, which is user-defined content.

**Type:** ?[CustomBuilder](#type-custombuilder)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var previewAnimationOptions

```cangjie
public var previewAnimationOptions: ?ContextMenuAnimationOptions
```

**Function:** Controls the start and end scaling factors (relative to the original preview image) for the long-press preview display animation.

**Type:** ?[ContextMenuAnimationOptions](#class-contextmenuanimationoptions)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onAppear

```cangjie
public var onAppear: ?() -> Unit
```

**Function:** The event callback when the menu pops up.

**Type:** ?() -> Unit

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var onDisappear

```cangjie
public var onDisappear: ?() -> Unit
```

**Function:** The event callback when the menu disappears.

**Type:** ?() -> Unit

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var aboutToAppear

```cangjie
public var aboutToAppear: ?() -> Unit
```

**Function:** The event callback before the menu display animation.

**Type:** ?() -> Unit

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var aboutToDisappear

```cangjie
public var aboutToDisappear: ?() -> Unit
```

**Function:** The event callback before the menu exit animation.

**Type:** ?() -> Unit

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var backgroundColor

```cangjie
public var backgroundColor: ?ResourceColor
```

**Function:** The background color of the popup.

**Type:** ?[ResourceColor](./cj-common-types.md#interface-resourcecolor)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**Function:** The blur material of the popup background.

**Type:** ?[BlurStyle](#enum-blurstyle)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**Function:** Sets the transition effect for menu display and exit.

**Type:** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**Read-Write Access:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?Position, Option\<Placement>, ?Bool, ?Length, Option\<() -> Unit>, ?ContextMenuAnimationOptions, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?ResourceColor, Option\<BlurStyle>, ?TransitionEffect, ?BorderRadiuses, ?Margin)

```cangjie
public init(offset!: ?Position = None, placement!: Option<Placement> = Option.None, enableArrow!: ?Bool = None, arrowOffset!: ?Length = None, preview!: Option<() -> Unit> = Option.None, previewAnimationOptions!: ?ContextMenuAnimationOptions = None, onAppear!: ?() -> Unit = None, onDisappear!: ?() -> Unit = None, aboutToAppear!: ?() -> Unit = None, aboutToDisappear!: ?() -> Unit = None, backgroundColor!: ?ResourceColor = None, backgroundBlurStyle!: ?BlurStyle = Option.None, transition!: ?TransitionEffect = None, borderRadius!: ?BorderRadiuses = None, layoutRegionMargin!: ?Margin = None)
```

**Function:** Creates a ContextMenuOptions object.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| offset | ?[Position](#class-position) | No | None | **Named parameter.** The offset of the popup menu position, which does not cause the menu to display beyond the screen boundaries.<br> **Note:**<br> When the menu type is a popup relative to the parent component area, the width or height of the area is automatically included in the offset based on the menu position property (placement).<br> When the menu appears above the parent component (placement set to Placement.TopLeft, Placement.Top, Placement.TopRight), a positive x value offsets the menu to the right relative to the component, and a positive y value offsets the menu upward relative to the component.<br> When the menu appears below the parent component (placement set to Placement.BottomLeft, Placement.Bottom, Placement.BottomRight), a positive x value offsets the menu to the right relative to the component, and a positive y value offsets the menu downward relative to the component.<br> When the menu appears to the left of the parent component (placement set to Placement.LeftTop, Placement.Left, Placement.LeftBottom), a positive x value offsets the menu to the left relative to the component, and a positive y value offsets the menu downward relative to the component.<br> When the menu appears to the right of the parent component (placement set to Placement.RightTop, Placement.Right, Placement.RightBottom), a positive x value offsets the menu to the right relative to the component, and a positive y value offsets the menu downward relative to the component.<br> If the menu adjusts its display position (inconsistent with the initial main direction of placement), the offset value (offset) becomes invalid. |
| placement | Option\<[Placement](#enum-placement)> | No | Option.None | **Named parameter.** The preferred display position of the menu component. If the current position cannot accommodate it, the position will be automatically adjusted.<br> **Note:**<br> When the placement value is set to undefined, null, or this option is not set, it is treated as unset. When using bindMenu, it is set to the initial value: Placement.BottomLeft. |
| enableArrow | ?Bool | No | None | **Named parameter.** Whether to display the arrow. If the menu size and position are insufficient to place the arrow, it will not be displayed.<br> **Note:** <br> When enableArrow is true and placement is unset or has an invalid value, the menu is displayed above the target by default. Otherwise, it is displayed according to the placement position. If the current position cannot accommodate it, the position will be automatically adjusted. When enableArrow is undefined, the arrow is not displayed. |
| arrowOffset | ?[Length](./cj-common-types.md#interface-length) | No | None | **Named parameter.** The offset of the arrow at the menu. The offset must be valid and greater than 0 when converted to a specific value. Additionally, this value will not cause the arrow to exceed the safe distance around the menu when it takes effect.<br> Unit: vp<br> **Note:**<br> The safe distance around the menu is the sum of the menu corner radius and half the arrow width.<br> The offset is calculated in the horizontal or vertical direction based on the configured placement.<br> When the arrow is in the horizontal direction of the menu, the offset is the distance from the arrow to the leftmost safe distance of the arrow. When the arrow is in the vertical direction of the menu, the offset is the distance from the arrow to the topmost safe distance of the arrow.<br> The default position of the arrow varies based on the configured placement:<br> When the menu does not avoid, and placement is set to Placement.Top or Placement.Bottom, the arrow is displayed horizontally and centered by default;<br> When placement is set to Placement.Left or Placement.Right, the arrow is displayed vertically and centered by default;<br> When placement is set to Placement.TopLeft or Placement.BottomLeft, the arrow is displayed horizontally by default, and the distance from the left edge of the menu is the arrow safe distance;<br> When placement is set to Placement.TopRight or Placement.BottomRight, the arrow is displayed horizontally by default, and the distance from the right edge of the menu is the arrow safe distance;<br> When placement is set to Placement.LeftTop or Placement.RightTop, the arrow is displayed vertically by default, and the distance from the top edge of the menu is the arrow safe distance;<br> When placement is set to Placement.LeftBottom or Placement.RightBottom, the arrow is displayed vertically by default, and the distance from the bottom edge of the menu is the arrow safe distance. |
| preview | Option\<() -> Unit> | No | Option.None | **Named parameter.** The preview content style for long-press floating menus or menus displayed using bindContextMenu, which is user-defined content.<br> **Note:** <br> - Only supports receiving custom builder functions decorated with @Builder.<br> - Not supported when triggered by responseType as ResponseType.RightClick. If responseType is ResponseType.RightClick, the preview content will not be displayed.<br> - When the preview parameter is not set, the enableArrow parameter takes effect.<br> - When the preview parameter is set to CustomBuilder, the arrow is not displayed even if enableArrow is true. |
| previewAnimationOptions | ?[ContextMenuAnimationOptions](#class-contextmenuanimationoptions) | No | None | **Named parameter.** Controls the start and end scaling factors (relative to the original preview image) for the long-press preview display animation. |
| onAppear | ?() -> Unit |

## class DismissContentCoverAction

```cangjie
public class DismissContentCoverAction
```

**Function:** Core callback class for handling full-screen modal page dismissal logic, responsible for intercepting close operations through callback mechanisms when triggered by user actions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### let reason

```cangjie
public let reason: DismissReason
```

**Function:** Type of dismissal reason.

**Type:** [DismissReason](#enum-dismissreason)

**Access:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**Function:** Explicitly triggers the modal page dismissal operation, serving as the sole entry point for controlling closure.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## class ContextMenuAnimationOptions

```cangjie
public class ContextMenuAnimationOptions
```

**Function:** Controls the start and end scaling ratios (relative to the original preview image) for long-press preview display animations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var scale

```cangjie
public var scale: ?VArray<Float64, $2>
```

**Function:** Scaling ratio relative to the original preview image at the start and end of the animation.

**Type:** ?VArray<Float64, $2>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**Function:** Sets the transition effect for menu display and exit.

**Type:** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var hoverScale

```cangjie
public var hoverScale: ?VArray<Float64, $2>
```

**Function:** Sets the scaling animation ratio (relative to the original preview image) for floating component screenshots in custom long-press scenarios, with transition effects between the preview and the screenshot.

**Type:** ?VArray<Float64, $2>

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### init(?VArray\<Float64, \$2>, ?TransitionEffect, ?VArray\<Float64, \$2>)

```cangjie
public init(scale!: ?VArray<Float64, $2> = None, transition!: ?TransitionEffect = None, hoverScale!: ?VArray<Float64, $2> = None)
```

**Function:** Constructor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| scale | ?VArray<Float64, $2> | No | None | **Named parameter.** Scaling ratio relative to the original preview image at the start and end of the animation.<br> **Note:** The scaling ratio should be set according to actual development scenarios. It is recommended to set values smaller than the preview image width or layout constraints. |
| transition | ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect) | No | None | **Named parameter.** Transition effect for menu display and exit.<br> **Note:** During menu exit animation, landscape/portrait switching will be avoided. Secondary menus do not inherit custom animations. Clicking secondary menus is allowed during pop-up but not during exit animation execution. For details, refer to the TransitionEffect object description. |
| hoverScale | ?VArray<Float64, $2> | No | None | **Named parameter.** Scaling animation ratio (relative to the original preview image) for floating component screenshots in custom long-press scenarios, with transition effects between the preview and the screenshot.<br> **Note:** If the scaling parameter is ≤0, it will not take effect.<br> When the transition interface is used, this parameter will not take effect.<br> When used alongside the scale interface, the scale interface's start value will not take effect.<br> For optimal experience, the final preview size should not be smaller than the original component screenshot size. The current preview animation dimensions are affected by component screenshots and custom preview sizes. Ensure display effects according to actual usage. |

## class DismissSheetAction

```cangjie
public class DismissSheetAction
```

**Function:** Callback function type for semi-modal page dismissal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### var reason

```cangjie
public var reason: ?DismissReason
```

**Function:** Reason for semi-modal page dismissal.

**Type:** ?[DismissReason](#enum-dismissreason)

**Access:** Read-write

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**Function:** Callback function for semi-modal page dismissal. Developers should call this when exiting the page.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum LengthUnit

```cangjie
public enum LengthUnit
```

**Function:** Length unit.

**Extensions:**

- [extend LengthUnit <: Equatable\<LengthUnit>](#extend-lengthunit--equatablelengthunit)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Type:** Equatable\<[LengthUnit](#enum-lengthunit)>

### Px

```cangjie
Px
```

**Function:** Basic pixel unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vp

```cangjie
Vp
```

**Function:** Screen density unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fp

```cangjie
Fp
```

**Function:** Font pixel unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Percent

```cangjie
Percent
```

**Function:** Percentage.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Lpx

```cangjie
Lpx
```

**Function:** Logical pixel unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### func getValue()

```cangjie
public func getValue(): Int32
```

**Function:** Gets the value of LengthUnit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Return Value:**

| Type | Description |
|:----|:----|
| Int32 | The value of LengthUnit. |

### static func parse(Int32)

```cangjie
public static func parse(value: Int32): LengthUnit
```

**Function:** Parses an Int32 value into a LengthUnit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| value | Int32 | Yes | - | The value to parse. |

**Return Value:**

| Type | Description |
|:----|:----|
| [LengthUnit](#enum-lengthunit) | The parsed LengthUnit. |

## enum ModalTransition

```cangjie
public enum ModalTransition
```

**Function:** Full-screen modal transition animation.

**Extensions:**

- [extend ModalTransition <: Equatable\<ModalTransition>](#extend-modaltransition--equatablemodaltransition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parent Types:**

- Equatable\<[ModalTransition](#enum-modaltransition)>

### Default

```cangjie
Default
```

**Function:** Vertical slide transition animation for full-screen modal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** No transition animation for full-screen modal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Alpha

```cangjie
Alpha
```

**Function:** Opacity fade transition animation for full-screen modal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SheetSize

```cangjie
public enum SheetSize
```

**Function:** Sets the height levels for semi-modal page transitions.

**Extensions:**

- [extend SheetSize <: Equatable\<SheetSize>](#extend-sheetsize--equatablesheetsize)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Medium

```cangjie
Medium
```

**Function:** Specifies the semi-modal height as half of the screen height.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Large

```cangjie
Large
```

**Function:** Specifies the semi-modal height to be nearly the full screen height.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FitContent

```cangjie
FitContent
```

**Function:** Specifies the semi-modal height to adapt to the content height.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SheetType

```cangjie
public enum SheetType
```

**Function:** Sets the style of semi-modal dialogs.

**Extensions:**

- [extend SheetType <: Equatable\<SheetType>](#extend-sheettype--equatablesheettype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bottom dialog.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Centered dialog.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Popup

```cangjie
Popup
```

**Function:** Follow-hand dialog. The follow-hand dialog panel does not support follow-hand sliding, and the panel does not close when swiped downward.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SheetMode

```cangjie
public enum SheetMode
```

**Function:** Sets the display hierarchy of semi-modal pages.

**Extensions:**

- [extend SheetMode <: Equatable\<SheetMode>](#extend-sheetmode--equatablesheetmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Overlay

```cangjie
Overlay
```

**Function:** Sets the semi-modal panel to display at the top level within the current UIContext, above all pages. It shares the same hierarchy as dialog components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Embedded

```cangjie
Embedded
```

**Function:** Sets the semi-modal panel to display at the top level within the current page.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ScrollSizeMode

```cangjie
public enum ScrollSizeMode
```

**Function:** Sets the refresh timing of the content area during semi-modal panel sliding.

**Extensions:**

- [extend ScrollSizeMode <: Equatable\<ScrollSizeMode>](#extend-scrollsizemode--equatablescrollsizemode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FollowDetent

```cangjie
FollowDetent
```

**Function:** Sets the semi-modal panel to update the content display area after follow-hand sliding ends.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Continuous

```cangjie
Continuous
```

**Function:** Sets the semi-modal panel to continuously update the content display area during sliding.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum KeySource

```cangjie
public enum KeySource
```

**Function:** Key source.

**Extensions:**

- [extend KeySource <: Equatable\<KeySource>](#extend-keysource--equatablekeysource)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Unknown

```cangjie
Unknown
```

**Function:** Unknown input device type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Keyboard

```cangjie
Keyboard
```

**Function:** Keyboard key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum KeyType

```cangjie
public enum KeyType
```

**Function:** Type of key event.

**Extensions:**

- [extend KeyType <: Equatable\<KeyType>](#extend-keytype--equatablekeytype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Unknown

```cangjie
Unknown
```

**Function:** Unknown type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Down

```cangjie
Down
```

**Function:** Key press down event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Up

```cangjie
Up
```

**Function:** Key release event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ModifierKey

```cangjie
public enum ModifierKey
```

**Function:** Input method modifier key types.

**Extensions:**

- [extend ModifierKey <: Equatable\<ModifierKey>](#extend-modifierkey--equatablemodifierkey)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ctrl

```cangjie
Ctrl
```

**Function:** Represents the Ctrl key on the keyboard.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Shift

```cangjie
Shift
```

**Function:** Represents the Shift key on the keyboard.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Alt

```cangjie
Alt
```

**Function:** Represents the Alt key on the keyboard.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FunctionKey

```cangjie
public enum FunctionKey
```

**Function:** Keyboard function keys.

**Extensions:**

- [extend FunctionKey <: CombinationKeyType](#extend-functionkey--combinationkeytype)
- [extend FunctionKey <: Equatable\<FunctionKey>](#extend-functionkey--equatablefunctionkey)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Esc

```cangjie
Esc
```

**Function:** Escape key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F1

```cangjie
F1
```

**Function:** F1 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F2

```cangjie
F2
```

**Function:** F2 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F3

```cangjie
F3
```

**Function:** F3 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F4

```cangjie
F4
```

**Function:** F4 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F5

```cangjie
F5
```

**Function:** F5 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F6

```cangjie
F6
```

**Function:** F6 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F7

```cangjie
F7
```

**Function:** F7 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F8

```cangjie
F8
```

**Function:** F8 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F9

```cangjie
F9
```

**Function:** F9 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F10

```cangjie
F10
```

**Function:** F10 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F11

```cangjie
F11
```

**Function:** F11 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### F12

```cangjie
F12
```

**Function:** F12 key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Tab

```cangjie
Tab
```

**Function:** Tab key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum DataPanelType

```cangjie
public enum DataPanelType
```

**Function:** Data panel type.

**Extensions:**

- [extend DataPanelType <: Equatable\<DataPanelType>](#extend-datapaneltype--equatabledatapaneltype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Circle

```cangjie
Circle
```

**Function:** Circular data panel.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Line

```cangjie
Line
```

**Function:** Linear data panel.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ItemState

```cangjie
public enum ItemState
```

**Function:** Item state.

**Extensions:**

- [extend ItemState <: Equatable\<ItemState>](#extend-itemstate--equatableitemstate)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Normal state, where the right-side text button is displayed normally and can be clicked to proceed to the next StepperItem.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Disabled

```cangjie
Disabled
```

**Function:** Disabled state, where the right-side text button is displayed in gray and cannot be clicked to proceed to the next StepperItem.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Waiting

```cangjie
Waiting
```

**Function:** Waiting state, where the right-side text button is not displayed, and a progress bar is shown instead. The button cannot be clicked to proceed to the next StepperItem.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Skip

```cangjie
Skip
```

**Function:** Skip state, where the right-side text button displays "Skip" by default. Custom logic can be defined in the Stepper's onSkip callback.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum RefreshStatus

```cangjie
public enum RefreshStatus
```

**Function:** Pull-down refresh status.

**Extensions:**

- [extend RefreshStatus <: Equatable\<RefreshStatus>](#extend-refreshstatus--equatablerefreshstatus)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Inactive

```cangjie
Inactive
```

**Function:** The refresh state of pull-down refresh.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Drag

```cangjie
Drag
```

**Function:** Pulling down, with the distance less than the refresh threshold.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OverDrag

```cangjie
OverDrag
```

**Function:** Pulling down, with the distance exceeding the refresh threshold.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Refresh

```cangjie
Refresh
```

**Function:** After pulling down, bouncing back to the refresh threshold and entering the refresh state.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Done

```cangjie
Done
```

**Function:** Refresh completed, returning to the initial state (top).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SeekMode

```cangjie
public enum SeekMode
```

**Function:** Seek mode.

**Extensions:**

- [extend SeekMode <: Equatable\<SeekMode>](#extend-seekmode--equatableseekmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PreviousKeyframe

```cangjie
PreviousKeyframe
```

**Function:** Seeks to the previous nearest keyframe.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NextKeyframe

```cangjie
NextKeyframe
```

**Function:** Seeks to the next nearest keyframe.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ClosestKeyframe

```cangjie
ClosestKeyframe
```

**Function:** Seeks to the nearest keyframe.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Accurate

```cangjie
Accurate
```

**Function:** Precise seeking, regardless of whether it is a keyframe.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum PlaybackSpeed

```cangjie
public enum PlaybackSpeed
```

**Function:** Defines playback speed.

**Extensions:**

- [extend PlaybackSpeed <: Equatable\<PlaybackSpeed>](#extend-playbackspeed--equatableplaybackspeed)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpeedForward075X

```cangjie
SpeedForward075X
```

**Function:** Plays at 0.75x speed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpeedForward100X

```cangjie
SpeedForward100X
```

**Function:** Plays at 1.00x speed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpeedForward125X

```cangjie
SpeedForward125X
```

**Function:** Plays at 1.25x speed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpeedForward175X

```cangjie
SpeedForward175X
```

**Function:** Plays at 1.75x speed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpeedForward200X

```cangjie
SpeedForward200X
```

**Function:** Plays at 2.00x speed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SelectStatus

```cangjie
public enum SelectStatus
```

**Function:** Defines the selection status type for checkboxes.

**Extensions:**

- [extend SelectStatus <: Equatable\<SelectStatus>](#extend-selectstatus--equatableselectstatus)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### All

```cangjie
All
```

**Function:** All checkboxes in a group are selected.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Part

```cangjie
Part
```

**Function:** Some checkboxes in a group are selected.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** No checkboxes in a group are selected.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum AnimationStatus

```cangjie
public enum AnimationStatus
```

**Function:** Defines animation playback status.

**Extensions:**

- [extend AnimationStatus <: Equatable\<AnimationStatus>](#extend-animationstatus--equatableanimationstatus)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Initial

```cangjie
Initial
```

**Function:** Initial state of animation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Running

```cangjie
Running
```

**Function:** Animation is playing.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Paused

```cangjie
Paused
```

**Function:** Animation is paused.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Stopped

```cangjie
Stopped
```

**Function:** Animation is stopped.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FillMode

```cangjie
public enum FillMode
```

**Function:** Defines the state before animation starts and after it ends in the current playback direction.

**Extensions:**

- [extend FillMode <: Equatable\<FillMode>](#extend-fillmode--equatablefillmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** No styles are applied to the target when animation is not executed, and the initial default state is restored after animation completes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Forwards

```cangjie
Forwards
```

**Function:** The target retains the state of the last keyframe during animation execution.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Backwards

```cangjie
Backwards
```

**Function:** The animation immediately applies the value defined in the first keyframe when applied to the target and retains this value during the delay period. The first keyframe depends on playMode: it's the 'from' state when playMode is Normal or Alternate, and the 'to' state when playMode is Reverse or AlternateReverse.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Both

```cangjie
Both
```

**Function:** The animation follows both Forwards and Backwards rules, extending animation properties in both directions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SwipeEdgeEffect

```cangjie
public enum SwipeEdgeEffect
```

**Function:** Swipe effect.

**Extensions:**

- [extend SwipeEdgeEffect <: Equatable\<SwipeEdgeEffect>](#extend-swipeedgeeffect--equatableswipeedgeeffect)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Spring

```cangjie
Spring
```

**Function:** When the swipe distance of a ListItem exceeds the size of the swiped-out component, it can continue to be swiped. Upon release, it rebounds according to the spring damping curve.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** The swipe distance of a ListItem cannot exceed the size of the swiped-out component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SharedTransitionEffectType

```cangjie
public enum SharedTransitionEffectType
```

**Function:** Shared element transition animation type.

**Extensions:**

- [extend SharedTransitionEffectType <: Equatable\<SharedTransitionEffectType>](#extend-sharedtransitioneffecttype--equatablesharedtransitioneffecttype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Static

```cangjie
Static
```

**Function:** The position of the target page element remains unchanged, and opacity animation can be configured. Currently, only static effects configured for redirecting to the target page will take effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Exchange

```cangjie
Exchange
```

**Function:** Moves the source page element to the position of the target page element and scales it appropriately.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ScrollState

```cangjie
public enum ScrollState
```

**Function:** Sets the current scroll state.

**Extensions:**

- [extend ScrollState <: Equatable\<ScrollState>](#extend-scrollstate--equatablescrollstate)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Idle

```cangjie
Idle
```

**Function:** Non-scrolling state.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Scroll

```cangjie
Scroll
```

**Function:** Finger dragging state.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fling

```cangjie
Fling
```

**Function:** Inertial scrolling after dragging ends.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageSmoothingQuality

```cangjie
public enum ImageSmoothingQuality
```

**Function:** Sets the image smoothing quality.

**Extensions:**

- [extend ImageSmoothingQuality <: Equatable\<ImageSmoothingQuality>](#extend-imagesmoothingquality--equatableimagesmoothingquality)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Low

```cangjie
Low
```

**Function:** Low quality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Medium

```cangjie
Medium
```

**Function:** Medium quality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### High

```cangjie
High
```

**Function:** High quality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum GestureMask

```cangjie
public enum GestureMask
```

**Function:** Gesture mask.

**Extensions:**

- [extend GestureMask <: Equatable\<GestureMask>](#extend-gesturemask--equatablegesturemask)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Does not block child component gestures; recognizes gestures according to the default gesture recognition order.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### IgnoreInternal

```cangjie
IgnoreInternal
```

**Function:** Blocks child component gestures, including system-built-in gestures on child components (e.g., swipe gestures on List components). If parent and child components overlap partially, only the overlapping area is blocked.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SwipeDirection

```cangjie
public enum SwipeDirection
```

**Function:** Specifies the swipe direction for triggering swipe gestures.

**Extensions:**

- [extend SwipeDirection <: Equatable\<SwipeDirection>](#extend-swipedirection--equatableswipedirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Horizontal

```cangjie
Horizontal
```

**Function:** Horizontal direction. Triggered when the angle between the finger swipe direction and the x-axis is less than 45 degrees.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vertical

```cangjie
Vertical
```

**Function:** Vertical direction. Triggered when the angle between the finger swipe direction and the y-axis is less than 45 degrees.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### All

```cangjie
All
```

**Function:** All directions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum PanDirection

```cangjie
public enum PanDirection
```

**Function:** Specifies the direction for pan gestures.

**Extensions:**

- [extend PanDirection <: Equatable\<PanDirection>](#extend-pandirection--equatablepandirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** All directions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** Pan to the left.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** Pan to the right.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Horizontal

```cangjie
Horizontal
```

**Function:** Horizontal direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Up

```cangjie
Up
```

**Function:** Pan upward.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Down

```cangjie
Down
```

**Function:** Pan downward.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vertical

```cangjie
Vertical
```

**Function:** Vertical direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### All

```cangjie
All
```

**Function:** All directions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Computed(UInt32)

```cangjie
Computed(UInt32)
```

**Function:** Supports logical AND (&) and logical OR (|) operations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### operator func |(PanDirection)

```cangjie
public operator func |(right: PanDirection): PanDirection
```

**Function:** Performs a logical OR (|) operation on PanDirection.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| right | [PanDirection](#enum-pandirection) | Yes | - | The PanDirection enum for the logical OR operation. |

**Return Value:**

| Type | Description |
|:----|:----|
| [PanDirection](#enum-pandirection) | The result of the logical OR operation. |

### operator func &(PanDirection)

```cangjie
public operator func &(right: PanDirection): PanDirection
```

**Function:** Performs a logical AND (&) operation on PanDirection.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| right | [PanDirection](#enum-pandirection) | Yes | - | The PanDirection enum for the logical AND operation. |

**Return Value:**

| Type | Description |
|:----|:----|
| [PanDirection](#enum-pandirection) | The result of the logical AND operation. |

## enum GestureMode

```cangjie
public enum GestureMode
```

**Function:** Specifies the recognition mode for combined gestures.

**Extensions:**

- [extend GestureMode <: Equatable\<GestureMode>](#extend-gesturemode--equatablegesturemode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Sequence

```cangjie
Sequence
```

**Function:** Sequential recognition. Gestures are recognized in the order they are registered until all gestures are successfully recognized. If any gesture fails, subsequent gestures will also fail. Only the last gesture in a sequential recognition group can respond to onActionEnd.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Parallel

```cangjie
Parallel
```

**Function:** Concurrent recognition. All registered gestures are recognized simultaneously until all gestures complete, without affecting each other.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Exclusive

```cangjie
Exclusive
```

**Function:** Mutually exclusive recognition. All registered gestures are recognized simultaneously. If any gesture is successfully recognized, the gesture recognition process ends.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Axis

```cangjie
public enum Axis
```

**Function:** Axis direction.

**Extensions:**

- [extend Axis <: Equatable\<Axis>](#extend-axis--equatableaxis)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vertical

```cangjie
Vertical
```

**Function:** Vertical direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Horizontal

```cangjie
Horizontal
```

**Function:** Horizontal direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum InteractionHand

```cangjie
public enum InteractionHand
```

**Function:** Enumerates how an input event is triggered.

**Extensions:**

- [extend InteractionHand <: Equatable\<InteractionHand>](#extend-interactionhand--equatableinteractionhand)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### None

```cangjie
None
```

**Function:** Unspecified.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Left

```cangjie
Left
```

**Function:** Left-hand interaction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Right

```cangjie
Right
```

**Function:** Right-hand interaction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## enum ResponseType

```cangjie
public enum ResponseType
```

**Function:** Response type.

**Extensions:**

- [extend ResponseType <: Equatable\<ResponseType>](#extend-responsetype--equatableresponsetype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RightClick

```cangjie
RightClick
```

**Function:** Triggers menu popup via right mouse click.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LongPress

```cangjie
LongPress
```

**Function:** Triggers menu popup via long press.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum CopyOptions

```cangjie
public enum CopyOptions
```

**Function:** Text copy mode for input.

**Extensions:**

- [extend CopyOptions <: Equatable\<CopyOptions>](#extend-copyoptions--equatablecopyoptions)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** Copying is not supported.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### InApp

```cangjie
InApp
```

**Function:** Supports in-app copying.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LocalDevice

```cangjie
LocalDevice
```

**Function:** Supports copying within the device.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TouchType

```cangjie
public enum TouchType
```

**Function:** Touch trigger method.

**Extensions:**

- [extend TouchType <: Equatable\<TouchType>](#extend-touchtype--equatabletouchtype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Down

```cangjie
Down
```

**Function:** Triggered when a finger presses down.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Up

```cangjie
Up
```

**Function:** Triggered when a finger lifts up.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Move

```cangjie
Move
```

**Function:** Triggered when a pressed finger moves on the screen.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Cancel

```cangjie
Cancel
```

**Function:** Triggered when a touch event is canceled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Unknown

```cangjie
Unknown
```

**Function:** Triggered for unknown touch operations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SideBarContainerType

```cangjie
public enum SideBarContainerType
```

**Function:** Enumeration for sidebar container styles.

**Extensions:**

- [extend SideBarContainerType <: Equatable\<SideBarContainerType>](#extend-sidebarcontainertype--equatablesidebarcontainertype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Embed

```cangjie
Embed
```

**Function:** The sidebar is embedded within the component and displayed alongside the content area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Overlay

```cangjie
Overlay
```

**Function:** The sidebar floats above the content area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Function:** Web dark mode follows the system settings.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SideBarPosition

```cangjie
public enum SideBarPosition
```

**Function:** Sets the display position of the sidebar.

**Extensions:**

- [extend SideBarPosition <: Equatable\<SideBarPosition>](#extend-sidebarposition--equatablesidebarposition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** The sidebar is positioned on the left side of the container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** The sidebar is positioned on the right side of the container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SourceType

```cangjie
public enum SourceType
```

**Function:** Event input device.

**Extensions:**

- [extend SourceType <: Equatable\<SourceType>](#extend-sourcetype--equatablesourcetype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Unknown

```cangjie
Unknown
```

**Function:** Unknown device.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Mouse

```cangjie
Mouse
```

**Function:** Mouse input.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TouchScreen

```cangjie
TouchScreen
```

**Function:** Touchscreen type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum MouseButton

```cangjie
public enum MouseButton
```

**Function:** Mouse buttons.

**Extensions:**

- [extend MouseButton <: Equatable\<MouseButton>](#extend-mousebutton--equatablemousebutton)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** No button pressed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** Left mouse button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** Right mouse button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Middle

```cangjie
Middle
```

**Function:** Middle mouse button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Back

```cangjie
Back
```

**Function:** Mouse back button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Forward

```cangjie
Forward
```

**Function:** Mouse forward button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum MouseAction

```cangjie
public enum MouseAction
```

**Description:** Mouse actions.

**Extensions:**

- [extend MouseAction <: Equatable\<MouseAction>](#extend-mouseaction--equatablemouseaction)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** No operation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Press

```cangjie
Press
```

**Description:** Mouse button pressed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Release

```cangjie
Release
```

**Description:** Mouse button released.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Move

```cangjie
Move
```

**Description:** Mouse movement.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Hover

```cangjie
Hover
```

**Description:** Mouse hover. **Note:** This enum value is invalid.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SliderStyle

```cangjie
public enum SliderStyle
```

**Description:** Display style of the slider and track in Slider.

**Extensions:**

- [extend SliderStyle <: Equatable\<SliderStyle>](#extend-sliderstyle--equatablesliderstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OutSet

```cangjie
OutSet
```

**Description:** Slider is inside the track.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### InSet

```cangjie
InSet
```

**Description:** Knob-in style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageInterpolation

```cangjie
public enum ImageInterpolation
```

**Description:** Image interpolation method.

**Extensions:**

- [extend ImageInterpolation <: Equatable\<ImageInterpolation>](#extend-imageinterpolation--equatableimageinterpolation)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** No interpolation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### High

```cangjie
High
```

**Description:** High-quality interpolation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Medium

```cangjie
Medium
```

**Description:** Medium-quality interpolation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Low

```cangjie
Low
```

**Description:** Low-quality interpolation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BarState

```cangjie
public enum BarState
```

**Description:** Display mode of the scrollbar.

**Extensions:**

- [extend BarState <: Equatable\<BarState>](#extend-barstate--equatablebarstate)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Off

```cangjie
Off
```

**Description:** Not displayed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Description:** Displayed on demand (shown when touched, disappears after 2 seconds).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### On

```cangjie
On
```

**Description:** Always displayed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Visibility

```cangjie
public enum Visibility
```

**Function:** Controls the display or hiding of the current component.

**Extensions:**

- [extend Visibility <: Equatable\<Visibility>](#extend-visibility--equatablevisibility)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Visible

```cangjie
Visible
```

**Function:** Display the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Hidden

```cangjie
Hidden
```

**Function:** Hide the component while still occupying space in the layout.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** Hide the component without occupying space in the layout.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum HitTestMode

```cangjie
public enum HitTestMode
```

**Function:** Sets the touch hit test mode of a component to control the hit and blocking policy of touch events.

**Extensions:**

- [extend HitTestMode <: Equatable\<HitTestMode>](#extend-hittestmode--equatablehittestmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Default

```cangjie
Default
```

**Function:** Default touch test mode. The node itself and its child nodes respond to the touch test, blocking the touch test of sibling nodes. It does not affect the touch test of ancestor nodes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Block

```cangjie
Block
```

**Function:** The node itself responds to the touch test and blocks the touch test of child nodes, sibling nodes, and ancestor nodes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Transparent

```cangjie
Transparent
```

**Function:** Both the node itself and its child nodes respond to the touch test and do not block the touch test of sibling nodes and ancestor nodes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### None

```cangjie
None
```

**Function:** The node itself does not respond to the touch test and does not block the touch test of child nodes, sibling nodes, and ancestor nodes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### BlockHierarchy

```cangjie
BlockHierarchy
```

**Function:** The node itself and its child nodes respond to the touch test, preventing all sibling nodes and parent nodes with lower priority from participating in the touch test.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### BlockDescendants

```cangjie
BlockDescendants
```

**Function:** The node itself does not respond to the touch test, and all its descendants (children, grandchildren, and more) also do not respond to the touch test. It does not affect the touch test of ancestor nodes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## enum HoverEffect

```cangjie
public enum HoverEffect
```

**Function:** Sets the hover effect of a component.

**Extensions:**

- [extend HoverEffect <: Equatable\<HoverEffect>](#extend-hovereffect--equatablehovereffect)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Auto

```cangjie
Auto
```

**Function:** Uses the system default hover effect of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Scale

```cangjie
Scale
```

**Function:** Zoom-in and zoom-out effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Highlight

```cangjie
Highlight
```

**Function:** Background fade-in and fade-out emphasis effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### None

```cangjie
None
```

**Function:** No effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## enum LineCapStyle

```cangjie
public enum LineCapStyle
```

**Function:** Line cap style.

**Extensions:**

- [extend LineCapStyle <: Equatable\<LineCapStyle>](#extend-linecapstyle--equatablelinecapstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Butt

```cangjie
Butt
```

**Function:** The line ends are squared off and do not extend beyond the endpoints.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Round

```cangjie
Round
```

**Function:** The line ends are rounded with a semicircle whose diameter equals the line width.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Square

```cangjie
Square
```

**Function:** The line ends are squared off and extended by half the line width.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ProgressType

```cangjie
public enum ProgressType
```

**Function:** Style type of the Progress component.

**Extensions:**

- [extend ProgressType <: Equatable\<ProgressType>](#extend-progresstype--equatableprogresstype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Linear

```cangjie
Linear
```

**Function:** Linear style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ring

```cangjie
Ring
```

**Function:** Ring style without scales, displaying a gradually filling circular ring effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Eclipse

```cangjie
Eclipse
```

**Function:** Circular style, displaying a progress effect similar to the phases of the moon, transitioning from a crescent to a full moon.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ScaleRing

```cangjie
ScaleRing
```

**Function:** Ring style with scales, displaying a progress effect similar to clock ticks.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Capsule

```cangjie
Capsule
```

**Function:** Capsule style, where the progress display effect at the rounded ends is the same as Eclipse, and the middle section follows the Linear style. Automatically adjusts to vertical display when height exceeds width.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageRenderMode

```cangjie
public enum ImageRenderMode
```

**Function:** Image rendering mode.

**Extensions:**

- [extend ImageRenderMode <: Equatable\<ImageRenderMode>](#extend-imagerendermode--equatableimagerendermode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Original

```cangjie
Original
```

**Function:** Renders the image as-is, including its colors.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Template

```cangjie
Template
```

**Function:** Renders the image as a template, ignoring its color information.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum NavigationType

```cangjie
public enum NavigationType
```

**Function:** Page navigation method.

**Extensions:**

- [extend NavigationType <: Equatable\<NavigationType>](#extend-navigationtype--equatablenavigationtype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Push

```cangjie
Push
```

**Function:** Navigates to a specified page within the application.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Replace

```cangjie
Replace
```

**Function:** Replaces the current page with another page within the application and destroys the replaced page.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Back

```cangjie
Back
```

**Function:** Returns to a specified page. No response if the specified page does not exist in the stack. Returns to the previous page when no target page is specified.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SwiperDisplayMode

```cangjie
public enum SwiperDisplayMode
```

**Function:** Enumeration for Swiper's size mode on the main axis.

**Extensions:**

- [extend SwiperDisplayMode <: Equatable\<SwiperDisplayMode>](#extend-swiperdisplaymode--equatableswiperdisplaymode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Stretch

```cangjie
Stretch
```

**Function:** The width of one swipe page equals the width of the Swiper component itself.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Curve

```cangjie
public enum Curve
```

**Function:** Animation curves.

**Extensions:**

- [extend Curve <: Equatable\<Curve>](#extend-curve--equatablecurve)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Linear

```cangjie
Linear
```

**Function:** Indicates an animation with constant speed from start to end.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ease

```cangjie
Ease
```

**Function:** Indicates an animation that starts slowly, accelerates, then slows down before ending (CubicBezier(0.25, 0.1, 0.25, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EaseIn

```cangjie
EaseIn
```

**Function:** Indicates an animation that starts slowly (CubicBezier(0.42, 0.0, 1.0, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EaseOut

```cangjie
EaseOut
```

**Function:** Indicates an animation that ends slowly (CubicBezier(0.0, 0.0, 0.58, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EaseInOut

```cangjie
EaseInOut
```

**Function:** Indicates an animation that starts and ends slowly (CubicBezier(0.42, 0.0, 0.58, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FastOutSlowIn

```cangjie
FastOutSlowIn
```

**Function:** Standard curve (cubic-bezier(0.4, 0.0, 0.2, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LinearOutSlowIn

```cangjie
LinearOutSlowIn
```

**Function:** Deceleration curve (cubic-bezier(0.0, 0.0, 0.2, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FastOutLinearIn

```cangjie
FastOutLinearIn
```

**Function:** Acceleration curve (cubic-bezier(0.4, 0.0, 1.0, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ExtremeDeceleration

```cangjie
ExtremeDeceleration
```

**Function:** Extreme deceleration curve (cubic-bezier(0.0, 0.0, 0.0, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Sharp

```cangjie
Sharp
```

**Function:** Sharp curve (CubicBezier(0.4, 0.0, 0.6, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Rhythm

```cangjie
Rhythm
```

**Function:** Rhythm curve (CubicBezier(0.7, 0.0, 0.2, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Smooth

```cangjie
Smooth
```

**Function:** Smooth curve (CubicBezier(0.4, 0.0, 0.2, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Friction

```cangjie
Friction
```

**Function:** Friction curve (CubicBezier(0.2, 0.0, 0.2, 1.0)).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum EdgeEffect

```cangjie
public enum EdgeEffect
```

**Function:** Edge scrolling effect.

**Extensions:**

- [extend EdgeEffect <: Equatable\<EdgeEffect>](#extend-edgeeffect--equatableedgeeffect)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Spring

```cangjie
Spring
```

**Function:** Elastic physics animation effect. When scrolling to the edge, it can continue scrolling for a distance based on initial velocity or touch events, then bounce back upon release.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fade

```cangjie
Fade
```

**Function:** Shadow effect. When scrolling to the edge, a circular arc-shaped shadow appears.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** No effect when scrolling to the edge.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Edge

```cangjie
public enum Edge
```

**Function:** Scrolling to container edges.

**Extensions:**

- [extend Edge <: Equatable\<Edge>](#extend-edge--equatableedge)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Top edge in the vertical direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Starting position in the horizontal direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bottom edge in the vertical direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Ending position in the horizontal direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Placement

```cangjie
public enum Placement
```

**Function:** Bubble prompt position setting.

**Extensions:**

- [extend Placement <: Equatable\<Placement>](#extend-placement--equatableplacement)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** Bubble prompt is positioned to the left of the component, aligned with the left center of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** Bubble prompt is positioned to the right of the component, aligned with the right center of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Bubble prompt is positioned above the component, aligned with the top center of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bubble prompt is positioned below the component, aligned with the bottom center of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopLeft

```cangjie
TopLeft
```

**Function:** Bubble prompt is positioned above the component, aligned with the left edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopRight

```cangjie
TopRight
```

**Function:** Bubble prompt is positioned above the component, aligned with the right edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomLeft

```cangjie
BottomLeft
```

**Function:** Bubble prompt is positioned below the component, aligned with the left edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomRight

```cangjie
BottomRight
```

**Function:** Bubble prompt is positioned below the component, aligned with the right edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LeftTop

```cangjie
LeftTop
```

**Function:** Bubble prompt is positioned to the left of the component, aligned with the top edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LeftBottom

```cangjie
LeftBottom
```

**Function:** Bubble prompt is positioned to the left of the component, aligned with the bottom edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RightTop

```cangjie
RightTop
```

**Function:** Bubble prompt is positioned to the right of the component, aligned with the top edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RightBottom

```cangjie
RightBottom
```

**Function:** Bubble prompt is positioned to the right of the component, aligned with the bottom edge of the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum LineJoinStyle

```cangjie
public enum LineJoinStyle
```

**Description:** Path segment joining style.

**Extensions:**

- [extend LineJoinStyle <: Equatable\<LineJoinStyle>](#extend-linejoinstyle--equatablelinejoinstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Miter

```cangjie
Miter
```

**Description:** Joins path segments with sharp corners.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Round

```cangjie
Round
```

**Description:** Joins path segments with rounded corners.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bevel

```cangjie
Bevel
```

**Description:** Joins path segments with beveled edges.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BarPosition

```cangjie
public enum BarPosition
```

**Description:** Sets the layout position of TabBar.

**Extensions:**

- [extend BarPosition <: Equatable\<BarPosition>](#extend-barposition--equatablebarposition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Description:** Positioned at the start.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Description:** Positioned at the end.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BarMode

```cangjie
public enum BarMode
```

**Description:** TabBar layout mode enumeration.

**Extensions:**

- [extend BarMode <: Equatable\<BarMode>](#extend-barmode--equatablebarmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fixed

```cangjie
Fixed
```

**Description:** All TabBars evenly divide the screen width, and TabBars are not scrollable.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Scrollable

```cangjie
Scrollable
```

**Description:** All TabBars are laid out according to their own dimensions, and TabBars are scrollable.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ShadowType

```cangjie
public enum ShadowType
```

**Description:** Shadow type.

**Extensions:**

- [extend ShadowType <: Equatable\<ShadowType>](#extend-shadowtype--equatableshadowtype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Color

```cangjie
Color
```

**Description:** Color.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Blur

```cangjie
Blur
```

**Description:** Blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextDecorationType

```cangjie
public enum TextDecorationType
```

**Description:** Text decoration line type enumeration.

**Extensions:**

- [extend TextDecorationType <: Equatable\<TextDecorationType>](#extend-textdecorationtype--equatabletextdecorationtype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** No text decoration line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Underline

```cangjie
Underline
```

**Description:** Underline below the text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Overline

```cangjie
Overline
```

**Description:** Overline above the text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LineThrough

```cangjie
LineThrough
```

**Description:** Line through the text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextAlign

```cangjie
public enum TextAlign
```

**Description:** Text alignment mode.

**Extensions:**

- [extend TextAlign <: Equatable\<TextAlign>](#extend-textalign--equatabletextalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Description:** Align text horizontally to the start.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Description:** Align text horizontally to the center.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Description:** Align text horizontally to the end.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextOverflow

```cangjie
public enum TextOverflow
```

**Description:** Display mode when text overflows.

**Extensions:**

- [extend TextOverflow <: Equatable\<TextOverflow>](#extend-textoverflow--equatabletextoverflow)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Clip

```cangjie
Clip
```

**Description:** Truncate text at the maximum line when it overflows.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ellipsis

```cangjie
Ellipsis
```

**Description:** Replace overflowing text with ellipsis when it exceeds the display area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** Truncate text at the maximum line when it overflows.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum WordBreak

```cangjie
public enum WordBreak
```

**Description:** Sets text line-breaking rules.

**Extensions:**

- [extend WordBreak <: Equatable\<WordBreak>](#extend-wordbreak--equatablewordbreak)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Description:** CJK (Chinese, Japanese, Korean) text can break between any two characters, while Non-CJK text (e.g., English) can only break at whitespace.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BreakAll

```cangjie
BreakAll
```

**Description:** For Non-CJK text, can break between any two characters. For CJK text, behaves the same as NORMAL.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BreakWord

```cangjie
BreakWord
```

**Description:** Same as BREAKALL for Non-CJK text, can break between any two characters. If a line has break points (e.g., whitespace), it prioritizes breaking at those points to ensure word integrity. If no break points exist in a line, it breaks between any two characters. For CJK text, behaves the same as NORMAL.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageRepeat

```cangjie
public enum ImageRepeat
```

**Description:** Image repetition mode.

**Extensions:**

- [extend ImageRepeat <: Equatable\<ImageRepeat>](#extend-imagerepeat--equatableimagerepeat)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NoRepeat

```cangjie
NoRepeat
```

**Description:** Do not repeat the image.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### X

```cangjie
X
```

**Description:** Repeat the image only on the horizontal axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Y

```cangjie
Y
```

**Description:** Repeat the image only on the vertical axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### XY

```cangjie
XY
```

**Description:** Repeat the image on both axes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageSize

```cangjie
public enum ImageSize
```

**Function:** Image display size settings.

**Extensions:**

- [extend ImageSize <: Equatable\<ImageSize>](#extend-imagesize--equatableimagesize)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Contain

```cangjie
Contain
```

**Function:** Scales the image while maintaining its aspect ratio to ensure it is fully displayed within the boundaries.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Cover

```cangjie
Cover
```

**Function:** Scales the image while maintaining its aspect ratio to ensure both sides are equal to or larger than the display boundaries.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Function:** Uses the default configuration in the Flex container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ShadowStyle

```cangjie
public enum ShadowStyle
```

**Function:** Shadow style settings.

**Extensions:**

- [extend ShadowStyle <: Equatable\<ShadowStyle>](#extend-shadowstyle--equatableshadowstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterDefaultXS

```cangjie
OuterDefaultXS
```

**Function:** Extra small shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterDefaultSM

```cangjie
OuterDefaultSM
```

**Function:** Small shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterDefaultMD

```cangjie
OuterDefaultMD
```

**Function:** Medium shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterDefaultLG

```cangjie
OuterDefaultLG
```

**Function:** Large shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterFloatingSM

```cangjie
OuterFloatingSM
```

**Function:** Small floating shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OuterFloatingMD

```cangjie
OuterFloatingMD
```

**Function:** Medium floating shadow.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextCase

```cangjie
public enum TextCase
```

**Function:** Text case formatting.

**Extensions:**

- [extend TextCase <: Equatable\<TextCase>](#extend-textcase--equatabletextcase)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Preserves the original text case.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LowerCase

```cangjie
LowerCase
```

**Function:** Converts text to all lowercase.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### UpperCase

```cangjie
UpperCase
```

**Function:** Converts text to all uppercase.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BorderStyle

```cangjie
public enum BorderStyle
```

**Function:** Border style settings, used to describe the style of all four borders of a component.

**Extensions:**

- [extend BorderStyle <: Equatable\<BorderStyle>](#extend-borderstyle--equatableborderstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Solid

```cangjie
Solid
```

**Function:** Displays as a solid line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Dashed

```cangjie
Dashed
```

**Function:** Displays as a series of short square dashes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Dotted

```cangjie
Dotted
```

**Function:** Displays as a series of dots, with the dot radius being half of the borderWidth.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageFit

```cangjie
public enum ImageFit
```

**Description:** Image display adaptation modes.

**Extensions:**

- [extend ImageFit <: Equatable\<ImageFit>](#extend-imagefit--equatableimagefit)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fill

```cangjie
Fill
```

**Description:** Scales the image without maintaining aspect ratio, stretching it to fill the entire display boundary.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Contain

```cangjie
Contain
```

**Description:** Scales the image while maintaining aspect ratio, ensuring the entire image is displayed within the boundaries.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Cover

```cangjie
Cover
```

**Description:** Scales the image while maintaining aspect ratio, ensuring both dimensions are equal to or larger than the display boundaries.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Description:** Default value. Preserves the original image proportions without scaling.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** Displays the image at its original dimensions without any scaling.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ScaleDown

```cangjie
ScaleDown
```

**Description:** Scales down the image proportionally but never scales up, maintaining aspect ratio.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Direction

```cangjie
public enum Direction
```

**Description:** Element layout direction.

**Extensions:**

- [extend Direction <: Equatable\<Direction>](#extend-direction--equatabledirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ltr

```cangjie
Ltr
```

**Description:** Elements are laid out from left to right.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Rtl

```cangjie
Rtl
```

**Description:** Elements are laid out from right to left.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Description:** Uses the default layout direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ScrollDirection

```cangjie
public enum ScrollDirection
```

**Description:** Scroll direction enumeration.

**Extensions:**

- [extend ScrollDirection <: Equatable\<ScrollDirection>](#extend-scrolldirection--equatablescrolldirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vertical

```cangjie
Vertical
```

**Description:** Supports vertical scrolling only.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Horizontal

```cangjie
Horizontal
```

**Description:** Supports horizontal scrolling only.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** Scrolling is not supported.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## enum ScrollBarDirection

```cangjie
public enum ScrollBarDirection
```

**Description:** Sets the scrollbar direction.

**Extensions:**

- [extend ScrollBarDirection <: Equatable\<ScrollBarDirection>](#extend-scrollbardirection--equatablescrollbardirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Vertical

```cangjie
Vertical
```

**Description:** Sets the scrollbar direction to vertical.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Horizontal

```cangjie
Horizontal
```

**Description:** Sets the scrollbar direction to horizontal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SliderChangeMode

```cangjie
public enum SliderChangeMode
```

**Function:** State values triggered when the Slider is dragged or clicked.

**Extensions:**

- [extend SliderChangeMode <: Equatable\<SliderChangeMode>](#extend-sliderchangemode--equatablesliderchangemode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Begin

```cangjie
Begin
```

**Function:** Mouse contact or pressing down on the slider.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Moving

```cangjie
Moving
```

**Function:** During the process of dragging the slider.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Gesture/mouse leaves the slider.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Click

```cangjie
Click
```

**Function:** Clicking the slider track to move the slider position.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum IndexerAlign

```cangjie
public enum IndexerAlign
```

**Function:** Indexer alignment mode.

**Extensions:**

- [extend IndexerAlign <: Equatable\<IndexerAlign>](#extend-indexeralign--equatableindexeralign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** Left alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** Right alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum InputType

```cangjie
public enum InputType
```

**Function:** Represents the type of input box.

**Extensions:**

- [extend InputType <: Equatable\<InputType>](#extend-inputtype--equatableinputtype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Represents basic input mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Number

```cangjie
Number
```

**Function:** Represents numeric-only input mode, allowing only characters that represent numbers.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Email

```cangjie
Email
```

**Function:** Email address input mode, allowing only characters supported by standard email formats.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Password

```cangjie
Password
```

**Function:** Represents password input mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**Function:** Represents phone number input mode. Supports input of digits, spaces, +, -, *, #, (, ), with no length limit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum EnterKeyType

```cangjie
public enum EnterKeyType
```

**Function:** Represents the type of keyboard action button.

**Extensions:**

- [extend EnterKeyType <: Equatable\<EnterKeyType>](#extend-enterkeytype--equatableenterkeytype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Go

```cangjie
Go
```

**Function:** Displays as a "Go" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Search

```cangjie
Search
```

**Function:** Displays as a "Search" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Send

```cangjie
Send
```

**Function:** c

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Next

```cangjie
Next
```

**Function:** Displays as a "Next" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Done

```cangjie
Done
```

**Function:** Displays as a "Done" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Previous

```cangjie
Previous
```

**Function:** Displays as a "Previous" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NewLine

```cangjie
NewLine
```

**Function:** Displays as a "New Line" style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FlexDirection

```cangjie
public enum FlexDirection
```

**Function:** Flex container direction.

**Extensions:**

- [extend FlexDirection <: Equatable\<FlexDirection>](#extend-flexdirection--equatableflexdirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Row

```cangjie
Row
```

**Function:** Sets the main axis to follow the row direction as the layout mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Column

```cangjie
Column
```

**Function:** Sets the main axis to follow the column direction as the layout mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RowReverse

```cangjie
RowReverse
```

**Function:** Layout in the opposite direction of Row.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ColumnReverse

```cangjie
ColumnReverse
```

**Function:** Layout in the opposite direction of Column.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FlexWrap

```cangjie
public enum FlexWrap
```

**Function:** Description of FlexWrap enum.

**Extensions:**

- [extend FlexWrap <: Equatable\<FlexWrap>](#extend-flexwrap--equatableflexwrap)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NoWrap

```cangjie
NoWrap
```

**Function:** Single-row/column layout for Flex container elements, with child elements constrained within the container as much as possible. When child elements have minimum size constraints, the Flex container will not forcibly compress them.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Wrap

```cangjie
Wrap
```

**Function:** Multi-row/column layout for Flex container elements, allowing child elements to exceed the container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### WrapReverse

```cangjie
WrapReverse
```

**Function:** Layout in the opposite direction of Wrap.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FlexAlign

```cangjie
public enum FlexAlign
```

**Function:** Flex container alignment method.

**Extensions:**

- [extend FlexAlign <: Equatable\<FlexAlign>](#extend-flexalign--equatableflexalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Aligns elements to the start of the main axis. The first element aligns with the start of the row, and other elements align with the previous one.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Aligns elements to the center of the main axis. The distance from the first element to the start of the row equals the distance from the last element to the end of the row.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Aligns elements to the end of the main axis. The last element aligns with the end of the row, and other elements align with the next one.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpaceBetween

```cangjie
SpaceBetween
```

**Function:** Evenly distributes flex elements along the main axis, with equal spacing between adjacent elements. The first element aligns with the start of the row, and the last element aligns with the end of the row.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpaceAround

```cangjie
SpaceAround
```

**Function:** Evenly distributes flex elements along the main axis, with equal spacing between adjacent elements. The distance from the first element to the start of the row and from the last element to the end of the row is half the spacing between adjacent elements.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SpaceEvenly

```cangjie
SpaceEvenly
```

**Function:** Evenly distributes flex elements along the main axis, with equal spacing between adjacent elements. The distance from the first element to the start of the row and from the last element to the end of the row equals the spacing between adjacent elements.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ItemAlign

```cangjie
public enum ItemAlign
```

**Function:** Element alignment method.

**Extensions:**

- [extend ItemAlign <: Equatable\<ItemAlign>](#extend-itemalign--equatableitemalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Auto

```cangjie
Auto
```

**Function:** Uses the default configuration in the Flex container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Aligns elements to the start of the cross axis in the Flex container.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Centers ListItem along the cross axis in the List.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Aligns ListItem to the end of the cross axis in the List.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Stretch

```cangjie
Stretch
```

**Function:** Stretches elements to fill the cross axis in the Flex container. When the container is Flex and Wrap is set to FlexWrap.Wrap or FlexWrap.WrapReverse, elements stretch to match the longest element in the current row/column. Otherwise, elements stretch to the container size regardless of their set dimensions.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Baseline

```cangjie
Baseline
```

**Function:** Aligns the bottom edge of an image with the text baseline.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ToggleType

```cangjie
public enum ToggleType
```

**Function:** Toggle component types.

**Extensions:**

- [extend ToggleType <: Equatable\<ToggleType>](#extend-toggletype--equatabletoggletype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Checkbox

```cangjie
Checkbox
```

**Function:** Provides radio button style.
The default Checkbox style is circular.
Default margin values for common properties: top 14.px, right 14.px, bottom 14.px, left 14.px.
Default dimensions: width 20.vp, height 20.vp.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Switch

```cangjie
Switch
```

**Function:** Provides toggle switch style.
Default margin values for common properties: top 6.px, right 14.px, bottom 6.px, left 14.px.
Default dimensions: width 36.vp, height 20.vp.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Button

```cangjie
Button
```

**Function:** Provides state button style. If child components have text settings, the corresponding text content will be displayed inside the button.
Initial dimensions: height 28.vp, width has no initial value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FontStyle

```cangjie
public enum FontStyle
```

**Function:** Font styles.

**Extensions:**

- [extend FontStyle <: Equatable\<FontStyle>](#extend-fontstyle--equatablefontstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Standard font style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Italic

```cangjie
Italic
```

**Function:** Italic font style.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Alignment

```cangjie
public enum Alignment
```

**Function:** Alignment methods.

**Extensions:**

- [extend Alignment <: Equatable\<Alignment>](#extend-alignment--equatablealignment)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopStart

```cangjie
TopStart
```

**Function:** Top start alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Top horizontal center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopEnd

```cangjie
TopEnd
```

**Function:** Top end alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Start alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Horizontal and vertical center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** End alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomStart

```cangjie
BottomStart
```

**Function:** Bottom start alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bottom horizontal center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomEnd

```cangjie
BottomEnd
```

**Function:** Bottom end alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum HorizontalAlign

```cangjie
public enum HorizontalAlign
```

**Function:** Horizontal alignment methods.

**Extensions:**

- [extend HorizontalAlign <: Equatable\<HorizontalAlign>](#extend-horizontalalign--equatablehorizontalalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Aligns to the start according to language direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Center alignment. Uses default alignment mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Aligns to the end according to language direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum VerticalAlign

```cangjie
public enum VerticalAlign
```

**Function:** Vertical alignment method.

**Extensions:**

- [extend VerticalAlign <: Equatable\<VerticalAlign>](#extend-verticalalign--equatableverticalalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Top alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Center alignment (default alignment method).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bottom alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FontWeight

```cangjie
public enum FontWeight
```

**Function:** Sets the font weight of text. Setting too large may result in truncation with different fonts.

**Extensions:**

- [extend FontWeight <: Equatable\<FontWeight>](#extend-fontweight--equatablefontweight)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Normal font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bold

```cangjie
Bold
```

**Function:** Bold font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bolder

```cangjie
Bolder
```

**Function:** Very bold font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Lighter

```cangjie
Lighter
```

**Function:** Light font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Medium

```cangjie
Medium
```

**Function:** Medium font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Regular

```cangjie
Regular
```

**Function:** Slightly bold font weight.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W100

```cangjie
W100
```

**Function:** 100 (lightest).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W200

```cangjie
W200
```

**Function:** 200.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W300

```cangjie
W300
```

**Function:** 300.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W400

```cangjie
W400
```

**Function:** 400 (normal).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W500

```cangjie
W500
```

**Function:** 500.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W600

```cangjie
W600
```

**Function:** 600.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W700

```cangjie
W700
```

**Function:** 700.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W800

```cangjie
W800
```

**Function:** 800.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### W900

```cangjie
W900
```

**Function:** 900 (boldest).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ListItemAlign

```cangjie
public enum ListItemAlign
```

**Function:** Alignment method of ListItem along the cross axis in a List.

**Extensions:**

- [extend ListItemAlign <: Equatable\<ListItemAlign>](#extend-listitemalign--equatablelistitemalign)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Aligns ListItem to the start of the cross axis in a List.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Aligns ListItem to the center of the cross axis in a List.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Aligns ListItem to the end of the cross axis in a List.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum StickyStyle

```cangjie
public enum StickyStyle
```

**Function:** Sets whether the header and footer in ListItemGroup should stick to the top or bottom.

**Extensions:**

- [extend StickyStyle <: Equatable\<StickyStyle>](#extend-stickystyle--equatablestickystyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** Sets the ListItemGroup's header not to stick to the top and footer not to stick to the bottom.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Header

```cangjie
Header
```

**Function:** Sets the ListItemGroup's header to stick to the top.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Footer

```cangjie
Footer
```

**Function:** Sets the ListItemGroup's footer to stick to the bottom.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum RichEditorSpanType

```cangjie
public enum RichEditorSpanType
```

**Function:** Represents the type information of a Span.

**Extensions:**

- [extend RichEditorSpanType <: Equatable\<RichEditorSpanType>](#extend-richeditorspantype--equatablericheditorspantype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Text

```cangjie
Text
```

**Function:** Indicates that the Span is of text type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Image

```cangjie
Image
```

**Function:** Indicates that the Span is of image type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Mixed

```cangjie
Mixed
```

**Function:** Indicates that the Span is of mixed text and image type.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ImageSpanAlignment

```cangjie
public enum ImageSpanAlignment
```

**Function:** The alignment of an image relative to the line height.

**Extensions:**

- [extend ImageSpanAlignment <: Equatable\<ImageSpanAlignment>](#extend-imagespanalignment--equatableimagespanalignment)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Aligns the top edge of the image with the top edge of the line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Aligns the center of the image with the center of the line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Aligns the bottom edge of the image with the bottom edge of the line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Baseline

```cangjie
Baseline
```

**Function:** Aligns the bottom edge of the image with the text baseline.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum RichEditorDeleteDirection

```cangjie
public enum RichEditorDeleteDirection
```

**Function:** Represents the direction of a delete operation.

**Extensions:**

- [extend RichEditorDeleteDirection <: Equatable\<RichEditorDeleteDirection>](#extend-richeditordeletedirection--equatablericheditordeletedirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Backward

```cangjie
Backward
```

**Function:** Represents backward deletion.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Forward

```cangjie
Forward
```

**Function:** Represents forward deletion.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum MixedMode

```cangjie
public enum MixedMode
```

**Function:** Sets the security loading mode for mixed content.

**Extensions:**

- [extend MixedMode <: Equatable\<MixedMode>](#extend-mixedmode--equatablemixedmode)

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### All

```cangjie
All
```

**Function:** Permissive mode: Allows loading both HTTP and HTTPS mixed content. All insecure content can be loaded.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### Compatible

```cangjie
Compatible
```

**Function:** Compatibility mode: Mixed content compatibility mode where some insecure content may be loaded.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### None

```cangjie
None
```

**Function:** Strict mode: Disallows loading HTTP and HTTPS mixed content. Secure origins are not allowed to load content from insecure origins.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

## enum PlayMode

```cangjie
public enum PlayMode
```

**Function:** Sets the animation playback direction.

**Extensions:**

- [extend PlayMode <: Equatable\<PlayMode>](#extend-playmode--equatableplaymode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Animation plays forward.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Reverse

```cangjie
Reverse
```

**Function:** Animation plays in reverse.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Alternate

```cangjie
Alternate
```

**Function:** Animation plays forward on odd iterations (1, 3, 7...) and in reverse on even iterations (2, 4, 6...).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### AlternateReverse

```cangjie
AlternateReverse
```

**Function:** Animation plays in reverse on odd iterations (1, 3, 7...) and forward on even iterations (2, 4, 6...).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum GradientDirection

```cangjie
public enum GradientDirection
```

**Function:** Gradient direction.

**Extensions:**

- [extend GradientDirection <: Equatable\<GradientDirection>](#extend-gradientdirection--equatablegradientdirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** From right to left.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** From bottom to top.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** From left to right.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** From top to bottom.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LeftTop

```cangjie
LeftTop
```

**Function:** Top-left.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LeftBottom

```cangjie
LeftBottom
```

**Function:** Bottom-left.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RightTop

```cangjie
RightTop
```

**Function:** Top-right.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RightBottom

```cangjie
RightBottom
```

**Function:** Bottom-right.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Function:** None.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum RenderFit

```cangjie
public enum RenderFit
```

**Function:** Component content fill style.

**Extensions:**

- [extend RenderFit <: Equatable\<RenderFit>](#extend-renderfit--equatablerenderfit)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Maintains the content size at the animation's end state and keeps the content center-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Maintains the content size at the animation's end state and keeps the content top-center-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Maintains the content size at the animation's end state and keeps the content bottom-center-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Function:** Maintains the content size at the animation's end state and keeps the content left-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Function:** Maintains the content size at the animation's end state and keeps the content right-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopLeft

```cangjie
TopLeft
```

**Function:** Maintains the content size at the animation's end state and keeps the content top-left-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopRight

```cangjie
TopRight
```

**Function:** Maintains the content size at the animation's end state and keeps the content top-right-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomLeft

```cangjie
BottomLeft
```

**Function:** Maintains the content size at the animation's end state and keeps the content bottom-left-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomRight

```cangjie
BottomRight
```

**Function:** Maintains the content size at the animation's end state and keeps the content bottom-right-aligned with the component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeFill

```cangjie
ResizeFill
```

**Function:** Ignores the aspect ratio of the content at the animation's end state and scales the content to fit the component size.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeContain

```cangjie
ResizeContain
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it fits entirely within the component, keeping it center-aligned.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeContainTopLeft

```cangjie
ResizeContainTopLeft
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it fits entirely within the component. If there is extra width, the content is left-aligned; if there is extra height, the content is top-aligned.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeContainBottomRight

```cangjie
ResizeContainBottomRight
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it fits entirely within the component. If there is extra width, the content is right-aligned; if there is extra height, the content is bottom-aligned.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeCover

```cangjie
ResizeCover
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it covers the component entirely, keeping it center-aligned and showing the middle portion of the content.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeCoverTopLeft

```cangjie
ResizeCoverTopLeft
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it fits entirely within the component. If there is extra width, the content is left-aligned; if there is extra height, the content is top-aligned.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ResizeCoverBottomRight

```cangjie
ResizeCoverBottomRight
```

**Function:** Scales the content at the animation's end state while maintaining its aspect ratio to ensure it fits entirely within the component. If there is extra width, the content is right-aligned; if there is extra height, the content is bottom-aligned.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum DialogAlignment

```cangjie
public enum DialogAlignment
```

**Description:** Vertical alignment method for dialogs.

**Extensions:**

- [extend DialogAlignment <: Equatable\<DialogAlignment>](#extend-dialogalignment--equatabledialogalignment)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Description:** Align to the top vertically.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Description:** Center alignment vertically.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Description:** Horizontal center alignment at the bottom.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Description:** Default alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopStart

```cangjie
TopStart
```

**Description:** Align to the top-left corner.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TopEnd

```cangjie
TopEnd
```

**Description:** Align to the top-right corner.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### CenterStart

```cangjie
CenterStart
```

**Description:** Left-center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### CenterEnd

```cangjie
CenterEnd
```

**Description:** Right-center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomStart

```cangjie
BottomStart
```

**Description:** Bottom starting edge.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BottomEnd

```cangjie
BottomEnd
```

**Description:** Bottom ending edge.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BarrierDirection

```cangjie
public enum BarrierDirection
```

**Description:** Defines the direction of barrier lines.

**Extensions:**

- [extend BarrierDirection <: Equatable\<BarrierDirection>](#extend-barrierdirection--equatablebarrierdirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Left

```cangjie
Left
```

**Description:** The barrier is positioned at the leftmost of all its referencedId components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Right

```cangjie
Right
```

**Description:** The barrier is positioned at the rightmost of all its referencedId components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Description:** The barrier is positioned at the topmost of all its referencedId components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Description:** The barrier will be positioned at the bottom of all referenced components.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SafeAreaType

```cangjie
public enum SafeAreaType
```

**Description:** Enumeration type for extended safe areas.

**Extensions:**

- [extend SafeAreaType <: Equatable\<SafeAreaType>](#extend-safeareatype--equatablesafeareatype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### System

```cangjie
System
```

**Description:** Default system non-safe area, including status bar and navigation bar.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Cutout

```cangjie
Cutout
```

**Description:** Device's non-safe area, such as notch screens or punch-hole screens.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Keyboard

```cangjie
Keyboard
```

**Description:** Soft keyboard area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum SafeAreaEdge

```cangjie
public enum SafeAreaEdge
```

**Function:** Extends the direction of the safe area.

**Extensions:**

- [extend SafeAreaEdge <: Equatable\<SafeAreaEdge>](#extend-safeareaedge--equatablesafeareaedge)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Top

```cangjie
Top
```

**Function:** Top area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Bottom

```cangjie
Bottom
```

**Function:** Bottom area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Front area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Rear area.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ColoringStrategy

```cangjie
public enum ColoringStrategy
```

**Function:** Smart color selection enum type.

**Extensions:**

- [extend ColoringStrategy <: Equatable\<ColoringStrategy>](#extend-coloringstrategy--equatablecoloringstrategy)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Invert

```cangjie
Invert
```

**Function:** Sets the foreground color to the inverse of the control's background color. This enum can only be set in foregroundColor.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum NestedScrollMode

```cangjie
public enum NestedScrollMode
```

**Function:** Nested scrolling options when a scrollable component scrolls to the end.

**Extensions:**

- [extend NestedScrollMode <: Equatable\<NestedScrollMode>](#extend-nestedscrollmode--equatablenestedscrollmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SelfOnly

```cangjie
SelfOnly
```

**Function:** Only scrolls itself without interacting with the parent component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SelfFirst

```cangjie
SelfFirst
```

**Function:** Scrolls itself first. After reaching its edge, the parent component scrolls. If the parent component has an edge effect, it triggers the edge effect; otherwise, the child component triggers the edge effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ParentFirst

```cangjie
ParentFirst
```

**Function:** The parent component scrolls first. After reaching its edge, the child component scrolls. If the child component has an edge effect, it triggers the edge effect; otherwise, the parent component triggers the edge effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Parallel

```cangjie
Parallel
```

**Function:** Both the child and parent components scroll simultaneously. After both reach their edges, if the child component has an edge effect, it triggers the edge effect; otherwise, the parent component triggers the edge effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ThemeColorMode

```cangjie
public enum ThemeColorMode
```

**Function:** Theme color mode.

**Extensions:**

- [extend ThemeColorMode <: Equatable\<ThemeColorMode>](#extend-themecolormode--equatablethemecolormode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### System

```cangjie
System
```

**Function:** Follows the system's light/dark mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Light

```cangjie
Light
```

**Function:** Uses light mode exclusively.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Dark

```cangjie
Dark
```

**Function:** Uses dark mode exclusively.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum AdaptiveColor

```cangjie
public enum AdaptiveColor
```

**Function:** Color sampling mode.

**Extensions:**

- [extend AdaptiveColor <: Equatable\<AdaptiveColor>](#extend-adaptivecolor--equatableadaptivecolor)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Function:** Disables color sampling blur. Uses the default color as the mask color.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Average

```cangjie
Average
```

**Function:** Enables color sampling blur. Uses the average color of the sampled area as the mask color.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ControlSize

```cangjie
public enum ControlSize
```

**Function:** Control size.

**Extensions:**

- [extend ControlSize <: Equatable\<ControlSize>](#extend-controlsize--equatablecontrolsize)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Small

```cangjie
Small
```

**Function:** Small size.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Normal size.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum OptionWidthMode

```cangjie
public enum OptionWidthMode
```

**Function:** Dropdown menu width setting.

**Extensions:**

- [extend OptionWidthMode <: Equatable\<OptionWidthMode>](#extend-optionwidthmode--equatableoptionwidthmode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FitContent

```cangjie
FitContent
```

**Function:** When set, the dropdown menu width displays by default in 2-grid layout.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FitTrigger

```cangjie
FitTrigger
```

**Function:** Sets the dropdown menu to inherit the width of the dropdown button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ArrowPosition

```cangjie
public enum ArrowPosition
```

**Function:** Alignment between dropdown menu item text and arrow.

**Extensions:**

- [extend ArrowPosition <: Equatable\<ArrowPosition>](#extend-arrowposition--equatablearrowposition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Text first, arrow follows.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Arrow first, text follows.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum MenuAlignType

```cangjie
public enum MenuAlignType
```

**Function:** Menu alignment type.

**Extensions:**

- [extend MenuAlignType <: Equatable\<MenuAlignType>](#extend-menualigntype--equatablemenualigntype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Aligns to the start according to language direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Center alignment.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Aligns to the end according to language direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum WebDarkMode

```cangjie
public enum WebDarkMode
```

**Description:** Web dark mode, disabled by default.

**Extensions:**

- [extend WebDarkMode <: Equatable\<WebDarkMode>](#extend-webdarkmode--equatablewebdarkmode)

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### Off

```cangjie
Off
```

**Description:** Web dark mode is disabled.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### On

```cangjie
On
```

**Description:** Web dark mode is enabled.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

### Auto

```cangjie
Auto
```

**Description:** Web dark mode follows system settings.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

## enum SourceTool

```cangjie
public enum SourceTool
```

**Description:** Event input source.

**Extensions:**

- [extend SourceTool <: Equatable\<SourceTool>](#extend-sourcetool--equatablesourcetool)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Unknown

```cangjie
Unknown
```

**Description:** Unknown input source.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Finger

```cangjie
Finger
```

**Description:** Finger input.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Pen

```cangjie
Pen
```

**Description:** Stylus input.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Mouse

```cangjie
Mouse
```

**Description:** Mouse input.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Touchpad

```cangjie
Touchpad
```

**Description:** Touchpad input. Single-finger input on touchpad is treated as mouse input operation.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Joystick

```cangjie
Joystick
```

**Description:** Joystick input.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum Repetition

```cangjie
public enum Repetition
```

**Description:** Sets the image repetition method.

**Extensions:**

- [extend Repetition <: Equatable\<Repetition>](#extend-repetition--equatablerepetition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Repeat

```cangjie
Repeat
```

**Description:** Repeats the image along both x-axis and y-axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RepeatX

```cangjie
RepeatX
```

**Description:** Repeats the image along the x-axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RepeatY

```cangjie
RepeatY
```

**Description:** Repeats the image along the y-axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NoRepeat

```cangjie
NoRepeat
```

**Description:** Does not repeat the image.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Clamp

```cangjie
Clamp
```

**Description:** Uses edge colors for drawing when exceeding original boundaries.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Mirror

```cangjie
Mirror
```

**Description:** Repeats and flips the image along both x-axis and y-axis.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ScrollSource

```cangjie
public enum ScrollSource
```

**Description:** Source of scroll operations.

**Extensions:**

- [extend ScrollSource <: Equatable\<ScrollSource>](#extend-scrollsource--equatablescrollsource)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Drag

```cangjie
Drag
```

**Description:** Drag event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Fling

```cangjie
Fling
```

**Description:** Inertial scrolling after drag ends.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EdgeEffect

```cangjie
EdgeEffect
```

**Description:** Edge scrolling effect of EdgeEffect.Spring.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### OtherUserInput

```cangjie
OtherUserInput
```

**Description:** Other user inputs besides drag, such as mouse wheel, keyboard events, etc.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ScrollBar

```cangjie
ScrollBar
```

**Description:** Scrollbar drag event.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ScrollBarFling

```cangjie
ScrollBarFling
```

**Description:** Velocity-based inertial scrolling after scrollbar drag ends.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Scroller

```cangjie
Scroller
```

**Description:** Scroller methods without animations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ScrollerAnimation

```cangjie
ScrollerAnimation
```

**Description:** Scroller methods with animations.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ContentType

```cangjie
public enum ContentType
```

**Function:** Auto-fill content types.

**Extensions:**

- [extend ContentType <: Equatable\<ContentType>](#extend-contenttype--equatablecontenttype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### UserName

```cangjie
UserName
```

**Function:** [Username] Supports automatic saving and filling of usernames when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Password

```cangjie
Password
```

**Function:** [Password] Supports automatic saving and filling of passwords when password vault is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NewPassword

```cangjie
NewPassword
```

**Function:** [New Password] Supports automatic generation of new passwords when password vault is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FullStreetAddress

```cangjie
FullStreetAddress
```

**Function:** [Full Street Address] Supports automatic saving and filling of detailed addresses when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### HouseNumber

```cangjie
HouseNumber
```

**Function:** [House Number] Supports automatic saving and filling of house numbers when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### DistrictAddress

```cangjie
DistrictAddress
```

**Function:** [District/County] Supports automatic saving and filling of districts/counties when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### CityAddress

```cangjie
CityAddress
```

**Function:** [City] Supports automatic saving and filling of cities when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ProvinceAddress

```cangjie
ProvinceAddress
```

**Function:** [Province] Supports automatic saving and filling of provinces when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### CountryAddress

```cangjie
CountryAddress
```

**Function:** [Country] Supports automatic saving and filling of countries when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PersonFullName

```cangjie
PersonFullName
```

**Function:** [Full Name] Supports automatic saving and filling of full names when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PersonLastName

```cangjie
PersonLastName
```

**Function:** [Last Name] Supports automatic saving and filling of last names when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PersonFirstName

```cangjie
PersonFirstName
```

**Function:** [First Name] Supports automatic saving and filling of first names when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**Function:** [Phone Number] Supports automatic saving and filling of phone numbers when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PhoneCountryCode

```cangjie
PhoneCountryCode
```

**Function:** [Country Code] Supports automatic saving and filling of country codes when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FullPhoneNumber

```cangjie
FullPhoneNumber
```

**Function:** [Phone Number with Country Code] Supports automatic saving and filling of phone numbers including country codes when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EmailAddress

```cangjie
EmailAddress
```

**Function:** [Email Address] Supports automatic saving and filling of email addresses when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BankCardNumber

```cangjie
BankCardNumber
```

**Function:** [Bank Card Number] Supports automatic saving and filling of bank card numbers when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### IdCardNumber

```cangjie
IdCardNumber
```

**Function:** [ID Card Number] Supports automatic saving and filling of ID card numbers when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Nickname

```cangjie
Nickname
```

**Function:** [Nickname] Supports automatic saving and filling of nicknames when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### DetailInfoWithoutStreet

```cangjie
DetailInfoWithoutStreet
```

**Function:** [Address Without Street] Supports automatic saving and filling of addresses without street information when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### FormatAddress

```cangjie
FormatAddress
```

**Function:** [Standardized Address] Supports automatic saving and filling of standardized addresses when contextual auto-fill is enabled.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum MenuPolicy

```cangjie
public enum MenuPolicy
```

**Function:** Menu display policy.

**Extensions:**

- [extend MenuPolicy <: Equatable\<MenuPolicy>](#extend-menupolicy--equatablemenupolicy)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Function:** Determines whether to show the menu based on the default underlying logic.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Hide

```cangjie
Hide
```

**Function:** Always hides the menu.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Show

```cangjie
Show
```

**Function:** Always shows the menu.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextDecorationStyle

```cangjie
public enum TextDecorationStyle
```

**Description:** Sets the style of text decoration lines.

**Extensions:**

- [extend TextDecorationStyle <: Equatable\<TextDecorationStyle>](#extend-textdecorationstyle--equatabletextdecorationstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Solid

```cangjie
Solid
```

**Description:** Single solid line (default value).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Double

```cangjie
Double
```

**Description:** Double solid lines.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Dotted

```cangjie
Dotted
```

**Description:** Dotted line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Dashed

```cangjie
Dashed
```

**Description:** Dashed line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Wavy

```cangjie
Wavy
```

**Description:** Wavy line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum LineBreakStrategy

```cangjie
public enum LineBreakStrategy
```

**Description:** Text line breaking rules.

**Extensions:**

- [extend LineBreakStrategy <: Equatable\<LineBreakStrategy>](#extend-linebreakstrategy--equatablelinebreakstrategy)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Greedy

```cangjie
Greedy
```

**Description:** Displays as many characters as possible on each line before breaking to the next line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### HighQuality

```cangjie
HighQuality
```

**Description:** Based on BALANCED, fills lines as much as possible, with lower weight on the last line, which may result in more whitespace on the last line.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Balanced

```cangjie
Balanced
```

**Description:** Ensures that each line in a paragraph has the same width as much as possible without breaking words.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextContentStyle

```cangjie
public enum TextContentStyle
```

**Description:** Polymorphic styles for text boxes.

**Extensions:**

- [extend TextContentStyle <: Equatable\<TextContentStyle>](#extend-textcontentstyle--equatabletextcontentstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Description:** Default style. The cursor width is 1.5vp, and the cursor height is related to the text selection background height and font size.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Inline

```cangjie
Inline
```

**Description:** Inline input style. The text selection background height matches the input box height.
Inline input is used in scenarios with clear distinctions between edit and non-edit states, such as renaming in a file list view.
The showError property is not supported.
Text dragging is not supported in inline mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum CheckBoxShape

```cangjie
public enum CheckBoxShape
```

**Description:** Checkbox shape types.

**Extensions:**

- [extend CheckBoxShape <: Equatable\<CheckBoxShape>](#extend-checkboxshape--equatablecheckboxshape)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Circle

```cangjie
Circle
```

**Description:** Circular shape.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### RoundedSquare

```cangjie
RoundedSquare
```

**Description:** Rounded square shape.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextHeightAdaptivePolicy

```cangjie
public enum TextHeightAdaptivePolicy
```

**Function:** Sets the text height adaptation method.

**Extensions:**

- [extend TextHeightAdaptivePolicy <: Equatable\<TextHeightAdaptivePolicy>](#extend-textheightadaptivepolicy--equatabletextheightadaptivepolicy)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### MaxLinesFirst

```cangjie
MaxLinesFirst
```

**Function:** Sets the text height adaptation method to prioritize MaxLines.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### MinFontSizeFirst

```cangjie
MinFontSizeFirst
```

**Function:** Sets the text height adaptation method to prioritize font size reduction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### LayoutConstraintFirst

```cangjie
LayoutConstraintFirst
```

**Function:** Sets the text height adaptation method to prioritize layout constraints (height).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum ArrowPointPosition

```cangjie
public enum ArrowPointPosition
```

**Function:** Arrow pointing position.

**Extensions:**

- [extend ArrowPointPosition <: Equatable\<ArrowPointPosition>](#extend-arrowpointposition--equatablearrowpointposition)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Start

```cangjie
Start
```

**Function:** Horizontal direction: located at the far left of the parent component; vertical direction: located at the top of the parent component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Center

```cangjie
Center
```

**Function:** Located at the center of the parent component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### End

```cangjie
End
```

**Function:** Horizontal direction: located at the far right of the parent component; vertical direction: located at the bottom of the parent component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TitleHeight

```cangjie
public enum TitleHeight
```

**Function:** Sets the title bar height.

**Extensions:**

- [extend TitleHeight <: Equatable\<TitleHeight>](#extend-titleheight--equatabletitleheight)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### MainOnly

```cangjie
MainOnly
```

**Function:** Recommended height (56vp) for the title bar when only the main title is present.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### MainWithSub

```cangjie
MainWithSub
```

**Function:** Recommended height (82vp) for the title bar when both the main and sub titles are present.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum DialogButtonStyle

```cangjie
public enum DialogButtonStyle
```

**Function:** Dialog button style.

**Extensions:**

- [extend DialogButtonStyle <: Equatable\<DialogButtonStyle>](#extend-dialogbuttonstyle--equatabledialogbuttonstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Function:** White background with blue text (dark theme: white background = black background).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Highlight

```cangjie
Highlight
```

**Function:** Blue background with white text.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum LengthMetricsUnit

```cangjie
public enum LengthMetricsUnit
```

**Function:** Length metrics unit enum.

**Extensions:**

- [extend LengthMetricsUnit <: Equatable\<LengthMetricsUnit>](#extend-lengthmetricsunit--equatablelengthmetricsunit)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Function:** Length type, used to describe lengths in the default vp pixel unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Px

```cangjie
Px
```

**Function:** Length type, used to describe lengths in the px pixel unit.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum CanvasDirection

```cangjie
public enum CanvasDirection
```

**Description:** Sets the text direction for drawing text.

**Extensions:**

- [extend CanvasDirection <: Equatable\<CanvasDirection>](#extend-canvasdirection--equatablecanvasdirection)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Inherit

```cangjie
Inherit
```

**Description:** Inherits the text direction set in the canvas component's common properties.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Ltr

```cangjie
Ltr
```

**Description:** Left-to-right direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Rtl

```cangjie
Rtl
```

**Description:** Right-to-left direction.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum CanvasFillRule

```cangjie
public enum CanvasFillRule
```

**Description:** Specifies the rule for filling objects.

**Extensions:**

- [extend CanvasFillRule <: Equatable\<CanvasFillRule>](#extend-canvasfillrule--equatablecanvasfillrule)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### EvenOdd

```cangjie
EvenOdd
```

**Description:** Even-odd rule.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NonZero

```cangjie
NonZero
```

**Description:** Non-zero rule.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum FinishCallbackType

```cangjie
public enum FinishCallbackType
```

**Description:** Callback type when an animation finishes.

**Extensions:**

- [extend FinishCallbackType <: Equatable\<FinishCallbackType>](#extend-finishcallbacktype--equatablefinishcallbacktype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Removed

```cangjie
Removed
```

**Description:** Triggers the callback when the entire animation finishes and is immediately removed.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Logically

```cangjie
Logically
```

**Description:** Triggers the callback when the animation is in a logically descending state but may still be in its long tail state.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum BlurStyle

```cangjie
public enum BlurStyle
```

**Description:** Foreground blur style.

**Extensions:**

- [extend BlurStyle <: Equatable\<BlurStyle>](#extend-blurstyle--equatableblurstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Thin

```cangjie
Thin
```

**Description:** Thin blur effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Regular

```cangjie
Regular
```

**Description:** Regular blur effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Thick

```cangjie
Thick
```

**Description:** Thick blur effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BackgroundThin

```cangjie
BackgroundThin
```

**Description:** Close-range depth-of-field blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BackgroundRegular

```cangjie
BackgroundRegular
```

**Description:** Medium-range depth-of-field blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BackgroundThick

```cangjie
BackgroundThick
```

**Description:** Far-range depth-of-field blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### BackgroundUltraThick

```cangjie
BackgroundUltraThick
```

**Description:** Ultra-far-range depth-of-field blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### None

```cangjie
None
```

**Description:** No blur effect.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ComponentUltraThin

```cangjie
ComponentUltraThin
```

**Description:** Component ultra-thin material blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ComponentThin

```cangjie
ComponentThin
```

**Description:** Component thin material blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ComponentRegular

```cangjie
ComponentRegular
```

**Description:** Component regular material blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ComponentThick

```cangjie
ComponentThick
```

**Description:** Component thick material blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### ComponentUltraThick

```cangjie
ComponentUltraThick
```

**Description:** Component ultra-thick material blur.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum DismissReason

```cangjie
public enum DismissReason
```

**Function:** Reasons for popup dismissal.

**Extensions:**

- [extend DismissReason <: Equatable\<DismissReason>](#extend-dismissreason--equatabledismissreason)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PressBack

```cangjie
PressBack
```

**Function:** Triggered by pressing the back button, left/right swipe gestures, or ESC key.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### TouchOutside

```cangjie
TouchOutside
```

**Function:** Triggered when clicking the overlay mask.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### CloseButton

```cangjie
CloseButton
```

**Function:** Triggered by clicking the close button.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### SlideDown

```cangjie
SlideDown
```

**Function:** Triggered by swipe-down gesture to dismiss.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextInputStyle

```cangjie
public enum TextInputStyle
```

**Function:** Represents text input styles.

**Extensions:**

- [extend TextInputStyle <: Equatable\<TextInputStyle>](#extend-textinputstyle--equatabletextinputstyle)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Default

```cangjie
Default
```

**Function:** Default style with 1.5vp cursor width. Cursor height relates to text selection background height and font size.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Inline

```cangjie
Inline
```

**Function:** Inline input style where text selection background matches input field height. Suitable for scenarios requiring clear distinction between edit/non-edit states (e.g., renaming in file lists). Doesn't support `showError` property or text drag-and-drop in this mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum TextAreaType

```cangjie
public enum TextAreaType
```

**Function:** Represents input field types.

**Extensions:**

- [extend TextAreaType <: Equatable\<TextAreaType>](#extend-textareatype--equatabletextareatype)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Normal

```cangjie
Normal
```

**Function:** Basic input mode supporting numbers, letters, underscores, spaces, and special characters.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Number

```cangjie
Number
```

**Function:** Numeric-only input mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**Function:** Phone number input mode supporting digits, spaces, +, -, *, #, (, ), with unlimited length.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Email

```cangjie
Email
```

**Function:** Email address input mode supporting numbers, letters, underscores, dots, !, #, $, %, &, ', *, +, -, /, =, ?, ^, `, {, |, }, ~, and @ (only one @ allowed).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### NumberDecimal

```cangjie
NumberDecimal
```

**Function:** Decimal number input mode supporting digits and decimal point (only one allowed).

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

### Url

```cangjie
Url
```

**Function:** URL input mode.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

## enum EllipsisMode

```cangjie
public enum EllipsisMode
```

**Function:** The position of the ellipsis.

**Extensions:**

- [extend EllipsisMode <: Equatable\<EllipsisMode>](#extend-ellipsismode--equatableellipsismode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Start

```cangjie
Start
```

**Function:** Ellipsizes the content at the beginning of the line. Applicable to single-line text scenarios.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Center

```cangjie
Center
```

**Function:** Ellipsizes the content in the middle of the line. Applicable to single-line text scenarios.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### End

```cangjie
End
```

**Function:** Ellipsizes the content at the end of the line. Applicable to both single-line and multi-line text scenarios.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### MultilineStart

```cangjie
MultilineStart
```

**Function:** Ellipsizes the content at the beginning of the line. Applicable to both single-line and multi-line text scenarios.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### MultilineCenter

```cangjie
MultilineCenter
```

**Function:** Ellipsizes the content in the middle of the line. Applicable to both single-line and multi-line text scenarios.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## enum DynamicRangeMode

```cangjie
public enum DynamicRangeMode
```

**Function:** Describes the dynamic range of the image that is expected to be displayed.

**Extensions:**

- [extend DynamicRangeMode <: Equatable\<DynamicRangeMode>](#extend-dynamicrangemode--equatabledynamicrangemode)

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### High

```cangjie
High
```

**Function:** Unrestricted dynamic range, which brightens the image to the maximum extent.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Constraint

```cangjie
Constraint
```

**Function:** Constrained dynamic range, which brightens the image in a constrained manner.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

### Standard

```cangjie
Standard
```

**Function:** Standard dynamic range, which does not brighten the image.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

## type VoidCallback

```cangjie
public type VoidCallback = () -> Unit
```

**Function:** [VoidCallback](#type-voidcallback) is a type alias for [() -> Unit](#type-voidcallback).

**Type:** () -> Unit

## type Callback\<T, V>

```cangjie
public type Callback<T, V> = (T) -> V
```

**Function:** Callback\<T, V> is a type alias for (T) -> V.

**Type:** (T) -> V

## type CustomBuilder

```cangjie
public type CustomBuilder = () -> Unit
```

**Function:** CustomBuilder is a type alias for () -> Unit.

**Type:** () -> Unit

## type TransitionFinishCallback

```cangjie
public type TransitionFinishCallback = (Bool) -> Unit
```

**Function:** [TransitionFinishCallback](#type-transitionfinishcallback) is a type alias for (Bool) -> Unit.

**Type:** (Bool) -> Unit

## type ItemGeneratorFunc\<T>

```cangjie
public type ItemGeneratorFunc<T> = (T, Int64) -> Unit
```

**Function:** Defines an item generator function.

**Type:** (T, Int64) -> Unit

## type KeyGeneratorFunc\<T>

```cangjie
public type KeyGeneratorFunc<T> = (T, Int64) -> String
```

**Function:** Defines a key generator function.

**Type:** (T, Int64) -> String

## extend AdaptiveColor <: Equatable\<AdaptiveColor>

```cangjie
extend AdaptiveColor <: Equatable<AdaptiveColor>
```

**Function:** Extends AdaptiveColor to implement the Equatable\<AdaptiveColor> interface, providing equality and inequality comparison.

**Extended Type:**

- [AdaptiveColor](#enum-adaptivecolor)

**Extended Interface:**

- Equatable\<[AdaptiveColor](#enum-adaptivecolor)>

### operator func ==(AdaptiveColor)

```cangjie
public operator func ==(other: AdaptiveColor): Bool
```

**Function:** Determines whether two AdaptiveColor enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [AdaptiveColor](#enum-adaptivecolor) | Yes | - | Another AdaptiveColor enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(AdaptiveColor)

```cangjie
public operator func !=(other: AdaptiveColor): Bool
```

**Function:** Determines whether two AdaptiveColor enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [AdaptiveColor](#enum-adaptivecolor) | Yes | - | Another AdaptiveColor enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Alignment <: Equatable\<Alignment>

```cangjie
extend Alignment <: Equatable<Alignment>
```

**Function:** Extends Alignment to implement the Equatable\<Alignment> interface, providing equality and inequality comparison.

**Extended Type:**

- [Alignment](#enum-alignment)

**Extended Interface:**

- Equatable\<[Alignment](#enum-alignment)>

### operator func ==(Alignment)

```cangjie
public operator func ==(other: Alignment): Bool
```

**Function:** Determines whether two Alignment enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Alignment](#enum-alignment) | Yes | - | Another Alignment enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(Alignment)

```cangjie
public operator func !=(other: Alignment): Bool
```

**Function:** Determines whether two Alignment enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Alignment](#enum-alignment) | Yes | - | Another Alignment enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend AnimationStatus <: Equatable\<AnimationStatus>

```cangjie
extend AnimationStatus <: Equatable<AnimationStatus>
```

**Function:** Extends AnimationStatus to implement the Equatable\<AnimationStatus> interface, providing equality and inequality comparison.

**Extended Type:**

- [AnimationStatus](#enum-animationstatus)

**Extended Interface:**

- Equatable\<[AnimationStatus](#enum-animationstatus)>

### operator func ==(AnimationStatus)

```cangjie
public operator func ==(other: AnimationStatus): Bool
```

**Function:** Determines whether two AnimationStatus enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [AnimationStatus](#enum-animationstatus) | Yes | - | Another AnimationStatus enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(AnimationStatus)

```cangjie
public operator func !=(other: AnimationStatus): Bool
```

**Function:** Determines whether two AnimationStatus enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [AnimationStatus](#enum-animationstatus) | Yes | - | Another AnimationStatus enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ArrowPointPosition <: Equatable\<ArrowPointPosition>

```cangjie
extend ArrowPointPosition <: Equatable<ArrowPointPosition>
```

**Function:** Extends ArrowPointPosition to implement the Equatable\<ArrowPointPosition> interface, providing equality and inequality comparison.

**Extended Type:**

- [ArrowPointPosition](#enum-arrowpointposition)

**Extended Interface:**

- Equatable\<[ArrowPointPosition](#enum-arrowpointposition)>

### operator func ==(ArrowPointPosition)

```cangjie
public operator func ==(other: ArrowPointPosition): Bool
```

**Function:** Determines whether two ArrowPointPosition enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ArrowPointPosition](#enum-arrowpointposition) | Yes | - | The other ArrowPointPosition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ArrowPointPosition)

```cangjie
public operator func !=(other: ArrowPointPosition): Bool
```

**Function:** Determines whether two ArrowPointPosition enums are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ArrowPointPosition](#enum-arrowpointposition) | Yes | - | The other ArrowPointPosition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ArrowPosition <: Equatable\<ArrowPosition>

```cangjie
extend ArrowPosition <: Equatable<ArrowPosition>
```

**Function:** Extends ArrowPosition to implement the Equatable\<ArrowPosition> interface, providing equality and inequality comparison.

**Extended Type:**

- [ArrowPosition](#enum-arrowposition)

**Extended Interface:**

- Equatable\<[ArrowPosition](#enum-arrowposition)>

### operator func ==(ArrowPosition)

```cangjie
public operator func ==(other: ArrowPosition): Bool
```

**Function:** Determines whether two ArrowPosition enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ArrowPosition](#enum-arrowposition) | Yes | - | Another ArrowPosition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ArrowPosition)

```cangjie
public operator func !=(other: ArrowPosition): Bool
```

**Function:** Determines whether two ArrowPosition enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ArrowPosition](#enum-arrowposition) | Yes | - | Another ArrowPosition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Axis <: Equatable\<Axis>

```cangjie
extend Axis <: Equatable<Axis>
```

**Function:** Extends Axis to implement the Equatable\<Axis> interface, providing equality and inequality comparison.

**Extended Type:**

- [Axis](#enum-axis)

**Extended Interface:**

- Equatable\<[Axis](#enum-axis)>

### operator func ==(Axis)

```cangjie
public operator func ==(other: Axis): Bool
```

**Function:** Determines whether two Axis enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Axis](#enum-axis) | Yes | - | Another Axis enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(Axis)

```cangjie
public operator func !=(other: Axis): Bool
```

**Function:** Determines whether two Axis enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Axis](#enum-axis) | Yes | - | Another Axis enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend BarMode <: Equatable\<BarMode>

```cangjie
extend BarMode <: Equatable<BarMode>
```

**Function:** Extends BarMode to implement the Equatable\<BarMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [BarMode](#enum-barmode)

**Extended Interface:**

- Equatable\<[BarMode](#enum-barmode)>

### operator func ==(BarMode)

```cangjie
public operator func ==(other: BarMode): Bool
```

**Description:** Determines whether two BarMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarMode](#enum-barmode)|Yes|-|Another BarMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(BarMode)

```cangjie
public operator func !=(other: BarMode): Bool
```

**Description:** Determines whether two BarMode enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarMode](#enum-barmode)|Yes|-|Another BarMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend BarPosition <: Equatable\<BarPosition>

```cangjie
extend BarPosition <: Equatable<BarPosition>
```

**Function:** Extends BarPosition to implement the Equatable\<BarPosition> interface, providing equality and inequality comparison.

**Extended Type:**

- [BarPosition](#enum-barposition)

**Extended Interface:**

- Equatable\<[BarPosition](#enum-barposition)>

### operator func ==(BarPosition)

```cangjie
public operator func ==(other: BarPosition): Bool
```

**Description:** Determines whether two BarPosition enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarPosition](#enum-barposition)|Yes|-|Another BarPosition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(BarPosition)

```cangjie
public operator func !=(other: BarPosition): Bool
```

**Description:** Determines whether two BarPosition enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarPosition](#enum-barposition)|Yes|-|Another BarPosition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend BarrierDirection <: Equatable\<BarrierDirection>

```cangjie
extend BarrierDirection <: Equatable<BarrierDirection>
```

**Function:** Extends BarrierDirection to implement the Equatable\<BarrierDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [BarrierDirection](#enum-barrierdirection)

**Extended Interface:**

- Equatable\<[BarrierDirection](#enum-barrierdirection)>

### operator func ==(BarrierDirection)

```cangjie
public operator func ==(other: BarrierDirection): Bool
```

**Description:** Determines whether two BarrierDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarrierDirection](#enum-barrierdirection)|Yes|-|Another BarrierDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(BarrierDirection)

```cangjie
public operator func !=(other: BarrierDirection): Bool
```

**Description:** Determines whether two BarrierDirection enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[BarrierDirection](#enum-barrierdirection)|Yes|-|Another BarrierDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend BarState <: Equatable\<BarState>

```cangjie
extend BarState <: Equatable<BarState>
```

**Function:** Extends BarState to implement the Equatable\<BarState> interface, providing equality and inequality comparison.

**Extended Type:**

- [BarState](#enum-barstate)

**Extended Interface:**

- Equatable\<[BarState](#enum-barstate)>

### operator func ==(BarState)

```cangjie
public operator func ==(other: BarState): Bool
```

**Description:** Determines whether two BarState enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BarState](#enum-barstate) | Yes | - | Another BarState enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(BarState)

```cangjie
public operator func !=(other: BarState): Bool
```

**Description:** Determines whether two BarState enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BarState](#enum-barstate) | Yes | - | Another BarState enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend BlurStyle <: Equatable\<BlurStyle>

```cangjie
extend BlurStyle <: Equatable<BlurStyle>
```

**Function:** Extends BlurStyle to implement the Equatable\<BlurStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [BlurStyle](#enum-blurstyle)

**Extended Interface:**

- Equatable\<[BlurStyle](#enum-blurstyle)>

### operator func ==(BlurStyle)

```cangjie
public operator func ==(other: BlurStyle): Bool
```

**Description:** Determines whether two BlurStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BlurStyle](#enum-blurstyle) | Yes | - | The other BlurStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(BlurStyle)

```cangjie
public operator func !=(other: BlurStyle): Bool
```

**Description:** Determines whether two BlurStyle enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BlurStyle](#enum-blurstyle) | Yes | - | The other BlurStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend BorderStyle <: Equatable\<BorderStyle>

```cangjie
extend BorderStyle <: Equatable<BorderStyle>
```

**Function:** Extends BorderStyle to implement the Equatable\<BorderStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [BorderStyle](#enum-borderstyle)

**Extended Interface:**

- Equatable\<[BorderStyle](#enum-borderstyle)>

### operator func ==(BorderStyle)

```cangjie
public operator func ==(other: BorderStyle): Bool
```

**Function:** Determines whether two BorderStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BorderStyle](#enum-borderstyle) | Yes | - | Another BorderStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(BorderStyle)

```cangjie
public operator func !=(other: BorderStyle): Bool
```

**Function:** Determines whether two BorderStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [BorderStyle](#enum-borderstyle) | Yes | - | Another BorderStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend CanvasDirection <: Equatable\<CanvasDirection>

```cangjie
extend CanvasDirection <: Equatable<CanvasDirection>
```

**Function:** Extends CanvasDirection to implement the Equatable\<CanvasDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [CanvasDirection](#enum-canvasdirection)

**Extended Interface:**

- Equatable\<[CanvasDirection](#enum-canvasdirection)>

### operator func ==(CanvasDirection)

```cangjie
public operator func ==(other: CanvasDirection): Bool
```

**Description:** Determines whether two CanvasDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CanvasDirection](#enum-canvasdirection) | Yes | - | The other CanvasDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(CanvasDirection)

```cangjie
public operator func !=(other: CanvasDirection): Bool
```

**Description:** Determines whether two CanvasDirection enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CanvasDirection](#enum-canvasdirection) | Yes | - | The other CanvasDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend CanvasFillRule <: Equatable\<CanvasFillRule>

```cangjie
extend CanvasFillRule <: Equatable<CanvasFillRule>
```

**Function:** Extends CanvasFillRule to implement the Equatable\<CanvasFillRule> interface, providing equality and inequality comparison.

**Extended Type:**

- [CanvasFillRule](#enum-canvasfillrule)

**Extended Interface:**

- Equatable\<[CanvasFillRule](#enum-canvasfillrule)>

### operator func ==(CanvasFillRule)

```cangjie
public operator func ==(other: CanvasFillRule): Bool
```

**Description:** Determines whether two CanvasFillRule enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CanvasFillRule](#enum-canvasfillrule) | Yes | - | The other CanvasFillRule enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(CanvasFillRule)

```cangjie
public operator func !=(other: CanvasFillRule): Bool
```

**Description:** Determines whether two CanvasFillRule enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CanvasFillRule](#enum-canvasfillrule) | Yes | - | The other CanvasFillRule enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend CheckBoxShape <: Equatable\<CheckBoxShape>

```cangjie
extend CheckBoxShape <: Equatable<CheckBoxShape>
```

**Function:** Extends CheckBoxShape to implement the Equatable\<CheckBoxShape> interface, providing equality and inequality comparison.

**Extended Type:**

- [CheckBoxShape](#enum-checkboxshape)

**Extended Interface:**

- Equatable\<[CheckBoxShape](#enum-checkboxshape)>

### operator func ==(CheckBoxShape)

```cangjie
public operator func ==(other: CheckBoxShape): Bool
```

**Description:** Determines whether two CheckBoxShape enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CheckBoxShape](#enum-checkboxshape) | Yes | - | The other CheckBoxShape enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(CheckBoxShape)

```cangjie
public operator func !=(other: CheckBoxShape): Bool
```

**Description:** Determines whether two CheckBoxShape enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CheckBoxShape](#enum-checkboxshape) | Yes | - | The other CheckBoxShape enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ColoringStrategy <: Equatable\<ColoringStrategy>

```cangjie
extend ColoringStrategy <: Equatable<ColoringStrategy>
```

**Function:** Extends ColoringStrategy to implement the Equatable\<ColoringStrategy> interface, providing equality and inequality comparison.

**Extended Type:**

- [ColoringStrategy](#enum-coloringstrategy)

**Extended Interface:**

- Equatable\<[ColoringStrategy](#enum-coloringstrategy)>

### operator func ==(ColoringStrategy)

```cangjie
public operator func ==(other: ColoringStrategy): Bool
```

**Function:** Determines whether two ColoringStrategy enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ColoringStrategy](#enum-coloringstrategy)|Yes|-|Another ColoringStrategy enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ColoringStrategy)

```cangjie
public operator func !=(other: ColoringStrategy): Bool
```

**Function:** Determines whether two ColoringStrategy enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ColoringStrategy](#enum-coloringstrategy)|Yes|-|Another ColoringStrategy enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ContentType <: Equatable\<ContentType>

```cangjie
extend ContentType <: Equatable<ContentType>
```

**Function:** Extends ContentType to implement the Equatable\<ContentType> interface, providing equality and inequality comparison.

**Extended Type:**

- [ContentType](#enum-contenttype)

**Extended Interface:**

- Equatable\<[ContentType](#enum-contenttype)>

### operator func ==(ContentType)

```cangjie
public operator func ==(other: ContentType): Bool
```

**Function:** Determines whether two ContentType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ContentType](#enum-contenttype) | Yes | - | The other ContentType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ContentType)

```cangjie
public operator func !=(other: ContentType): Bool
```

**Function:** Determines whether two ContentType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ContentType](#enum-contenttype) | Yes | - | The other ContentType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ControlSize <: Equatable\<ControlSize>

```cangjie
extend ControlSize <: Equatable<ControlSize>
```

**Function:** Extends ControlSize to implement the Equatable\<ControlSize> interface, providing equality and inequality comparison.

**Extended Type:**

- [ControlSize](#enum-controlsize)

**Extended Interface:**

- Equatable\<[ControlSize](#enum-controlsize)>

### operator func ==(ControlSize)

```cangjie
public operator func ==(other: ControlSize): Bool
```

**Function:** Determines whether two ControlSize enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ControlSize](#enum-controlsize) | Yes | - | Another ControlSize enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ControlSize)

```cangjie
public operator func !=(other: ControlSize): Bool
```

**Function:** Determines whether two ControlSize enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ControlSize](#enum-controlsize) | Yes | - | Another ControlSize enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend CopyOptions <: Equatable\<CopyOptions>

```cangjie
extend CopyOptions <: Equatable<CopyOptions>
```

**Function:** Extends CopyOptions to implement the Equatable\<CopyOptions> interface, providing equality and inequality comparison.

**Extended Type:**

- [CopyOptions](#enum-copyoptions)

**Extended Interface:**

- Equatable\<[CopyOptions](#enum-copyoptions)>

### operator func ==(CopyOptions)

```cangjie
public operator func ==(other: CopyOptions): Bool
```

**Function:** Determines whether two CopyOptions enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CopyOptions](#enum-copyoptions) | Yes | - | Another CopyOptions enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(CopyOptions)

```cangjie
public operator func !=(other: CopyOptions): Bool
```

**Function:** Determines whether two CopyOptions enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [CopyOptions](#enum-copyoptions) | Yes | - | Another CopyOptions enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Curve <: Equatable\<Curve>

```cangjie
extend Curve <: Equatable<Curve>
```

**Function:** Extends Curve to implement the Equatable\<Curve> interface, providing equality and inequality comparison.

**Extended Type:**

- [Curve](#enum-curve)

**Extended Interface:**

- Equatable\<[Curve](#enum-curve)>

### operator func ==(Curve)

```cangjie
public operator func ==(other: Curve): Bool
```

**Function:** Determines whether two Curve enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Curve](#enum-curve)|Yes|-|Another Curve enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(Curve)

```cangjie
public operator func !=(other: Curve): Bool
```

**Function:** Determines whether two Curve enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Curve](#enum-curve)|Yes|-|Another Curve enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend DataPanelType <: Equatable\<DataPanelType>

```cangjie
extend DataPanelType <: Equatable<DataPanelType>
```

**Function:** Extends DataPanelType to implement the Equatable\<DataPanelType> interface, providing equality and inequality comparison.

**Extended Type:**

- [DataPanelType](#enum-datapaneltype)

**Extended Interface:**

- Equatable\<[DataPanelType](#enum-datapaneltype)>

### operator func ==(DataPanelType)

```cangjie
public operator func ==(other: DataPanelType): Bool
```

**Function:** Determines whether two DataPanelType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[DataPanelType](#enum-datapaneltype)|Yes|-|Another DataPanelType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(DataPanelType)

```cangjie
public operator func !=(other: DataPanelType): Bool
```

**Function:** Determines whether two DataPanelType enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[DataPanelType](#enum-datapaneltype)|Yes|-|Another DataPanelType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend DialogAlignment <: Equatable\<DialogAlignment>

```cangjie
extend DialogAlignment <: Equatable<DialogAlignment>
```

**Function:** Extends DialogAlignment to implement the Equatable\<DialogAlignment> interface, providing equality and inequality comparison.

**Extended Type:**

- [DialogAlignment](#enum-dialogalignment)

**Extended Interface:**

- Equatable\<[DialogAlignment](#enum-dialogalignment)>

### operator func ==(DialogAlignment)

```cangjie
public operator func ==(other: DialogAlignment): Bool
```

**Description:** Determines whether two DialogAlignment enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[DialogAlignment](#enum-dialogalignment)|Yes|-|Another DialogAlignment enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(DialogAlignment)

```cangjie
public operator func !=(other: DialogAlignment): Bool
```

**Description:** Determines whether two DialogAlignment enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[DialogAlignment](#enum-dialogalignment)|Yes|-|Another DialogAlignment enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend DialogButtonStyle <: Equatable\<DialogButtonStyle>

```cangjie
extend DialogButtonStyle <: Equatable<DialogButtonStyle>
```

**Function:** Extends DialogButtonStyle to implement the Equatable\<DialogButtonStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [DialogButtonStyle](#enum-dialogbuttonstyle)

**Extended Interface:**

- Equatable\<[DialogButtonStyle](#enum-dialogbuttonstyle)>

### operator func ==(DialogButtonStyle)

```cangjie
public operator func ==(other: DialogButtonStyle): Bool
```

**Function:** Determines whether two DialogButtonStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [DialogButtonStyle](#enum-dialogbuttonstyle) | Yes | - | The other DialogButtonStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(DialogButtonStyle)

```cangjie
public operator func !=(other: DialogButtonStyle): Bool
```

**Function:** Determines whether two DialogButtonStyle enums are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [DialogButtonStyle](#enum-dialogbuttonstyle) | Yes | - | The other DialogButtonStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Direction <: Equatable\<Direction>

```cangjie
extend Direction <: Equatable<Direction>
```

**Function:** Extends Direction to implement the Equatable\<Direction> interface, providing equality and inequality comparison.

**Extended Type:**

- [Direction](#enum-direction)

**Extended Interface:**

- Equatable\<[Direction](#enum-direction)>

### operator func ==(Direction)

```cangjie
public operator func ==(other: Direction): Bool
```

**Description:** Determines whether two Direction enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Direction](#enum-direction) | Yes | - | The other Direction enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are equal, otherwise false. |

### operator func !=(Direction)

```cangjie
public operator func !=(other: Direction): Bool
```

**Description:** Determines whether two Direction enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [Direction](#enum-direction) | Yes | - | The other Direction enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are not equal, otherwise false. |

## extend DismissReason <: Equatable\<DismissReason>

```cangjie
extend DismissReason <: Equatable<DismissReason>
```

**Function:** Extends DismissReason to implement the Equatable\<DismissReason> interface, providing equality and inequality comparison.

**Extended Type:**

- [DismissReason](#enum-dismissreason)

**Extended Interface:**

- Equatable\<[DismissReason](#enum-dismissreason)>

### operator func ==(DismissReason)

```cangjie
public operator func ==(other: DismissReason): Bool
```

**Function:** Compares two DismissReason enums for equality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[DismissReason](#enum-dismissreason)|Yes|-|Another DismissReason enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are equal, otherwise false.|

### operator func !=(DismissReason)

```cangjie
public operator func !=(other: DismissReason): Bool
```

**Function:** Compares two DismissReason enums for inequality.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[DismissReason](#enum-dismissreason)|Yes|-|Another DismissReason enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are not equal, otherwise false.|

## extend DynamicRangeMode <: Equatable\<DynamicRangeMode>

```cangjie
extend DynamicRangeMode <: Equatable<DynamicRangeMode>
```

**Function:** Extends DynamicRangeMode to implement the Equatable\<DynamicRangeMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [DynamicRangeMode](#enum-dynamicrangemode)

**Extended Interface:**

- Equatable\<[DynamicRangeMode](#enum-dynamicrangemode)>

### operator func ==(DynamicRangeMode)

```cangjie
public operator func ==(other: DynamicRangeMode): Bool
```

**Function:** Compares two DynamicRangeMode enums for equality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[DynamicRangeMode](#enum-dynamicrangemode)|Yes|-|Another DynamicRangeMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are equal, otherwise false.|

### operator func !=(DynamicRangeMode)

```cangjie
public operator func !=(other: DynamicRangeMode): Bool
```

**Function:** Compares two DynamicRangeMode enums for inequality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[DynamicRangeMode](#enum-dynamicrangemode)|Yes|-|Another DynamicRangeMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are not equal, otherwise false.|

## extend Edge <: Equatable\<Edge>

```cangjie
extend Edge <: Equatable<Edge>
```

**Function:** Extends Edge to implement the Equatable\<Edge> interface, providing equality and inequality comparison.

**Extended Type:**

- [Edge](#enum-edge)

**Extended Interface:**

- Equatable\<[Edge](#enum-edge)>

### operator func ==(Edge)

```cangjie
public operator func ==(other: Edge): Bool
```

**Function:** Determines whether two Edge enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[Edge](#enum-edge)|Yes|-|Another Edge enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(Edge)

```cangjie
public operator func !=(other: Edge): Bool
```

**Function:** Determines whether two Edge enums are not equal.

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[Edge](#enum-edge)|Yes|-|Another Edge enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend EdgeEffect <: Equatable\<EdgeEffect>

```cangjie
extend EdgeEffect <: Equatable<EdgeEffect>
```

**Function:** Extends EdgeEffect to implement the Equatable\<EdgeEffect> interface, providing equality and inequality comparison.

**Extended Type:**

- [EdgeEffect](#enum-edgeeffect)

**Extended Interface:**

- Equatable\<[EdgeEffect](#enum-edgeeffect)>

### operator func ==(EdgeEffect)

```cangjie
public operator func ==(other: EdgeEffect): Bool
```

**Function:** Determines whether two EdgeEffect enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[EdgeEffect](#enum-edgeeffect)|Yes|-|Another EdgeEffect enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(EdgeEffect)

```cangjie
public operator func !=(other: EdgeEffect): Bool
```

**Function:** Determines whether two EdgeEffect enums are not equal.

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[EdgeEffect](#enum-edgeeffect)|Yes|-|Another EdgeEffect enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend EllipsisMode <: Equatable\<EllipsisMode>

```cangjie
extend EllipsisMode <: Equatable<EllipsisMode>
```

**Function:** Extends EllipsisMode to implement the Equatable\<EllipsisMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [EllipsisMode](#enum-ellipsismode)

**Extended Interface:**

- Equatable\<[EllipsisMode](#enum-ellipsismode)>

### operator func ==(EllipsisMode)

```cangjie
public operator func ==(other: EllipsisMode): Bool
```

**Function:** Compares two EllipsisMode enums for equality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[EllipsisMode](#enum-ellipsismode)|Yes|-|Another EllipsisMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are equal, otherwise false.|

### operator func !=(EllipsisMode)

```cangjie
public operator func !=(other: EllipsisMode): Bool
```

**Function:** Compares two EllipsisMode enums for inequality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[EllipsisMode](#enum-ellipsismode)|Yes|-|Another EllipsisMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are not equal, otherwise false.|

## extend EnterKeyType <: Equatable\<EnterKeyType>

```cangjie
extend EnterKeyType <: Equatable<EnterKeyType>
```

**Function:** Extends EnterKeyType to implement the Equatable\<EnterKeyType> interface, providing equality and inequality comparison.

**Extended Type:**

- [EnterKeyType](#enum-enterkeytype)

**Extended Interface:**

- Equatable\<[EnterKeyType](#enum-enterkeytype)>

### operator func ==(EnterKeyType)

```cangjie
public operator func ==(other: EnterKeyType): Bool
```

**Function:** Determines whether two EnterKeyType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [EnterKeyType](#enum-enterkeytype) | Yes | - | Another EnterKeyType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(EnterKeyType)

```cangjie
public operator func !=(other: EnterKeyType): Bool
```

**Function:** Determines whether two EnterKeyType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [EnterKeyType](#enum-enterkeytype) | Yes | - | Another EnterKeyType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend FillMode <: Equatable\<FillMode>

```cangjie
extend FillMode <: Equatable<FillMode>
```

**Function:** Extends FillMode to implement the Equatable\<FillMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [FillMode](#enum-fillmode)

**Extended Interface:**

- Equatable\<[FillMode](#enum-fillmode)>

### operator func ==(FillMode)

```cangjie
public operator func ==(other: FillMode): Bool
```

**Function:** Determines whether two FillMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FillMode](#enum-fillmode) | Yes | - | Another FillMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(FillMode)

```cangjie
public operator func !=(other: FillMode): Bool
```

**Function:** Determines whether two FillMode enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FillMode](#enum-fillmode) | Yes | - | Another FillMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend FinishCallbackType <: Equatable\<FinishCallbackType>

```cangjie
extend FinishCallbackType <: Equatable<FinishCallbackType>
```

**Function:** Extends FinishCallbackType to implement the Equatable\<FinishCallbackType> interface, providing equality and inequality comparison.

**Extended Type:**

- [FinishCallbackType](#enum-finishcallbacktype)

**Extended Interface:**

- Equatable\<[FinishCallbackType](#enum-finishcallbacktype)>

### operator func ==(FinishCallbackType)

```cangjie
public operator func ==(other: FinishCallbackType): Bool
```

**Description:** Determines whether two FinishCallbackType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FinishCallbackType](#enum-finishcallbacktype) | Yes | - | The other FinishCallbackType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(FinishCallbackType)

```cangjie
public operator func !=(other: FinishCallbackType): Bool
```

**Description:** Determines whether two FinishCallbackType enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FinishCallbackType](#enum-finishcallbacktype) | Yes | - | The other FinishCallbackType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend FlexAlign <: Equatable\<FlexAlign>

```cangjie
extend FlexAlign <: Equatable<FlexAlign>
```

**Function:** Extends FlexAlign to implement the Equatable\<FlexAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [FlexAlign](#enum-flexalign)

**Extended Interface:**

- Equatable\<[FlexAlign](#enum-flexalign)>

### operator func ==(FlexAlign)

```cangjie
public operator func ==(other: FlexAlign): Bool
```

**Function:** Determines whether two FlexAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexAlign](#enum-flexalign)|Yes|-|Another FlexAlign enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(FlexAlign)

```cangjie
public operator func !=(other: FlexAlign): Bool
```

**Function:** Determines whether two FlexAlign enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexAlign](#enum-flexalign)|Yes|-|Another FlexAlign enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend FlexDirection <: Equatable\<FlexDirection>

```cangjie
extend FlexDirection <: Equatable<FlexDirection>
```

**Function:** Extends FlexDirection to implement the Equatable\<FlexDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [FlexDirection](#enum-flexdirection)

**Extended Interface:**

- Equatable\<[FlexDirection](#enum-flexdirection)>

### operator func ==(FlexDirection)

```cangjie
public operator func ==(other: FlexDirection): Bool
```

**Function:** Determines whether two FlexDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexDirection](#enum-flexdirection)|Yes|-|Another FlexDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(FlexDirection)

```cangjie
public operator func !=(other: FlexDirection): Bool
```

**Function:** Determines whether two FlexDirection enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexDirection](#enum-flexdirection)|Yes|-|Another FlexDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend FlexWrap <: Equatable\<FlexWrap>

```cangjie
extend FlexWrap <: Equatable<FlexWrap>
```

**Function:** Extends FlexWrap to implement the Equatable\<FlexWrap> interface, providing equality and inequality comparison.

**Extended Type:**

- [FlexWrap](#enum-flexwrap)

**Extended Interface:**

- Equatable\<[FlexWrap](#enum-flexwrap)>

### operator func ==(FlexWrap)

```cangjie
public operator func ==(other: FlexWrap): Bool
```

**Function:** Determines whether two FlexWrap enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexWrap](#enum-flexwrap)|Yes|-|Another FlexWrap enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(FlexWrap)

```cangjie
public operator func !=(other: FlexWrap): Bool
```

**Function:** Determines whether two FlexWrap enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[FlexWrap](#enum-flexwrap)|Yes|-|Another FlexWrap enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend Float64 <: LengthProp & Length

```cangjie
extend Float64 <: LengthProp & Length
```

**Functionality:** Extend `Float64` as a subclass of `LengthProp` and `Length`.

**Extended Type:**

- Float64

**Extended Interface:**

- [LengthProp](#interface-lengthprop)
- [Length](#interface-length)

### prop px

```cangjie
public prop px: Length
```

**Functionality:** Length properties in pixels (px).

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop vp

```cangjie
public prop vp: Length
```

**Functionality:** The length attribute in units of vp.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop fp

```cangjie
public prop fp: Length
```

**Functionality:** The length attribute in units of fp.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop percent

```cangjie
public prop percent: Length
```

**Functionality:** Length attribute in percentage.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop lpx

```cangjie
public prop lpx: Length
```

**Functionality:** The length attribute in units of lpx.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop value

```cangjie
public prop value: Float64
```

**Functionality:** The value of the length attribute.

**Type:**  Float64

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**Functionality:** The unit of the length attribute.

**Type:**  [LengthUnit](#enum-lengthunit)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## extend FontStyle <: Equatable\<FontStyle>

```cangjie
extend FontStyle <: Equatable<FontStyle>
```

**Function:** Extends FontStyle to implement the Equatable\<FontStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [FontStyle](#enum-fontstyle)

**Extended Interface:**

- Equatable\<[FontStyle](#enum-fontstyle)>

### operator func ==(FontStyle)

```cangjie
public operator func ==(other: FontStyle): Bool
```

**Function:** Determines whether two FontStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FontStyle](#enum-fontstyle) | Yes | - | Another FontStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(FontStyle)

```cangjie
public operator func !=(other: FontStyle): Bool
```

**Function:** Determines whether two FontStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FontStyle](#enum-fontstyle) | Yes | - | Another FontStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend FontWeight <: Equatable\<FontWeight>

```cangjie
extend FontWeight <: Equatable<FontWeight>
```

**Function:** Extends FontWeight to implement the Equatable\<FontWeight> interface, providing equality and inequality comparison.

**Extended Type:**

- [FontWeight](#enum-fontweight)

**Extended Interface:**

- Equatable\<[FontWeight](#enum-fontweight)>

### operator func ==(FontWeight)

```cangjie
public operator func ==(other: FontWeight): Bool
```

**Function:** Determines whether two FontWeight enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FontWeight](#enum-fontweight) | Yes | - | Another FontWeight enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(FontWeight)

```cangjie
public operator func !=(other: FontWeight): Bool
```

**Function:** Determines whether two FontWeight enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FontWeight](#enum-fontweight) | Yes | - | Another FontWeight enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend FunctionKey <: CombinationKeyType

```cangjie
extend FunctionKey <: CombinationKeyType
```

**Function:** Extends FunctionKey to implement the CombinationKeyType interface.

**Extended Type:**

- [FunctionKey](#enum-functionkey)

**Extended Interface:**

- CombinationKeyType

## extend FunctionKey <: Equatable\<FunctionKey>

```cangjie
extend FunctionKey <: Equatable<FunctionKey>
```

**Function:** Extends FunctionKey to implement the Equatable\<FunctionKey> interface, providing equality and inequality comparison.

**Extended Type:**

- [FunctionKey](#enum-functionkey)

**Extended Interface:**

- Equatable\<[FunctionKey](#enum-functionkey)>

### operator func ==(FunctionKey)

```cangjie
public operator func ==(other: FunctionKey): Bool
```

**Function:** Determines whether two FunctionKey enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FunctionKey](#enum-functionkey) | Yes | - | Another FunctionKey enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(FunctionKey)

```cangjie
public operator func !=(other: FunctionKey): Bool
```

**Function:** Determines whether two FunctionKey enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [FunctionKey](#enum-functionkey) | Yes | - | Another FunctionKey enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend GestureMask <: Equatable\<GestureMask>

```cangjie
extend GestureMask <: Equatable<GestureMask>
```

**Function:** Extends GestureMask to implement the Equatable\<GestureMask> interface, providing equality and inequality comparison.

**Extended Type:**

- [GestureMask](#enum-gesturemask)

**Extended Interface:**

- Equatable\<[GestureMask](#enum-gesturemask)>

### operator func ==(GestureMask)

```cangjie
public operator func ==(other: GestureMask): Bool
```

**Function:** Determines whether two GestureMask enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [GestureMask](#enum-gesturemask) | Yes | - | The other GestureMask enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are equal; otherwise, returns `false`. |

### operator func !=(GestureMask)

```cangjie
public operator func !=(other: GestureMask): Bool
```

**Function:** Determines whether two GestureMask enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [GestureMask](#enum-gesturemask) | Yes | - | The other GestureMask enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are not equal; otherwise, returns `false`. |

## extend GestureMode <: Equatable\<GestureMode>

```cangjie
extend GestureMode <: Equatable<GestureMode>
```

**Function:** Extends GestureMode to implement the Equatable\<GestureMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [GestureMode](#enum-gesturemode)

**Extended Interface:**

- Equatable\<[GestureMode](#enum-gesturemode)>

### operator func ==(GestureMode)

```cangjie
public operator func ==(other: GestureMode): Bool
```

**Function:** Determines whether two GestureMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [GestureMode](#enum-gesturemode) | Yes | - | The other GestureMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(GestureMode)

```cangjie
public operator func !=(other: GestureMode): Bool
```

**Function:** Determines whether two GestureMode enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [GestureMode](#enum-gesturemode) | Yes | - | The other GestureMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend GradientDirection <: Equatable\<GradientDirection>

```cangjie
extend GradientDirection <: Equatable<GradientDirection>
```

**Function:** Extends GradientDirection to implement the Equatable\<GradientDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [GradientDirection](#enum-gradientdirection)

**Extended Interface:**

- Equatable\<[GradientDirection](#enum-gradientdirection)>

### operator func ==(GradientDirection)

```cangjie
public operator func ==(other: GradientDirection): Bool
```

**Function:** Determines whether two GradientDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[GradientDirection](#enum-gradientdirection)|Yes|-|The other GradientDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(GradientDirection)

```cangjie
public operator func !=(other: GradientDirection): Bool
```

**Function:** Determines whether two GradientDirection enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[GradientDirection](#enum-gradientdirection)|Yes|-|The other GradientDirection enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend HitTestMode <: Equatable\<HitTestMode>

```cangjie
extend HitTestMode <: Equatable<HitTestMode>
```

**Function:** Extends HitTestMode to implement the Equatable\<HitTestMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [HitTestMode](#enum-hittestmode)

**Extended Interface:**

- Equatable\<[HitTestMode](#enum-hittestmode)>

### operator func ==(HitTestMode)

```cangjie
public operator func ==(other: HitTestMode): Bool
```

**Function:** Determines whether two HitTestMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[HitTestMode](#enum-hittestmode)|Yes|-|The other HitTestMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(HitTestMode)

```cangjie
public operator func !=(other: HitTestMode): Bool
```

**Function:** Determines whether two HitTestMode enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[HitTestMode](#enum-hittestmode)|Yes|-|The other HitTestMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend HorizontalAlign <: Equatable\<HorizontalAlign>

```cangjie
extend HorizontalAlign <: Equatable<HorizontalAlign>
```

**Function:** Extends HorizontalAlign to implement the Equatable\<HorizontalAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [HorizontalAlign](#enum-horizontalalign)

**Extended Interface:**

- Equatable\<[HorizontalAlign](#enum-horizontalalign)>

### operator func ==(HorizontalAlign)

```cangjie
public operator func ==(other: HorizontalAlign): Bool
```

**Function:** Determines whether two HorizontalAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [HorizontalAlign](#enum-horizontalalign) | Yes | - | Another HorizontalAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(HorizontalAlign)

```cangjie
public operator func !=(other: HorizontalAlign): Bool
```

**Function:** Determines whether two HorizontalAlign enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [HorizontalAlign](#enum-horizontalalign) | Yes | - | Another HorizontalAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend HoverEffect <: Equatable\<HoverEffect>

```cangjie
extend HoverEffect <: Equatable<HoverEffect>
```

**Function:** Extends HoverEffect to implement the Equatable\<HoverEffect> interface, providing equality and inequality comparison.

**Extended Type:**

- [HoverEffect](#enum-hovereffect)

**Extended Interface:**

- Equatable\<[HoverEffect](#enum-hovereffect)>

### operator func ==(HoverEffect)

```cangjie
public operator func ==(other: HoverEffect): Bool
```

**Function:** Determines whether two HoverEffect enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[HoverEffect](#enum-hovereffect)|Yes|-|The other HoverEffect enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(HoverEffect)

```cangjie
public operator func !=(other: HoverEffect): Bool
```

**Function:** Determines whether two HoverEffect enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[HoverEffect](#enum-hovereffect)|Yes|-|The other HoverEffect enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ImageFit <: Equatable\<ImageFit>

```cangjie
extend ImageFit <: Equatable<ImageFit>
```

**Function:** Extends ImageFit to implement the Equatable\<ImageFit> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageFit](#enum-imagefit)

**Extended Interface:**

- Equatable\<[ImageFit](#enum-imagefit)>

### operator func ==(ImageFit)

```cangjie
public operator func ==(other: ImageFit): Bool
```

**Description:** Determines whether two ImageFit enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageFit](#enum-imagefit) | Yes | - | The other ImageFit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are equal, otherwise false. |

### operator func !=(ImageFit)

```cangjie
public operator func !=(other: ImageFit): Bool
```

**Description:** Determines whether two ImageFit enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageFit](#enum-imagefit) | Yes | - | The other ImageFit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are not equal, otherwise false. |

## extend ImageInterpolation <: Equatable\<ImageInterpolation>

```cangjie
extend ImageInterpolation <: Equatable<ImageInterpolation>
```

**Function:** Extends ImageInterpolation to implement the Equatable\<ImageInterpolation> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageInterpolation](#enum-imageinterpolation)

**Extended Interface:**

- Equatable\<[ImageInterpolation](#enum-imageinterpolation)>

### operator func ==(ImageInterpolation)

```cangjie
public operator func ==(other: ImageInterpolation): Bool
```

**Description:** Determines whether two ImageInterpolation enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageInterpolation](#enum-imageinterpolation) | Yes | - | Another ImageInterpolation enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ImageInterpolation)

```cangjie
public operator func !=(other: ImageInterpolation): Bool
```

**Description:** Determines whether two ImageInterpolation enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageInterpolation](#enum-imageinterpolation) | Yes | - | Another ImageInterpolation enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ImageRenderMode <: Equatable\<ImageRenderMode>

```cangjie
extend ImageRenderMode <: Equatable<ImageRenderMode>
```

**Function:** Extends ImageRenderMode to implement the Equatable\<ImageRenderMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageRenderMode](#enum-imagerendermode)

**Extended Interface:**

- Equatable\<[ImageRenderMode](#enum-imagerendermode)>

### operator func ==(ImageRenderMode)

```cangjie
public operator func ==(other: ImageRenderMode): Bool
```

**Function:** Determines whether two ImageRenderMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ImageRenderMode](#enum-imagerendermode)|Yes|-|The other ImageRenderMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ImageRenderMode)

```cangjie
public operator func !=(other: ImageRenderMode): Bool
```

**Function:** Determines whether two ImageRenderMode enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ImageRenderMode](#enum-imagerendermode)|Yes|-|The other ImageRenderMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ImageRepeat <: Equatable\<ImageRepeat>

```cangjie
extend ImageRepeat <: Equatable<ImageRepeat>
```

**Function:** Extends ImageRepeat to implement the Equatable\<ImageRepeat> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageRepeat](#enum-imagerepeat)

**Extended Interface:**

- Equatable\<[ImageRepeat](#enum-imagerepeat)>

### operator func ==(ImageRepeat)

```cangjie
public operator func ==(other: ImageRepeat): Bool
```

**Description:** Determines whether two ImageRepeat enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageRepeat](#enum-imagerepeat) | Yes | - | Another ImageRepeat enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ImageRepeat)

```cangjie
public operator func !=(other: ImageRepeat): Bool
```

**Description:** Determines whether two ImageRepeat enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageRepeat](#enum-imagerepeat) | Yes | - | Another ImageRepeat enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ImageSize <: Equatable\<ImageSize>

```cangjie
extend ImageSize <: Equatable<ImageSize>
```

**Function:** Extends ImageSize to implement the Equatable\<ImageSize> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageSize](#enum-imagesize)

**Extended Interface:**

- Equatable\<[ImageSize](#enum-imagesize)>

### operator func ==(ImageSize)

```cangjie
public operator func ==(other: ImageSize): Bool
```

**Function:** Determines whether two ImageSize enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSize](#enum-imagesize) | Yes | - | Another ImageSize enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ImageSize)

```cangjie
public operator func !=(other: ImageSize): Bool
```

**Function:** Determines whether two ImageSize enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSize](#enum-imagesize) | Yes | - | Another ImageSize enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ImageSmoothingQuality <: Equatable\<ImageSmoothingQuality>

```cangjie
extend ImageSmoothingQuality <: Equatable<ImageSmoothingQuality>
```

**Function:** Extends ImageSmoothingQuality to implement the Equatable\<ImageSmoothingQuality> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageSmoothingQuality](#enum-imagesmoothingquality)

**Extended Interface:**

- Equatable\<[ImageSmoothingQuality](#enum-imagesmoothingquality)>

### operator func ==(ImageSmoothingQuality)

```cangjie
public operator func ==(other: ImageSmoothingQuality): Bool
```

**Function:** Determines whether two ImageSmoothingQuality enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSmoothingQuality](#enum-imagesmoothingquality) | Yes | - | The other ImageSmoothingQuality enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are equal; otherwise, returns `false`. |

### operator func !=(ImageSmoothingQuality)

```cangjie
public operator func !=(other: ImageSmoothingQuality): Bool
```

**Function:** Determines whether two ImageSmoothingQuality enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSmoothingQuality](#enum-imagesmoothingquality) | Yes | - | The other ImageSmoothingQuality enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are not equal; otherwise, returns `false`. |

## extend ImageSpanAlignment <: Equatable\<ImageSpanAlignment>

```cangjie
extend ImageSpanAlignment <: Equatable<ImageSpanAlignment>
```

**Function:** Extends ImageSpanAlignment to implement the Equatable\<ImageSpanAlignment> interface, providing equality and inequality comparison.

**Extended Type:**

- [ImageSpanAlignment](#enum-imagespanalignment)

**Extended Interface:**

- Equatable\<[ImageSpanAlignment](#enum-imagespanalignment)>

### operator func ==(ImageSpanAlignment)

```cangjie
public operator func ==(other: ImageSpanAlignment): Bool
```

**Function:** Determines whether two ImageSpanAlignment enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSpanAlignment](#enum-imagespanalignment) | Yes | - | Another ImageSpanAlignment enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ImageSpanAlignment)

```cangjie
public operator func !=(other: ImageSpanAlignment): Bool
```

**Function:** Determines whether two ImageSpanAlignment enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ImageSpanAlignment](#enum-imagespanalignment) | Yes | - | Another ImageSpanAlignment enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend IndexerAlign <: Equatable\<IndexerAlign>

```cangjie
extend IndexerAlign <: Equatable<IndexerAlign>
```

**Function:** Extends IndexerAlign to implement the Equatable\<IndexerAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [IndexerAlign](#enum-indexeralign)

**Extended Interface:**

- Equatable\<[IndexerAlign](#enum-indexeralign)>

### operator func ==(IndexerAlign)

```cangjie
public operator func ==(other: IndexerAlign): Bool
```

**Function:** Determines whether two IndexerAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [IndexerAlign](#enum-indexeralign) | Yes | - | Another IndexerAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(IndexerAlign)

```cangjie
public operator func !=(other: IndexerAlign): Bool
```

**Function:** Determines whether two IndexerAlign enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [IndexerAlign](#enum-indexeralign) | Yes | - | Another IndexerAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend InputType <: Equatable\<InputType>

```cangjie
extend InputType <: Equatable<InputType>
```

**Function:** Extends InputType to implement the Equatable\<InputType> interface, providing equality and inequality comparison.

**Extended Type:**

- [InputType](#enum-inputtype)

**Extended Interface:**

- Equatable\<[InputType](#enum-inputtype)>

### operator func ==(InputType)

```cangjie
public operator func ==(other: InputType): Bool
```

**Function:** Determines whether two InputType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [InputType](#enum-inputtype) | Yes | - | Another InputType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(InputType)

```cangjie
public operator func !=(other: InputType): Bool
```

**Function:** Determines whether two InputType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [InputType](#enum-inputtype) | Yes | - | Another InputType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Int64 <: LengthProp & Length

```cangjie
extend Int64 <: LengthProp & Length
```

**Functionality:** Extend Int64 as a subclass of LengthProp and Length.

**Extended Type:**

- Int64

**Extended Interface:**

- [LengthProp](#interface-lengthprop)
- [Length](#interface-length)

### prop px

```cangjie
public prop px: Length
```

**Functionality:** The length attribute in units of px.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop vp

```cangjie
public prop vp: Length
```

**Functionality:** The length attribute in units of vp.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop fp

```cangjie
public prop fp: Length
```

**Functionality:** The length attribute in units of fp.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop percent

```cangjie
public prop percent: Length
```

**Functionality:** Length attribute in percentage.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop lpx

```cangjie
public prop lpx: Length
```

**Functionality:** The length attribute in units of lpx.

**Type:**  [Length](#interface-length)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop value

```cangjie
public prop value: Float64
```

**Functionality:** The value of the length attribute.

**Type:**  Float64

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**Functionality:** The unit of the length attribute.

**Type:**  [LengthUnit](#enum-lengthunit)

**Read-Write Capability:** Read-only

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

## extend Int64 <: ResourceColor

```cangjie
extend Int64 <: ResourceColor
```

**Functionality:** Extends Int64 as a subtype of ResourceColor.

**Extended Type:**

- Int64

**Extended Interface:**

- [ResourceColor](#interface-resourcecolor)

### func toUInt32()

```cangjie
func toUInt32(): UInt32
```

**Functionality:** Converts to UInt32 color value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Return Value:**

| Type | Description |
|:-----|:-----------|
| UInt32 | UInt32 value of ResourceColor. |

## extend InteractionHand <: Equatable\<InteractionHand>

```cangjie
extend InteractionHand <: Equatable<InteractionHand>
```

**Function:** Extends InteractionHand to implement the Equatable\<InteractionHand> interface, providing equality and inequality comparison.

**Extended Type:**

- [InteractionHand](#enum-interactionhand)

**Extended Interface:**

- Equatable\<[InteractionHand](#enum-interactionhand)>

### operator func ==(InteractionHand)

```cangjie
public operator func ==(other: InteractionHand): Bool
```

**Function:** Determines whether two InteractionHand enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [InteractionHand](#enum-interactionhand) | Yes | - | Another InteractionHand enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(InteractionHand)

```cangjie
public operator func !=(other: InteractionHand): Bool
```

**Function:** Determines whether two InteractionHand enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 26.1.0

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [InteractionHand](#enum-interactionhand) | Yes | - | Another InteractionHand enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ItemAlign <: Equatable\<ItemAlign>

```cangjie
extend ItemAlign <: Equatable<ItemAlign>
```

**Function:** Extends ItemAlign to implement the Equatable\<ItemAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [ItemAlign](#enum-itemalign)

**Extended Interface:**

- Equatable\<[ItemAlign](#enum-itemalign)>

### operator func ==(ItemAlign)

```cangjie
public operator func ==(other: ItemAlign): Bool
```

**Function:** Determines whether two ItemAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[ItemAlign](#enum-itemalign)|Yes|-|Another ItemAlign enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ItemAlign)

```cangjie
public operator func !=(other: ItemAlign): Bool
```

**Function:** Determines whether two ItemAlign enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[ItemAlign](#enum-itemalign)|Yes|-|Another ItemAlign enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ItemState <: Equatable\<ItemState>

```cangjie
extend ItemState <: Equatable<ItemState>
```

**Function:** Extends ItemState to implement the Equatable\<ItemState> interface, providing equality and inequality comparison.

**Extended Type:**

- [ItemState](#enum-itemstate)

**Extended Interface:**

- Equatable\<[ItemState](#enum-itemstate)>

### operator func ==(ItemState)

```cangjie
public operator func ==(other: ItemState): Bool
```

**Function:** Determines whether two ItemState enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ItemState](#enum-itemstate)|Yes|-|Another ItemState enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ItemState)

```cangjie
public operator func !=(other: ItemState): Bool
```

**Function:** Determines whether two ItemState enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ItemState](#enum-itemstate)|Yes|-|Another ItemState enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend KeySource <: Equatable\<KeySource>

```cangjie
extend KeySource <: Equatable<KeySource>
```

**Function:** Extends KeySource to implement the Equatable\<KeySource> interface, providing equality and inequality comparison.

**Extended Type:**

- [KeySource](#enum-keysource)

**Extended Interface:**

- Equatable\<[KeySource](#enum-keysource)>

### operator func ==(KeySource)

```cangjie
public operator func ==(other: KeySource): Bool
```

**Function:** Determines whether two KeySource enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[KeySource](#enum-keysource)|Yes|-|Another KeySource enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise false.|

### operator func !=(KeySource)

```cangjie
public operator func !=(other: KeySource): Bool
```

**Function:** Determines whether two KeySource enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[KeySource](#enum-keysource)|Yes|-|Another KeySource enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise false.|

## extend KeyType <: Equatable\<KeyType>

```cangjie
extend KeyType <: Equatable<KeyType>
```

**Function:** Extends KeyType to implement the Equatable\<KeyType> interface, providing equality and inequality comparison.

**Extended Type:**

- [KeyType](#enum-keytype)

**Extended Interface:**

- Equatable\<[KeyType](#enum-keytype)>

### operator func ==(KeyType)

```cangjie
public operator func ==(other: KeyType): Bool
```

**Function:** Determines whether two KeyType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [KeyType](#enum-keytype) | Yes | - | Another KeyType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(KeyType)

```cangjie
public operator func !=(other: KeyType): Bool
```

**Function:** Determines whether two KeyType enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [KeyType](#enum-keytype) | Yes | - | Another KeyType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend LengthMetricsUnit <: Equatable\<LengthMetricsUnit>

```cangjie
extend LengthMetricsUnit <: Equatable<LengthMetricsUnit>
```

**Function:** Extends LengthMetricsUnit to implement the Equatable\<LengthMetricsUnit> interface, providing equality and inequality comparison.

**Extended Type:**

- [LengthMetricsUnit](#enum-lengthmetricsunit)

**Extended Interface:**

- Equatable\<[LengthMetricsUnit](#enum-lengthmetricsunit)>

### operator func ==(LengthMetricsUnit)

```cangjie
public operator func ==(other: LengthMetricsUnit): Bool
```

**Function:** Determines whether two LengthMetricsUnit enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [LengthMetricsUnit](#enum-lengthmetricsunit) | Yes | - | The other LengthMetricsUnit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(LengthMetricsUnit)

```cangjie
public operator func !=(other: LengthMetricsUnit): Bool
```

**Function:** Determines whether two LengthMetricsUnit enums are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [LengthMetricsUnit](#enum-lengthmetricsunit) | Yes | - | The other LengthMetricsUnit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend LengthUnit <: Equatable\<LengthUnit>

```cangjie
extend LengthUnit <: Equatable<LengthUnit>
```

**Function:** Extends LengthUnit to implement the Equatable\<LengthUnit> interface, providing equality and inequality comparison.

**Extended Type:**

- [LengthUnit](#enum-lengthunit)

**Extended Interface:**

- Equatable\<[LengthUnit](#enum-lengthunit)>

### operator func !=(LengthUnit)

```cangjie
public operator func !=(other: LengthUnit): Bool
```

**Function:** Inequality comparison operator.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [LengthUnit](#enum-lengthunit) | Yes | - | Another LengthUnit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if not equal. |

### operator func ==(LengthUnit)

```cangjie
public operator func ==(other: LengthUnit): Bool
```

**Function:** Equality comparison operator.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [LengthUnit](#enum-lengthunit) | Yes | - | Another LengthUnit enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if equal. |

## extend LineBreakStrategy <: Equatable\<LineBreakStrategy>

```cangjie
extend LineBreakStrategy <: Equatable<LineBreakStrategy>
```

**Function:** Extends LineBreakStrategy to implement the Equatable\<LineBreakStrategy> interface, providing equality and inequality comparison.

**Extended Type:**

- [LineBreakStrategy](#enum-linebreakstrategy)

**Extended Interface:**

- Equatable\<[LineBreakStrategy](#enum-linebreakstrategy)>

### operator func ==(LineBreakStrategy)

```cangjie
public operator func ==(other: LineBreakStrategy): Bool
```

**Description:** Determines whether two LineBreakStrategy enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [LineBreakStrategy](#enum-linebreakstrategy) | Yes | - | The other LineBreakStrategy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(LineBreakStrategy)

```cangjie
public operator func !=(other: LineBreakStrategy): Bool
```

**Description:** Determines whether two LineBreakStrategy enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [LineBreakStrategy](#enum-linebreakstrategy) | Yes | - | The other LineBreakStrategy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend LineCapStyle <: Equatable\<LineCapStyle>

```cangjie
extend LineCapStyle <: Equatable<LineCapStyle>
```

**Function:** Extends LineCapStyle to implement the Equatable\<LineCapStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [LineCapStyle](#enum-linecapstyle)

**Extended Interface:**

- Equatable\<[LineCapStyle](#enum-linecapstyle)>

### operator func ==(LineCapStyle)

```cangjie
public operator func ==(other: LineCapStyle): Bool
```

**Function:** Determines whether two LineCapStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[LineCapStyle](#enum-linecapstyle)|Yes|-|The other LineCapStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(LineCapStyle)

```cangjie
public operator func !=(other: LineCapStyle): Bool
```

**Function:** Determines whether two LineCapStyle enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[LineCapStyle](#enum-linecapstyle)|Yes|-|The other LineCapStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend LineJoinStyle <: Equatable\<LineJoinStyle>

```cangjie
extend LineJoinStyle <: Equatable<LineJoinStyle>
```

**Function:** Extends LineJoinStyle to implement the Equatable\<LineJoinStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [LineJoinStyle](#enum-linejoinstyle)

**Extended Interface:**

- Equatable\<[LineJoinStyle](#enum-linejoinstyle)>

### operator func ==(LineJoinStyle)

```cangjie
public operator func ==(other: LineJoinStyle): Bool
```

**Description:** Determines whether two LineJoinStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[LineJoinStyle](#enum-linejoinstyle)|Yes|-|Another LineJoinStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(LineJoinStyle)

```cangjie
public operator func !=(other: LineJoinStyle): Bool
```

**Description:** Determines whether two LineJoinStyle enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[LineJoinStyle](#enum-linejoinstyle)|Yes|-|Another LineJoinStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ListItemAlign <: Equatable\<ListItemAlign>

```cangjie
extend ListItemAlign <: Equatable<ListItemAlign>
```

**Function:** Extends ListItemAlign to implement the Equatable\<ListItemAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [ListItemAlign](#enum-listitemalign)

**Extended Interface:**

- Equatable\<[ListItemAlign](#enum-listitemalign)>

### operator func ==(ListItemAlign)

```cangjie
public operator func ==(other: ListItemAlign): Bool
```

**Function:** Determines whether two ListItemAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ListItemAlign](#enum-listitemalign) | Yes | - | Another ListItemAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ListItemAlign)

```cangjie
public operator func !=(other: ListItemAlign): Bool
```

**Function:** Determines whether two ListItemAlign enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ListItemAlign](#enum-listitemalign) | Yes | - | Another ListItemAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend MenuAlignType <: Equatable\<MenuAlignType>

```cangjie
extend MenuAlignType <: Equatable<MenuAlignType>
```

**Function:** Extends MenuAlignType to implement the Equatable\<MenuAlignType> interface, providing equality and inequality comparison.

**Extended Type:**

- [MenuAlignType](#enum-menualigntype)

**Extended Interface:**

- Equatable\<[MenuAlignType](#enum-menualigntype)>

### operator func ==(MenuAlignType)

```cangjie
public operator func ==(other: MenuAlignType): Bool
```

**Function:** Determines whether two MenuAlignType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MenuAlignType](#enum-menualigntype) | Yes | - | Another MenuAlignType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(MenuAlignType)

```cangjie
public operator func !=(other: MenuAlignType): Bool
```

**Function:** Determines whether two MenuAlignType enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MenuAlignType](#enum-menualigntype) | Yes | - | Another MenuAlignType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend MenuPolicy <: Equatable\<MenuPolicy>

```cangjie
extend MenuPolicy <: Equatable<MenuPolicy>
```

**Function:** Extends MenuPolicy to implement the Equatable\<MenuPolicy> interface, providing equality and inequality comparison.

**Extended Type:**

- [MenuPolicy](#enum-menupolicy)

**Extended Interface:**

- Equatable\<[MenuPolicy](#enum-menupolicy)>

### operator func ==(MenuPolicy)

```cangjie
public operator func ==(other: MenuPolicy): Bool
```

**Function:** Determines whether two MenuPolicy enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MenuPolicy](#enum-menupolicy) | Yes | - | The other MenuPolicy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(MenuPolicy)

```cangjie
public operator func !=(other: MenuPolicy): Bool
```

**Function:** Determines whether two MenuPolicy enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MenuPolicy](#enum-menupolicy) | Yes | - | The other MenuPolicy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend MixedMode <: Equatable\<MixedMode>

```cangjie
extend MixedMode <: Equatable<MixedMode>
```

**Function:** Extends MixedMode to implement the Equatable\<MixedMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [MixedMode](#enum-mixedmode)

**Extended Interface:**

- Equatable\<[MixedMode](#enum-mixedmode)>

### operator func ==(MixedMode)

```cangjie
public operator func ==(other: MixedMode): Bool
```

**Function:** Determines whether two MixedMode enums are equal.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[MixedMode](#enum-mixedmode)|Yes|-|The other MixedMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(MixedMode)

```cangjie
public operator func !=(other: MixedMode): Bool
```

**Function:** Determines whether two MixedMode enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[MixedMode](#enum-mixedmode)|Yes|-|The other MixedMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ModalTransition <: Equatable\<ModalTransition>

```cangjie
extend ModalTransition <: Equatable<ModalTransition>
```

**Function:** Extends ModalTransition to implement the Equatable\<ModalTransition> interface, providing equality and inequality comparison.

**Extended Type:**

- [ModalTransition](#enum-modaltransition)

**Extended Interface:**

- Equatable\<[ModalTransition](#enum-modaltransition)>

### operator func ==(ModalTransition)

```cangjie
public operator func ==(other: ModalTransition): Bool
```

**Function:** Checks if two enum values are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ModalTransition](#enum-modaltransition) | Yes | - | Another ModalTransition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if equal, otherwise false. |

### operator func !=(ModalTransition)

```cangjie
public operator func !=(other: ModalTransition): Bool
```

**Function:** Checks if two enum values are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [ModalTransition](#enum-modaltransition) | Yes | - | Another ModalTransition enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if not equal, otherwise false. |

## extend ModifierKey <: Equatable\<ModifierKey>

```cangjie
extend ModifierKey <: Equatable<ModifierKey>
```

**Function:** Extends ModifierKey to implement the Equatable\<ModifierKey> interface, providing equality and inequality comparison.

**Extended Type:**

- [ModifierKey](#enum-modifierkey)

**Extended Interface:**

- Equatable\<[ModifierKey](#enum-modifierkey)>

### operator func ==(ModifierKey)

```cangjie
public operator func ==(other: ModifierKey): Bool
```

**Function:** Determines whether two ModifierKey enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ModifierKey](#enum-modifierkey) | Yes | - | Another ModifierKey enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ModifierKey)

```cangjie
public operator func !=(other: ModifierKey): Bool
```

**Function:** Determines whether two ModifierKey enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ModifierKey](#enum-modifierkey) | Yes | - | Another ModifierKey enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend MouseAction <: Equatable\<MouseAction>

```cangjie
extend MouseAction <: Equatable<MouseAction>
```

**Function:** Extends MouseAction to implement the Equatable\<MouseAction> interface, providing equality and inequality comparison.

**Extended Type:**

- [MouseAction](#enum-mouseaction)

**Extended Interface:**

- Equatable\<[MouseAction](#enum-mouseaction)>

### operator func ==(MouseAction)

```cangjie
public operator func ==(other: MouseAction): Bool
```

**Description:** Determines whether two MouseAction enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MouseAction](#enum-mouseaction) | Yes | - | Another MouseAction enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(MouseAction)

```cangjie
public operator func !=(other: MouseAction): Bool
```

**Description:** Determines whether two MouseAction enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [MouseAction](#enum-mouseaction) | Yes | - | Another MouseAction enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend MouseButton <: Equatable\<MouseButton>

```cangjie
extend MouseButton <: Equatable<MouseButton>
```

**Function:** Extends MouseButton to implement the Equatable\<MouseButton> interface, providing equality and inequality comparison.

**Extended Type:**

- [MouseButton](#enum-mousebutton)

**Extended Interface:**

- Equatable\<[MouseButton](#enum-mousebutton)>

### operator func ==(MouseButton)

```cangjie
public operator func ==(other: MouseButton): Bool
```

**Function:** Determines whether two MouseButton enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[MouseButton](#enum-mousebutton)|Yes|-|The other MouseButton enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(MouseButton)

```cangjie
public operator func !=(other: MouseButton): Bool
```

**Function:** Determines whether two MouseButton enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[MouseButton](#enum-mousebutton)|Yes|-|The other MouseButton enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend NavigationType <: Equatable\<NavigationType>

```cangjie
extend NavigationType <: Equatable<NavigationType>
```

**Function:** Extends NavigationType to implement the Equatable\<NavigationType> interface, providing equality and inequality comparison.

**Extended Type:**

- [NavigationType](#enum-navigationtype)

**Extended Interface:**

- Equatable\<[NavigationType](#enum-navigationtype)>

### operator func ==(NavigationType)

```cangjie
public operator func ==(other: NavigationType): Bool
```

**Function:** Determines whether two NavigationType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[NavigationType](#enum-navigationtype)|Yes|-|Another NavigationType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(NavigationType)

```cangjie
public operator func !=(other: NavigationType): Bool
```

**Function:** Determines whether two NavigationType enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[NavigationType](#enum-navigationtype)|Yes|-|Another NavigationType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend NestedScrollMode <: Equatable\<NestedScrollMode>

```cangjie
extend NestedScrollMode <: Equatable<NestedScrollMode>
```

**Function:** Extends NestedScrollMode to implement the Equatable\<NestedScrollMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [NestedScrollMode](#enum-nestedscrollmode)

**Extended Interface:**

- Equatable\<[NestedScrollMode](#enum-nestedscrollmode)>

### operator func ==(NestedScrollMode)

```cangjie
public operator func ==(other: NestedScrollMode): Bool
```

**Function:** Determines whether two NestedScrollMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[NestedScrollMode](#enum-nestedscrollmode)|Yes|-|Another NestedScrollMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(NestedScrollMode)

```cangjie
public operator func !=(other: NestedScrollMode): Bool
```

**Function:** Determines whether two NestedScrollMode enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[NestedScrollMode](#enum-nestedscrollmode)|Yes|-|Another NestedScrollMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend OptionWidthMode <: Equatable\<OptionWidthMode>

```cangjie
extend OptionWidthMode <: Equatable<OptionWidthMode>
```

**Function:** Extends OptionWidthMode to implement the Equatable\<OptionWidthMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [OptionWidthMode](#enum-optionwidthmode)

**Extended Interface:**

- Equatable\<[OptionWidthMode](#enum-optionwidthmode)>

### operator func ==(OptionWidthMode)

```cangjie
public operator func ==(other: OptionWidthMode): Bool
```

**Function:** Determines whether two OptionWidthMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [OptionWidthMode](#enum-optionwidthmode) | Yes | - | Another OptionWidthMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(OptionWidthMode)

```cangjie
public operator func !=(other: OptionWidthMode): Bool
```

**Function:** Determines whether two OptionWidthMode enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [OptionWidthMode](#enum-optionwidthmode) | Yes | - | Another OptionWidthMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend PanDirection <: Equatable\<PanDirection>

```cangjie
extend PanDirection <: Equatable<PanDirection>
```

**Function:** Extends PanDirection to implement the Equatable\<PanDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [PanDirection](#enum-pandirection)

**Extended Interface:**

- Equatable\<[PanDirection](#enum-pandirection)>

### operator func ==(PanDirection)

```cangjie
public operator func ==(other: PanDirection): Bool
```

**Function:** Determines whether two PanDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [PanDirection](#enum-pandirection) | Yes | - | The other PanDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(PanDirection)

```cangjie
public operator func !=(other: PanDirection): Bool
```

**Function:** Determines whether two PanDirection enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [PanDirection](#enum-pandirection) | Yes | - | The other PanDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Placement <: Equatable\<Placement>

```cangjie
extend Placement <: Equatable<Placement>
```

**Function:** Extends Placement to implement the Equatable\<Placement> interface, providing equality and inequality comparison.

**Extended Type:**

- [Placement](#enum-placement)

**Extended Interface:**

- Equatable\<[Placement](#enum-placement)>

### operator func ==(Placement)

```cangjie
public operator func ==(other: Placement): Bool
```

**Function:** Determines whether two Placement enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[Placement](#enum-placement)|Yes|-|Another Placement enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(Placement)

```cangjie
public operator func !=(other: Placement): Bool
```

**Function:** Determines whether two Placement enums are not equal.

**Parameters:**

|Parameter|Type|Mandatory|Default|Description|
|:---|:---|:---|:---|:---|
|other|[Placement](#enum-placement)|Yes|-|Another Placement enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend PlaybackSpeed <: Equatable\<PlaybackSpeed>

```cangjie
extend PlaybackSpeed <: Equatable<PlaybackSpeed>
```

**Function:** Extends PlaybackSpeed to implement the Equatable\<PlaybackSpeed> interface, providing equality and inequality comparison.

**Extended Type:**

- [PlaybackSpeed](#enum-playbackspeed)

**Extended Interface:**

- Equatable\<[PlaybackSpeed](#enum-playbackspeed)>

### operator func ==(PlaybackSpeed)

```cangjie
public operator func ==(other: PlaybackSpeed): Bool
```

**Function:** Determines whether two PlaybackSpeed enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [PlaybackSpeed](#enum-playbackspeed) | Yes | - | Another PlaybackSpeed enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(PlaybackSpeed)

```cangjie
public operator func !=(other: PlaybackSpeed): Bool
```

**Function:** Determines whether two PlaybackSpeed enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [PlaybackSpeed](#enum-playbackspeed) | Yes | - | Another PlaybackSpeed enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend PlayMode <: Equatable\<PlayMode>

```cangjie
extend PlayMode <: Equatable<PlayMode>
```

**Function:** Extends PlayMode to implement the Equatable\<PlayMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [PlayMode](#enum-playmode)

**Extended Interface:**

- Equatable\<[PlayMode](#enum-playmode)>

### operator func ==(PlayMode)

```cangjie
public operator func ==(other: PlayMode): Bool
```

**Function:** Determines whether two PlayMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[PlayMode](#enum-playmode)|Yes|-|The other PlayMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(PlayMode)

```cangjie
public operator func !=(other: PlayMode): Bool
```

**Function:** Determines whether two PlayMode enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[PlayMode](#enum-playmode)|Yes|-|The other PlayMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ProgressType <: Equatable\<ProgressType>

```cangjie
extend ProgressType <: Equatable<ProgressType>
```

**Function:** Extends ProgressType to implement the Equatable\<ProgressType> interface, providing equality and inequality comparison.

**Extended Type:**

- [ProgressType](#enum-progresstype)

**Extended Interface:**

- Equatable\<[ProgressType](#enum-progresstype)>

### operator func ==(ProgressType)

```cangjie
public operator func ==(other: ProgressType): Bool
```

**Function:** Determines whether two ProgressType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ProgressType](#enum-progresstype)|Yes|-|The other ProgressType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ProgressType)

```cangjie
public operator func !=(other: ProgressType): Bool
```

**Function:** Determines whether two ProgressType enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ProgressType](#enum-progresstype)|Yes|-|The other ProgressType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend RefreshStatus <: Equatable\<RefreshStatus>

```cangjie
extend RefreshStatus <: Equatable<RefreshStatus>
```

**Function:** Extends RefreshStatus to implement the Equatable\<RefreshStatus> interface, providing equality and inequality comparison.

**Extended Type:**

- [RefreshStatus](#enum-refreshstatus)

**Extended Interface:**

- Equatable\<[RefreshStatus](#enum-refreshstatus)>

### operator func ==(RefreshStatus)

```cangjie
public operator func ==(other: RefreshStatus): Bool
```

**Function:** Determines whether two RefreshStatus enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[RefreshStatus](#enum-refreshstatus)|Yes|-|Another RefreshStatus enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(RefreshStatus)

```cangjie
public operator func !=(other: RefreshStatus): Bool
```

**Function:** Determines whether two RefreshStatus enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[RefreshStatus](#enum-refreshstatus)|Yes|-|Another RefreshStatus enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend RenderFit <: Equatable\<RenderFit>

```cangjie
extend RenderFit <: Equatable<RenderFit>
```

**Function:** Extends RenderFit to implement the Equatable\<RenderFit> interface, providing equality and inequality comparison.

**Extended Type:**

- [RenderFit](#enum-renderfit)

**Extended Interface:**

- Equatable\<[RenderFit](#enum-renderfit)>

### operator func ==(RenderFit)

```cangjie
public operator func ==(other: RenderFit): Bool
```

**Function:** Determines whether two RenderFit enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[RenderFit](#enum-renderfit)|Yes|-|The other RenderFit enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(RenderFit)

```cangjie
public operator func !=(other: RenderFit): Bool
```

**Function:** Determines whether two RenderFit enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[RenderFit](#enum-renderfit)|Yes|-|The other RenderFit enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend Repetition <: Equatable\<Repetition>

```cangjie
extend Repetition <: Equatable<Repetition>
```

**Function:** Extends Repetition to implement the Equatable\<Repetition> interface, providing equality and inequality comparison.

**Extended Type:**

- [Repetition](#enum-repetition)

**Extended Interface:**

- Equatable\<[Repetition](#enum-repetition)>

### operator func ==(Repetition)

```cangjie
public operator func ==(other: Repetition): Bool
```

**Description:** Determines whether two Repetition enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Repetition](#enum-repetition)|Yes|-|Another Repetition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(Repetition)

```cangjie
public operator func !=(other: Repetition): Bool
```

**Description:** Determines whether two Repetition enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Repetition](#enum-repetition)|Yes|-|Another Repetition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ResponseType <: Equatable\<ResponseType>

```cangjie
extend ResponseType <: Equatable<ResponseType>
```

**Function:** Extends ResponseType to implement the Equatable\<ResponseType> interface, providing equality and inequality comparison.

**Extended Type:**

- [ResponseType](#enum-responsetype)

**Extended Interface:**

- Equatable\<[ResponseType](#enum-responsetype)>

### operator func ==(ResponseType)

```cangjie
public operator func ==(other: ResponseType): Bool
```

**Function:** Determines whether two ResponseType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ResponseType](#enum-responsetype) | Yes | - | Another ResponseType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ResponseType)

```cangjie
public operator func !=(other: ResponseType): Bool
```

**Function:** Determines whether two ResponseType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ResponseType](#enum-responsetype) | Yes | - | Another ResponseType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend RichEditorDeleteDirection <: Equatable\<RichEditorDeleteDirection>

```cangjie
extend RichEditorDeleteDirection <: Equatable<RichEditorDeleteDirection>
```

**Function:** Extends RichEditorDeleteDirection to implement the Equatable\<RichEditorDeleteDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [RichEditorDeleteDirection](#enum-richeditordeletedirection)

**Extended Interface:**

- Equatable\<[RichEditorDeleteDirection](#enum-richeditordeletedirection)>

### operator func ==(RichEditorDeleteDirection)

```cangjie
public operator func ==(other: RichEditorDeleteDirection): Bool
```

**Function:** Determines whether two RichEditorDeleteDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [RichEditorDeleteDirection](#enum-richeditordeletedirection) | Yes | - | Another RichEditorDeleteDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(RichEditorDeleteDirection)

```cangjie
public operator func !=(other: RichEditorDeleteDirection): Bool
```

**Function:** Determines whether two RichEditorDeleteDirection enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [RichEditorDeleteDirection](#enum-richeditordeletedirection) | Yes | - | Another RichEditorDeleteDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend RichEditorSpanType <: Equatable\<RichEditorSpanType>

```cangjie
extend RichEditorSpanType <: Equatable<RichEditorSpanType>
```

**Function:** Extends RichEditorSpanType to implement the Equatable\<RichEditorSpanType> interface, providing equality and inequality comparison.

**Extended Type:**

- [RichEditorSpanType](#enum-richeditorspantype)

**Extended Interface:**

- Equatable\<[RichEditorSpanType](#enum-richeditorspantype)>

### operator func ==(RichEditorSpanType)

```cangjie
public operator func ==(other: RichEditorSpanType): Bool
```

**Function:** Determines whether two RichEditorSpanType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [RichEditorSpanType](#enum-richeditorspantype) | Yes | - | Another RichEditorSpanType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(RichEditorSpanType)

```cangjie
public operator func !=(other: RichEditorSpanType): Bool
```

**Function:** Determines whether two RichEditorSpanType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [RichEditorSpanType](#enum-richeditorspantype) | Yes | - | Another RichEditorSpanType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend SafeAreaEdge <: Equatable\<SafeAreaEdge>

```cangjie
extend SafeAreaEdge <: Equatable<SafeAreaEdge>
```

**Function:** Extends SafeAreaEdge to implement the Equatable\<SafeAreaEdge> interface, providing equality and inequality comparison.

**Extended Type:**

- [SafeAreaEdge](#enum-safeareaedge)

**Extended Interface:**

- Equatable\<[SafeAreaEdge](#enum-safeareaedge)>

### operator func ==(SafeAreaEdge)

```cangjie
public operator func ==(other: SafeAreaEdge): Bool
```

**Function:** Determines whether two SafeAreaEdge enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SafeAreaEdge](#enum-safeareaedge)|Yes|-|Another SafeAreaEdge enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SafeAreaEdge)

```cangjie
public operator func !=(other: SafeAreaEdge): Bool
```

**Function:** Determines whether two SafeAreaEdge enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SafeAreaEdge](#enum-safeareaedge)|Yes|-|Another SafeAreaEdge enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SafeAreaType <: Equatable\<SafeAreaType>

```cangjie
extend SafeAreaType <: Equatable<SafeAreaType>
```

**Function:** Extends SafeAreaType to implement the Equatable\<SafeAreaType> interface, providing equality and inequality comparison.

**Extended Type:**

- [SafeAreaType](#enum-safeareatype)

**Extended Interface:**

- Equatable\<[SafeAreaType](#enum-safeareatype)>

### operator func ==(SafeAreaType)

```cangjie
public operator func ==(other: SafeAreaType): Bool
```

**Description:** Determines whether two SafeAreaType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SafeAreaType](#enum-safeareatype)|Yes|-|Another SafeAreaType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SafeAreaType)

```cangjie
public operator func !=(other: SafeAreaType): Bool
```

**Description:** Determines whether two SafeAreaType enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SafeAreaType](#enum-safeareatype)|Yes|-|Another SafeAreaType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ScrollBarDirection <: Equatable\<ScrollBarDirection>

```cangjie
extend ScrollBarDirection <: Equatable<ScrollBarDirection>
```

**Function:** Extends ScrollBarDirection to implement the Equatable\<ScrollBarDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [ScrollBarDirection](#enum-scrollbardirection)

**Extended Interface:**

- Equatable\<[ScrollBarDirection](#enum-scrollbardirection)>

### operator func ==(ScrollBarDirection)

```cangjie
public operator func ==(other: ScrollBarDirection): Bool
```

**Description:** Determines whether two ScrollBarDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollBarDirection](#enum-scrollbardirection) | Yes | - | The other ScrollBarDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are equal, otherwise false. |

### operator func !=(ScrollBarDirection)

```cangjie
public operator func !=(other: ScrollBarDirection): Bool
```

**Description:** Determines whether two ScrollBarDirection enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollBarDirection](#enum-scrollbardirection) | Yes | - | The other ScrollBarDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are not equal, otherwise false. |

## extend ScrollDirection <: Equatable\<ScrollDirection>

```cangjie
extend ScrollDirection <: Equatable<ScrollDirection>
```

**Function:** Extends ScrollDirection to implement the Equatable\<ScrollDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [ScrollDirection](#enum-scrolldirection)

**Extended Interface:**

- Equatable\<[ScrollDirection](#enum-scrolldirection)>

### operator func ==(ScrollDirection)

```cangjie
public operator func ==(other: ScrollDirection): Bool
```

**Description:** Determines whether two ScrollDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollDirection](#enum-scrolldirection) | Yes | - | The other ScrollDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are equal, otherwise false. |

### operator func !=(ScrollDirection)

```cangjie
public operator func !=(other: ScrollDirection): Bool
```

**Description:** Determines whether two ScrollDirection enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollDirection](#enum-scrolldirection) | Yes | - | The other ScrollDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the enums are not equal, otherwise false. |

## extend ScrollSizeMode <: Equatable\<ScrollSizeMode>

```cangjie
extend ScrollSizeMode <: Equatable<ScrollSizeMode>
```

**Function:** Extends ScrollSizeMode to implement the Equatable\<ScrollSizeMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [ScrollSizeMode](#enum-scrollsizemode)

**Extended Interface:**

- Equatable\<[ScrollSizeMode](#enum-scrollsizemode)>

### operator func ==(ScrollSizeMode)

```cangjie
public operator func ==(other: ScrollSizeMode): Bool
```

**Function:** Determines whether two ScrollSizeMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[ScrollSizeMode](./cj-common-types.md#enum-scrollsizemode)|Yes|-|Another ScrollSizeMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise false.|

### operator func !=(ScrollSizeMode)

```cangjie
public operator func !=(other: ScrollSizeMode): Bool
```

**Function:** Determines whether two ScrollSizeMode enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[ScrollSizeMode](./cj-common-types.md#enum-scrollsizemode)|Yes|-|Another ScrollSizeMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise false.|

## extend ScrollSource <: Equatable\<ScrollSource>

```cangjie
extend ScrollSource <: Equatable<ScrollSource>
```

**Function:** Extends ScrollSource to implement the Equatable\<ScrollSource> interface, providing equality and inequality comparison.

**Extended Type:**

- [ScrollSource](#enum-scrollsource)

**Extended Interface:**

- Equatable\<[ScrollSource](#enum-scrollsource)>

### operator func ==(ScrollSource)

```cangjie
public operator func ==(other: ScrollSource): Bool
```

**Description:** Determines whether two ScrollSource enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ScrollSource](#enum-scrollsource)|Yes|-|Another ScrollSource enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ScrollSource)

```cangjie
public operator func !=(other: ScrollSource): Bool
```

**Description:** Determines whether two ScrollSource enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ScrollSource](#enum-scrollsource)|Yes|-|Another ScrollSource enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend ScrollState <: Equatable\<ScrollState>

```cangjie
extend ScrollState <: Equatable<ScrollState>
```

**Function:** Extends ScrollState to implement the Equatable\<ScrollState> interface, providing equality and inequality comparison.

**Extended Type:**

- [ScrollState](#enum-scrollstate)

**Extended Interface:**

- Equatable\<[ScrollState](#enum-scrollstate)>

### operator func ==(ScrollState)

```cangjie
public operator func ==(other: ScrollState): Bool
```

**Function:** Determines whether two ScrollState enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollState](#enum-scrollstate) | Yes | - | The other ScrollState enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are equal; otherwise, returns `false`. |

### operator func !=(ScrollState)

```cangjie
public operator func !=(other: ScrollState): Bool
```

**Function:** Determines whether two ScrollState enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ScrollState](#enum-scrollstate) | Yes | - | The other ScrollState enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are not equal; otherwise, returns `false`. |

## extend SeekMode <: Equatable\<SeekMode>

```cangjie
extend SeekMode <: Equatable<SeekMode>
```

**Function:** Extends SeekMode to implement the Equatable\<SeekMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [SeekMode](#enum-seekmode)

**Extended Interface:**

- Equatable\<[SeekMode](#enum-seekmode)>

### operator func ==(SeekMode)

```cangjie
public operator func ==(other: SeekMode): Bool
```

**Function:** Determines whether two SeekMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|Yes|-|Another SeekMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SeekMode)

```cangjie
public operator func !=(other: SeekMode): Bool
```

**Function:** Determines whether two SeekMode enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|Yes|-|Another SeekMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SelectStatus <: Equatable\<SelectStatus>

```cangjie
extend SelectStatus <: Equatable<SelectStatus>
```

**Function:** Extends SelectStatus to implement the Equatable\<SelectStatus> interface, providing equality and inequality comparison.

**Extended Type:**

- [SelectStatus](#enum-selectstatus)

**Extended Interface:**

- Equatable\<[SelectStatus](#enum-selectstatus)>

### operator func ==(SelectStatus)

```cangjie
public operator func ==(other: SelectStatus): Bool
```

**Function:** Determines whether two SelectStatus enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SelectStatus](#enum-selectstatus) | Yes | - | Another SelectStatus enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(SelectStatus)

```cangjie
public operator func !=(other: SelectStatus): Bool
```

**Function:** Determines whether two SelectStatus enums are not equal.

**Parameters:**

| Name | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SelectStatus](#enum-selectstatus) | Yes | - | Another SelectStatus enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ShadowStyle <: Equatable\<ShadowStyle>

```cangjie
extend ShadowStyle <: Equatable<ShadowStyle>
```

**Function:** Extends ShadowStyle to implement the Equatable\<ShadowStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [ShadowStyle](#enum-shadowstyle)

**Extended Interface:**

- Equatable\<[ShadowStyle](#enum-shadowstyle)>

### operator func ==(ShadowStyle)

```cangjie
public operator func ==(other: ShadowStyle): Bool
```

**Function:** Determines whether two ShadowStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ShadowStyle](#enum-shadowstyle) | Yes | - | Another ShadowStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ShadowStyle)

```cangjie
public operator func !=(other: ShadowStyle): Bool
```

**Function:** Determines whether two ShadowStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ShadowStyle](#enum-shadowstyle) | Yes | - | Another ShadowStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ShadowType <: Equatable\<ShadowType>

```cangjie
extend ShadowType <: Equatable<ShadowType>
```

**Function:** Extends ShadowType to implement the Equatable\<ShadowType> interface, providing equality and inequality comparison.

**Extended Type:**

- [ShadowType](#enum-shadowtype)

**Extended Interface:**

- Equatable\<[ShadowType](#enum-shadowtype)>

### operator func ==(ShadowType)

```cangjie
public operator func ==(other: ShadowType): Bool
```

**Description:** Determines whether two ShadowType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ShadowType](#enum-shadowtype)|Yes|-|Another ShadowType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ShadowType)

```cangjie
public operator func !=(other: ShadowType): Bool
```

**Description:** Determines whether two ShadowType enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ShadowType](#enum-shadowtype)|Yes|-|Another ShadowType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SharedTransitionEffectType <: Equatable\<SharedTransitionEffectType>

```cangjie
extend SharedTransitionEffectType <: Equatable<SharedTransitionEffectType>
```

**Function:** Extends SharedTransitionEffectType to implement the Equatable\<SharedTransitionEffectType> interface, providing equality and inequality comparison.

**Extended Type:**

- [SharedTransitionEffectType](#enum-sharedtransitioneffecttype)

**Extended Interface:**

- Equatable\<[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)>

### operator func ==(SharedTransitionEffectType)

```cangjie
public operator func ==(other: SharedTransitionEffectType): Bool
```

**Function:** Determines whether two SharedTransitionEffectType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SharedTransitionEffectType](#enum-sharedtransitioneffecttype) | Yes | - | The other SharedTransitionEffectType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are equal; otherwise, returns `false`. |

### operator func !=(SharedTransitionEffectType)

```cangjie
public operator func !=(other: SharedTransitionEffectType): Bool
```

**Function:** Determines whether two SharedTransitionEffectType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SharedTransitionEffectType](#enum-sharedtransitioneffecttype) | Yes | - | The other SharedTransitionEffectType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are not equal; otherwise, returns `false`. |

## extend SheetMode <: Equatable\<SheetMode>

```cangjie
extend SheetMode <: Equatable<SheetMode>
```

**Function:** Extends SheetMode to implement the Equatable\<SheetMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [SheetMode](#enum-sheetmode)

**Extended Interface:**

- Equatable\<[SheetMode](#enum-sheetmode)>

### operator func ==(SheetMode)

```cangjie
public operator func ==(other: SheetMode): Bool
```

**Function:** Determines whether two SheetMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetMode](#enum-sheetmode)|Yes|-|Another SheetMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise false.|

### operator func !=(SheetMode)

```cangjie
public operator func !=(other: SheetMode): Bool
```

**Function:** Determines whether two SheetMode enums are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetMode](#enum-sheetmode)|Yes|-|Another SheetMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise false.|

## extend SheetSize <: Equatable\<SheetSize>

```cangjie
extend SheetSize <: Equatable<SheetSize>
```

**Function:** Extends SheetSize to implement the Equatable\<SheetSize> interface, providing equality and inequality comparison.

**Extended Type:**

- [SheetSize](#enum-sheetsize)

**Extended Interface:**

- Equatable\<[SheetSize](#enum-sheetsize)>

### operator func ==(SheetSize)

```cangjie
public operator func ==(other: SheetSize): Bool
```

**Function:** Determines whether two enum values are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetSize](#enum-sheetsize)|Yes|-|Another SheetSize enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise false.|

### operator func !=(SheetSize)

```cangjie
public operator func !=(other: SheetSize): Bool
```

**Function:** Determines whether two enum values are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetSize](#enum-sheetsize)|Yes|-|Another SheetSize enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise false.|

## extend SheetType <: Equatable\<SheetType>

```cangjie
extend SheetType <: Equatable<SheetType>
```

**Function:** Extends SheetType to implement the Equatable\<SheetType> interface, providing equality and inequality comparison.

**Extended Type:**

- [SheetType](#enum-sheettype)

**Extended Interface:**

- Equatable\<[SheetType](#enum-sheettype)>

### operator func ==(SheetType)

```cangjie
public operator func ==(other: SheetType): Bool
```

**Function:** Determines whether two enum values are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetType](#enum-sheettype)|Yes|-|Another SheetType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise false.|

### operator func !=(SheetType)

```cangjie
public operator func !=(other: SheetType): Bool
```

**Function:** Determines whether two enum values are not equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SheetType](#enum-sheettype)|Yes|-|Another SheetType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise false.|

## extend SideBarContainerType <: Equatable\<SideBarContainerType>

```cangjie
extend SideBarContainerType <: Equatable<SideBarContainerType>
```

**Function:** Extends SideBarContainerType to implement the Equatable\<SideBarContainerType> interface, providing equality and inequality comparison.

**Extended Type:**

- [SideBarContainerType](#enum-sidebarcontainertype)

**Extended Interface:**

- Equatable\<[SideBarContainerType](#enum-sidebarcontainertype)>

### operator func ==(SideBarContainerType)

```cangjie
public operator func ==(other: SideBarContainerType): Bool
```

**Function:** Determines whether two SideBarContainerType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SideBarContainerType](#enum-sidebarcontainertype)|Yes|-|The other SideBarContainerType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SideBarContainerType)

```cangjie
public operator func !=(other: SideBarContainerType): Bool
```

**Function:** Determines whether two SideBarContainerType enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SideBarContainerType](#enum-sidebarcontainertype)|Yes|-|The other SideBarContainerType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SideBarPosition <: Equatable\<SideBarPosition>

```cangjie
extend SideBarPosition <: Equatable<SideBarPosition>
```

**Function:** Extends SideBarPosition to implement the Equatable\<SideBarPosition> interface, providing equality and inequality comparison.

**Extended Type:**

- [SideBarPosition](#enum-sidebarposition)

**Extended Interface:**

- Equatable\<[SideBarPosition](#enum-sidebarposition)>

### operator func ==(SideBarPosition)

```cangjie
public operator func ==(other: SideBarPosition): Bool
```

**Function:** Determines whether two SideBarPosition enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SideBarPosition](#enum-sidebarposition)|Yes|-|The other SideBarPosition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SideBarPosition)

```cangjie
public operator func !=(other: SideBarPosition): Bool
```

**Function:** Determines whether two SideBarPosition enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SideBarPosition](#enum-sidebarposition)|Yes|-|The other SideBarPosition enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SliderChangeMode <: Equatable\<SliderChangeMode>

```cangjie
extend SliderChangeMode <: Equatable<SliderChangeMode>
```

**Function:** Extends SliderChangeMode to implement the Equatable\<SliderChangeMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [SliderChangeMode](#enum-sliderchangemode)

**Extended Interface:**

- Equatable\<[SliderChangeMode](#enum-sliderchangemode)>

### operator func ==(SliderChangeMode)

```cangjie
public operator func ==(other: SliderChangeMode): Bool
```

**Function:** Determines whether two SliderChangeMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SliderChangeMode](#enum-sliderchangemode) | Yes | - | Another SliderChangeMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(SliderChangeMode)

```cangjie
public operator func !=(other: SliderChangeMode): Bool
```

**Function:** Determines whether two SliderChangeMode enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SliderChangeMode](#enum-sliderchangemode) | Yes | - | Another SliderChangeMode enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend SliderStyle <: Equatable\<SliderStyle>

```cangjie
extend SliderStyle <: Equatable<SliderStyle>
```

**Function:** Extends SliderStyle to implement the Equatable\<SliderStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [SliderStyle](#enum-sliderstyle)

**Extended Interface:**

- Equatable\<[SliderStyle](#enum-sliderstyle)>

### operator func ==(SliderStyle)

```cangjie
public operator func ==(other: SliderStyle): Bool
```

**Description:** Determines whether two SliderStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SliderStyle](#enum-sliderstyle) | Yes | - | Another SliderStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(SliderStyle)

```cangjie
public operator func !=(other: SliderStyle): Bool
```

**Description:** Determines whether two SliderStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SliderStyle](#enum-sliderstyle) | Yes | - | Another SliderStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend SourceTool <: Equatable\<SourceTool>

```cangjie
extend SourceTool <: Equatable<SourceTool>
```

**Function:** Extends SourceTool to implement the Equatable\<SourceTool> interface, providing equality and inequality comparison.

**Extended Type:**

- [SourceTool](#enum-sourcetool)

**Extended Interface:**

- Equatable\<[SourceTool](#enum-sourcetool)>

### operator func ==(SourceTool)

```cangjie
public operator func ==(other: SourceTool): Bool
```

**Description:** Determines whether two SourceTool enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SourceTool](#enum-sourcetool)|Yes|-|Another SourceTool enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SourceTool)

```cangjie
public operator func !=(other: SourceTool): Bool
```

**Description:** Determines whether two SourceTool enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SourceTool](#enum-sourcetool)|Yes|-|Another SourceTool enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend SourceType <: Equatable\<SourceType>

```cangjie
extend SourceType <: Equatable<SourceType>
```

**Function:** Extends SourceType to implement the Equatable\<SourceType> interface, providing equality and inequality comparison.

**Extended Type:**

- [SourceType](#enum-sourcetype)

**Extended Interface:**

- Equatable\<[SourceType](#enum-sourcetype)>

### operator func ==(SourceType)

```cangjie
public operator func ==(other: SourceType): Bool
```

**Function:** Determines whether two SourceType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SourceType](#enum-sourcetype)|Yes|-|The other SourceType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SourceType)

```cangjie
public operator func !=(other: SourceType): Bool
```

**Function:** Determines whether two SourceType enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[SourceType](#enum-sourcetype)|Yes|-|The other SourceType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend StickyStyle <: Equatable\<StickyStyle>

```cangjie
extend StickyStyle <: Equatable<StickyStyle>
```

**Function:** Extends StickyStyle to implement the Equatable\<StickyStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [StickyStyle](#enum-stickystyle)

**Extended Interface:**

- Equatable\<[StickyStyle](#enum-stickystyle)>

### operator func ==(StickyStyle)

```cangjie
public operator func ==(other: StickyStyle): Bool
```

**Function:** Determines whether two StickyStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [StickyStyle](#enum-stickystyle) | Yes | - | Another StickyStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(StickyStyle)

```cangjie
public operator func !=(other: StickyStyle): Bool
```

**Function:** Determines whether two StickyStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [StickyStyle](#enum-stickystyle) | Yes | - | Another StickyStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend String <: ResourceStr

```cangjie
extend String <: ResourceStr
```

**Function:** Extends String to implement the ResourceStr interface.

**Extended Type:**

- String

**Extended Interface:**

- [ResourceStr](#interface-resourcestr)

## extend SwipeDirection <: Equatable\<SwipeDirection>

```cangjie
extend SwipeDirection <: Equatable<SwipeDirection>
```

**Function:** Extends SwipeDirection to implement the Equatable\<SwipeDirection> interface, providing equality and inequality comparison.

**Extended Type:**

- [SwipeDirection](#enum-swipedirection)

**Extended Interface:**

- Equatable\<[SwipeDirection](#enum-swipedirection)>

### operator func ==(SwipeDirection)

```cangjie
public operator func ==(other: SwipeDirection): Bool
```

**Function:** Determines whether two SwipeDirection enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SwipeDirection](#enum-swipedirection) | Yes | - | The other SwipeDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(SwipeDirection)

```cangjie
public operator func !=(other: SwipeDirection): Bool
```

**Function:** Determines whether two SwipeDirection enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SwipeDirection](#enum-swipedirection) | Yes | - | The other SwipeDirection enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend SwipeEdgeEffect <: Equatable\<SwipeEdgeEffect>

```cangjie
extend SwipeEdgeEffect <: Equatable<SwipeEdgeEffect>
```

**Function:** Extends SwipeEdgeEffect to implement the Equatable\<SwipeEdgeEffect> interface, providing equality and inequality comparison.

**Extended Type:**

- [SwipeEdgeEffect](#enum-swipeedgeeffect)

**Extended Interface:**

- Equatable\<[SwipeEdgeEffect](#enum-swipeedgeeffect)>

### operator func ==(SwipeEdgeEffect)

```cangjie
public operator func ==(other: SwipeEdgeEffect): Bool
```

**Function:** Determines whether two SwipeEdgeEffect enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SwipeEdgeEffect](#enum-swipeedgeeffect) | Yes | - | The other SwipeEdgeEffect enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are equal; otherwise, returns `false`. |

### operator func !=(SwipeEdgeEffect)

```cangjie
public operator func !=(other: SwipeEdgeEffect): Bool
```

**Function:** Determines whether two SwipeEdgeEffect enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [SwipeEdgeEffect](#enum-swipeedgeeffect) | Yes | - | The other SwipeEdgeEffect enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns `true` if the two enums are not equal; otherwise, returns `false`. |

## extend SwiperDisplayMode <: Equatable\<SwiperDisplayMode>

```cangjie
extend SwiperDisplayMode <: Equatable<SwiperDisplayMode>
```

**Function:** Extends SwiperDisplayMode to implement the Equatable\<SwiperDisplayMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [SwiperDisplayMode](#enum-swiperdisplaymode)

**Extended Interface:**

- Equatable\<[SwiperDisplayMode](#enum-swiperdisplaymode)>

### operator func ==(SwiperDisplayMode)

```cangjie
public operator func ==(other: SwiperDisplayMode): Bool
```

**Function:** Determines whether two SwiperDisplayMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SwiperDisplayMode](#enum-swiperdisplaymode)|Yes|-|Another SwiperDisplayMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(SwiperDisplayMode)

```cangjie
public operator func !=(other: SwiperDisplayMode): Bool
```

**Function:** Determines whether two SwiperDisplayMode enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[SwiperDisplayMode](#enum-swiperdisplaymode)|Yes|-|Another SwiperDisplayMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend TextAlign <: Equatable\<TextAlign>

```cangjie
extend TextAlign <: Equatable<TextAlign>
```

**Function:** Extends TextAlign to implement the Equatable\<TextAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextAlign](#enum-textalign)

**Extended Interface:**

- Equatable\<[TextAlign](#enum-textalign)>

### operator func ==(TextAlign)

```cangjie
public operator func ==(other: TextAlign): Bool
```

**Description:** Determines whether two TextAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextAlign](#enum-textalign) | Yes | - | Another TextAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextAlign)

```cangjie
public operator func !=(other: TextAlign): Bool
```

**Description:** Determines whether two TextAlign enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextAlign](#enum-textalign) | Yes | - | Another TextAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TextAreaType <: Equatable\<TextAreaType>

```cangjie
extend TextAreaType <: Equatable<TextAreaType>
```

**Function:** Extends TextAreaType to implement the Equatable\<TextAreaType> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextAreaType](#enum-textareatype)

**Extended Interface:**

- Equatable\<[TextAreaType](#enum-textareatype)>

### operator func ==(TextAreaType)

```cangjie
public operator func ==(other: TextAreaType): Bool
```

**Function:** Compares two TextAreaType enums for equality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[TextAreaType](#enum-textareatype)|Yes|-|Another TextAreaType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are equal, otherwise false.|

### operator func !=(TextAreaType)

```cangjie
public operator func !=(other: TextAreaType): Bool
```

**Function:** Compares two TextAreaType enums for inequality.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[TextAreaType](#enum-textareatype)|Yes|-|Another TextAreaType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are not equal, otherwise false.|

## extend TextCase <: Equatable\<TextCase>

```cangjie
extend TextCase <: Equatable<TextCase>
```

**Function:** Extends TextCase to implement the Equatable\<TextCase> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextCase](#enum-textcase)

**Extended Interface:**

- Equatable\<[TextCase](#enum-textcase)>

### operator func ==(TextCase)

```cangjie
public operator func ==(other: TextCase): Bool
```

**Function:** Determines whether two TextCase enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextCase](#enum-textcase) | Yes | - | Another TextCase enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextCase)

```cangjie
public operator func !=(other: TextCase): Bool
```

**Function:** Determines whether two TextCase enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextCase](#enum-textcase) | Yes | - | Another TextCase enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TextContentStyle <: Equatable\<TextContentStyle>

```cangjie
extend TextContentStyle <: Equatable<TextContentStyle>
```

**Function:** Extends TextContentStyle to implement the Equatable\<TextContentStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextContentStyle](#enum-textcontentstyle)

**Extended Interface:**

- Equatable\<[TextContentStyle](#enum-textcontentstyle)>

### operator func ==(TextContentStyle)

```cangjie
public operator func ==(other: TextContentStyle): Bool
```

**Description:** Determines whether two TextContentStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextContentStyle](#enum-textcontentstyle) | Yes | - | The other TextContentStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextContentStyle)

```cangjie
public operator func !=(other: TextContentStyle): Bool
```

**Description:** Determines whether two TextContentStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextContentStyle](#enum-textcontentstyle) | Yes | - | The other TextContentStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TextDecorationStyle <: Equatable\<TextDecorationStyle>

```cangjie
extend TextDecorationStyle <: Equatable<TextDecorationStyle>
```

**Function:** Extends TextDecorationStyle to implement the Equatable\<TextDecorationStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextDecorationStyle](#enum-textdecorationstyle)

**Extended Interface:**

- Equatable\<[TextDecorationStyle](#enum-textdecorationstyle)>

### operator func ==(TextDecorationStyle)

```cangjie
public operator func ==(other: TextDecorationStyle): Bool
```

**Description:** Determines whether two TextDecorationStyle enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextDecorationStyle](#enum-textdecorationstyle) | Yes | - | The other TextDecorationStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextDecorationStyle)

```cangjie
public operator func !=(other: TextDecorationStyle): Bool
```

**Description:** Determines whether two TextDecorationStyle enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextDecorationStyle](#enum-textdecorationstyle) | Yes | - | The other TextDecorationStyle enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TextDecorationType <: Equatable\<TextDecorationType>

```cangjie
extend TextDecorationType <: Equatable<TextDecorationType>
```

**Function:** Extends TextDecorationType to implement the Equatable\<TextDecorationType> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextDecorationType](#enum-textdecorationtype)

**Extended Interface:**

- Equatable\<[TextDecorationType](#enum-textdecorationtype)>

### operator func ==(TextDecorationType)

```cangjie
public operator func ==(other: TextDecorationType): Bool
```

**Description:** Determines whether two TextDecorationType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[TextDecorationType](#enum-textdecorationtype)|Yes|-|Another TextDecorationType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(TextDecorationType)

```cangjie
public operator func !=(other: TextDecorationType): Bool
```

**Description:** Determines whether two TextDecorationType enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[TextDecorationType](#enum-textdecorationtype)|Yes|-|Another TextDecorationType enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend TextHeightAdaptivePolicy <: Equatable\<TextHeightAdaptivePolicy>

```cangjie
extend TextHeightAdaptivePolicy <: Equatable<TextHeightAdaptivePolicy>
```

**Function:** Extends TextHeightAdaptivePolicy to implement the Equatable\<TextHeightAdaptivePolicy> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)

**Extended Interface:**

- Equatable\<[TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)>

### operator func ==(TextHeightAdaptivePolicy)

```cangjie
public operator func ==(other: TextHeightAdaptivePolicy): Bool
```

**Function:** Determines whether two TextHeightAdaptivePolicy enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy) | Yes | - | The other TextHeightAdaptivePolicy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextHeightAdaptivePolicy)

```cangjie
public operator func !=(other: TextHeightAdaptivePolicy): Bool
```

**Function:** Determines whether two TextHeightAdaptivePolicy enums are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy) | Yes | - | The other TextHeightAdaptivePolicy enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TextInputStyle <: Equatable\<TextInputStyle>

```cangjie
extend TextInputStyle <: Equatable<TextInputStyle>
```

**Function:** Extends TextInputStyle to implement the Equatable\<TextInputStyle> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextInputStyle](#enum-textinputstyle)

**Extended Interface:**

- Equatable\<[TextInputStyle](#enum-textinputstyle)>

### operator func ==(TextInputStyle)

```cangjie
public operator func ==(other: TextInputStyle): Bool
```

**Function:** Compares two TextInputStyle enums for equality.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[TextInputStyle](#enum-textinputstyle)|Yes|-|Another TextInputStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are equal, otherwise false.|

### operator func !=(TextInputStyle)

```cangjie
public operator func !=(other: TextInputStyle): Bool
```

**Function:** Compares two TextInputStyle enums for inequality.

**Parameters:**

|Parameter|Type|Required|Default|Description|
|:---|:---|:---|:---|:---|
|other|[TextInputStyle](#enum-textinputstyle)|Yes|-|Another TextInputStyle enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the enums are not equal, otherwise false.|

## extend TextOverflow <: Equatable\<TextOverflow>

```cangjie
extend TextOverflow <: Equatable<TextOverflow>
```

**Function:** Extends TextOverflow to implement the Equatable\<TextOverflow> interface, providing equality and inequality comparison.

**Extended Type:**

- [TextOverflow](#enum-textoverflow)

**Extended Interface:**

- Equatable\<[TextOverflow](#enum-textoverflow)>

### operator func ==(TextOverflow)

```cangjie
public operator func ==(other: TextOverflow): Bool
```

**Description:** Determines whether two TextOverflow enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextOverflow](#enum-textoverflow) | Yes | - | Another TextOverflow enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TextOverflow)

```cangjie
public operator func !=(other: TextOverflow): Bool
```

**Description:** Determines whether two TextOverflow enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TextOverflow](#enum-textoverflow) | Yes | - | Another TextOverflow enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ThemeColorMode <: Equatable\<ThemeColorMode>

```cangjie
extend ThemeColorMode <: Equatable<ThemeColorMode>
```

**Function:** Extends ThemeColorMode to implement the Equatable\<ThemeColorMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [ThemeColorMode](#enum-themecolormode)

**Extended Interface:**

- Equatable\<[ThemeColorMode](#enum-themecolormode)>

### operator func ==(ThemeColorMode)

```cangjie
public operator func ==(other: ThemeColorMode): Bool
```

**Function:** Determines whether two ThemeColorMode enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ThemeColorMode](#enum-themecolormode)|Yes|-|Another ThemeColorMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(ThemeColorMode)

```cangjie
public operator func !=(other: ThemeColorMode): Bool
```

**Function:** Determines whether two ThemeColorMode enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[ThemeColorMode](#enum-themecolormode)|Yes|-|Another ThemeColorMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend TitleHeight <: Equatable\<TitleHeight>

```cangjie
extend TitleHeight <: Equatable<TitleHeight>
```

**Function:** Extends TitleHeight to implement the Equatable\<TitleHeight> interface, providing equality and inequality comparison.

**Extended Type:**

- [TitleHeight](#enum-titleheight)

**Extended Interface:**

- Equatable\<[TitleHeight](#enum-titleheight)>

### operator func ==(TitleHeight)

```cangjie
public operator func ==(other: TitleHeight): Bool
```

**Function:** Determines whether two TitleHeight enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [TitleHeight](#enum-titleheight) | Yes | - | The other TitleHeight enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TitleHeight)

```cangjie
public operator func !=(other: TitleHeight): Bool
```

**Function:** Determines whether two TitleHeight enums are not equal.

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
|:---|:---|:---|:---|:---|
| other | [TitleHeight](#enum-titleheight) | Yes | - | The other TitleHeight enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend ToggleType <: Equatable\<ToggleType>

```cangjie
extend ToggleType <: Equatable<ToggleType>
```

**Function:** Extends ToggleType to implement the Equatable\<ToggleType> interface, providing equality and inequality comparison.

**Extended Type:**

- [ToggleType](#enum-toggletype)

**Extended Interface:**

- Equatable\<[ToggleType](#enum-toggletype)>

### operator func ==(ToggleType)

```cangjie
public operator func ==(other: ToggleType): Bool
```

**Function:** Determines whether two ToggleType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ToggleType](#enum-toggletype) | Yes | - | Another ToggleType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(ToggleType)

```cangjie
public operator func !=(other: ToggleType): Bool
```

**Function:** Determines whether two ToggleType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [ToggleType](#enum-toggletype) | Yes | - | Another ToggleType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend TouchType <: Equatable\<TouchType>

```cangjie
extend TouchType <: Equatable<TouchType>
```

**Function:** Extends TouchType to implement the Equatable\<TouchType> interface, providing equality and inequality comparison.

**Extended Type:**

- [TouchType](#enum-touchtype)

**Extended Interface:**

- Equatable\<[TouchType](#enum-touchtype)>

### operator func ==(TouchType)

```cangjie
public operator func ==(other: TouchType): Bool
```

**Function:** Determines whether two TouchType enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TouchType](#enum-touchtype) | Yes | - | Another TouchType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(TouchType)

```cangjie
public operator func !=(other: TouchType): Bool
```

**Function:** Determines whether two TouchType enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [TouchType](#enum-touchtype) | Yes | - | Another TouchType enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend UInt32 <: ResourceColor

```cangjie
extend UInt32 <: ResourceColor
```

**Functionality:** Extends UInt32 as a subtype of ResourceColor.

**Extended Type:**

- UInt32

**Extended Interface:**

- [ResourceColor](#interface-resourcecolor)

### func toUInt32()

```cangjie
func toUInt32(): UInt32
```

**Functionality:** Converts to UInt32 color value.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Return Value:**

| Type | Description |
|:-----|:-----------|
| UInt32 | UInt32 value of ResourceColor. |

## extend VerticalAlign <: Equatable\<VerticalAlign>

```cangjie
extend VerticalAlign <: Equatable<VerticalAlign>
```

**Function:** Extends VerticalAlign to implement the Equatable\<VerticalAlign> interface, providing equality and inequality comparison.

**Extended Type:**

- [VerticalAlign](#enum-verticalalign)

**Extended Interface:**

- Equatable\<[VerticalAlign](#enum-verticalalign)>

### operator func ==(VerticalAlign)

```cangjie
public operator func ==(other: VerticalAlign): Bool
```

**Function:** Determines whether two VerticalAlign enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [VerticalAlign](#enum-verticalalign) | Yes | - | Another VerticalAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(VerticalAlign)

```cangjie
public operator func !=(other: VerticalAlign): Bool
```

**Function:** Determines whether two VerticalAlign enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [VerticalAlign](#enum-verticalalign) | Yes | - | Another VerticalAlign enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend Visibility <: Equatable\<Visibility>

```cangjie
extend Visibility <: Equatable<Visibility>
```

**Function:** Extends Visibility to implement the Equatable\<Visibility> interface, providing equality and inequality comparison.

**Extended Type:**

- [Visibility](#enum-visibility)

**Extended Interface:**

- Equatable\<[Visibility](#enum-visibility)>

### operator func ==(Visibility)

```cangjie
public operator func ==(other: Visibility): Bool
```

**Function:** Determines whether two Visibility enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Visibility](#enum-visibility)|Yes|-|The other Visibility enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(Visibility)

```cangjie
public operator func !=(other: Visibility): Bool
```

**Function:** Determines whether two Visibility enums are not equal.

**Parameters:**

|Parameter|Type|Required|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[Visibility](#enum-visibility)|Yes|-|The other Visibility enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend WebDarkMode <: Equatable\<WebDarkMode>

```cangjie
extend WebDarkMode <: Equatable<WebDarkMode>
```

**Function:** Extends WebDarkMode to implement the Equatable\<WebDarkMode> interface, providing equality and inequality comparison.

**Extended Type:**

- [WebDarkMode](#enum-webdarkmode)

**Extended Interface:**

- Equatable\<[WebDarkMode](#enum-webdarkmode)>

### operator func ==(WebDarkMode)

```cangjie
public operator func ==(other: WebDarkMode): Bool
```

**Description:** Determines whether two WebDarkMode enums are equal.

**System Capability:** SystemCapability.Web.Webview.Core

**Since:** 22

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[WebDarkMode](#enum-webdarkmode)|Yes|-|Another WebDarkMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are equal, otherwise returns false.|

### operator func !=(WebDarkMode)

```cangjie
public operator func !=(other: WebDarkMode): Bool
```

**Description:** Determines whether two WebDarkMode enums are not equal.

**Parameters:**

|Name|Type|Mandatory|Default Value|Description|
|:---|:---|:---|:---|:---|
|other|[WebDarkMode](#enum-webdarkmode)|Yes|-|Another WebDarkMode enum to compare.|

**Return Value:**

|Type|Description|
|:----|:----|
|Bool|Returns true if the two enums are not equal, otherwise returns false.|

## extend WordBreak <: Equatable\<WordBreak>

```cangjie
extend WordBreak <: Equatable<WordBreak>
```

**Function:** Extends WordBreak to implement the Equatable\<WordBreak> interface, providing equality and inequality comparison.

**Extended Type:**

- [WordBreak](#enum-wordbreak)

**Extended Interface:**

- Equatable\<[WordBreak](#enum-wordbreak)>

### operator func ==(WordBreak)

```cangjie
public operator func ==(other: WordBreak): Bool
```

**Description:** Determines whether two WordBreak enums are equal.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [WordBreak](#enum-wordbreak) | Yes | - | Another WordBreak enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are equal, otherwise returns false. |

### operator func !=(WordBreak)

```cangjie
public operator func !=(other: WordBreak): Bool
```

**Description:** Determines whether two WordBreak enums are not equal.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| other | [WordBreak](#enum-wordbreak) | Yes | - | Another WordBreak enum to compare. |

**Return Value:**

| Type | Description |
|:----|:----|
| Bool | Returns true if the two enums are not equal, otherwise returns false. |

## extend\<T> Array\<T> <: CollectionEx\<T>

```cangjie
extend<T> Array<T> <: CollectionEx<T>
```

**Functionality:** Extends generic Array as a subtype of CollectionEx.

**Extended Type:**

- Array\<T>

**Extended Interface:**

- [CollectionEx\<T>](#interface-collectionext)

## extend\<T> ArrayList\<T> <: CollectionEx\<T>

```cangjie
extend<T> ArrayList<T> <: CollectionEx<T>
```

**Functionality:** Extends generic ArrayList as a subtype of CollectionEx.

**Extended Type:**

- ArrayList\<T>

**Extended Interface:**

- [CollectionEx\<T>](#interface-collectionext)

### operator func \[](Int64, T)

```cangjie
operator func [](idx: Int64, value!: T): Unit
```

**Functionality:** Sets the element value at the specified index position.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---------|:-----|:--------|:-------------|:------------|
| idx | Int64 | Yes | - | Element index. |
| value | T | Yes | - | **Named parameter.** Element value. |

### operator func \[](Int64)

```cangjie
operator func [](idx: Int64): T
```

**Functionality:** Gets the element value at the specified index position.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default Value | Description |
|:---------|:-----|:--------|:-------------|:------------|
| idx | Int64 | Yes | - | Element index. |

**Return Value:**

| Type | Description |
|:-----|:-----------|
| T | Element value at the specified index position. |

