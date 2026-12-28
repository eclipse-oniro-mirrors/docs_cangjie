# 基础类型定义

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

此页面记录UI框架使用的公共类型定义。

## 导入模块

```cangjie
import kit.ArkUI.*
```

## interface CollectionEx\<T>

```cangjie
public interface CollectionEx<T>
```

**功能：** 集合扩展接口。

**扩展：**

- [extend\<T> Array\<T> <: CollectionEx\<T>](#extendt-arrayt--collectionext)
- [extend\<T> ArrayList\<T> <: CollectionEx\<T>](#extendt-arraylistt--collectionext)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop size

```cangjie
prop size: Int64
```

**功能：** 集合大小。

**类型：** Int64

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## interface Length

```cangjie
public interface Length
```

**功能：** Float64、Int64、AppResource均实现了Length接口类型。

**扩展：**

- [extend Float64 <: LengthProp & Length](#extend-float64--lengthprop--length)
- [extend Int64 <: LengthProp & Length](#extend-int64--lengthprop--length)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop value

```cangjie

prop value: Float64
```

**功能：** 长度属性的值。

**类型：** Float64

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop unitType

```cangjie
prop unitType: LengthUnit
```

**功能：** 长度属性的单位。

**类型：** [LengthUnit](#enum-lengthunit)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## interface LengthProp

```cangjie
public interface LengthProp
```

**功能：** 长度属性标准接口。

**扩展：**

- [extend Float64 <: LengthProp & Length](#extend-float64--lengthprop--length)
- [extend Int64 <: LengthProp & Length](#extend-int64--lengthprop--length)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop px

```cangjie
prop px: Length
```

**功能：** 以px为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop vp

```cangjie
prop vp: Length
```

**功能：** 以vp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop fp

```cangjie
prop fp: Length
```

**功能：** 以fp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop percent

```cangjie
prop percent: Length
```

**功能：** 以百分比为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop lpx

```cangjie
prop lpx: Length
```

**功能：** 以lpx为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## interface ResourceColor

```cangjie
public interface ResourceColor
```

**功能：** Color、UInt32、Int64、AppResource均实现了ResourceColor接口类型。

**扩展：**

- [extend Int64 <: ResourceColor](#extend-int64--resourcecolor)
- [extend UInt32 <: ResourceColor](#extend-uint32--resourcecolor)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func toUInt32()

```cangjie
func toUInt32(): UInt32
```

**功能：** 转为UInt32颜色取值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|UInt32|ResourceColor的UInt32值。|

## interface ResourceStr

```cangjie
public interface ResourceStr
```

**功能：** 字符串类型，用于描述字符串入参可以使用的类型。

**扩展：**

- [extend String <: ResourceStr](#extend-string--resourcestr)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## interface TextContentControllerBase

```cangjie
public interface TextContentControllerBase
```

**功能：** 文本内容控制器基础接口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class Bindable\<T>

```cangjie
public class Bindable<T>
```

**功能：** 定义可绑定属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(T, (T) -> Unit)

```cangjie
public init(value: T, onChange: (T) -> Unit)
```

**功能：** Bindable构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|T|是|-|可绑定属性的值。|
|onChange|(T) -> Unit|是|-|可绑定属性的回调函数，当属性改变时将调用该回调函数。|

### let value

```cangjie
public let value: T
```

**功能：** 定义可绑定属性的值。

**类型：** T

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### let onChange

```cangjie
public let onChange: (T) -> Unit
```

**功能：** 可绑定属性的回调函数，当属性改变时将调用该回调函数。

**类型：** (T) -> Unit

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class LengthMetrics

```cangjie
public class LengthMetrics <: Length
```

**功能：** 表示长度属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [Length](#interface-length)

### init(Float64, LengthUnit)

```cangjie
public init(value: Float64, unit!: LengthUnit = LengthUnit.Vp)
```

**功能：** 长度属性构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|Float64|是|-|长度值。|
|unit|[LengthUnit](#enum-lengthunit)|否|LengthUnit.Vp|**命名参数。** 长度单位。|

### prop value

```cangjie
public prop value: Float64
```

**功能：** 长度属性的值。

**类型：** Float64

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**功能：** 长度属性的单位。

**类型：** [LengthUnit](#enum-lengthunit)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let AUTO

```cangjie
public static let AUTO: Length
```

**功能：** 表示自适应长度。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.0

## class Color

```cangjie
public class Color <: ResourceColor
```

**功能：** 颜色类型。

**扩展：**

- [extend Color <: FillStyle](cj-canvas-drawing-canvasrenderingcontext2d.md#extend-color--fillstyle)
- [extend Color <: StrokeStyle](cj-canvas-drawing-canvasrenderingcontext2d.md#extend-color--strokestyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [ResourceColor](#interface-resourcecolor)

### static let Black

```cangjie
public static let Black: Color = Color(0xff000000)
```

**功能：** 黑色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Blue

```cangjie
public static let Blue: Color = Color(0xff0000ff)
```

**功能：** 蓝色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Gray

```cangjie
public static let Gray: Color = Color(0xff808080)
```

**功能：** 灰色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Green

```cangjie
public static let Green: Color = Color(0xff008000)
```

**功能：** 绿色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Red

```cangjie
public static let Red: Color = Color(0xffff0000)
```

**功能：** 红色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let White

```cangjie
public static let White: Color = Color(0xffffffff)
```

**功能：** 白色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Transparent

```cangjie
public static let Transparent: Color = Color(0, 0, 0, alpha: 0.0)
```

**功能：** 透明色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### static let Grey

```cangjie
public static let Grey: Color = Color(0xff808080)
```

**功能：** 灰色，与Gray等价。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### static let Orange

```cangjie
public static let Orange: Color = Color(0xffffa500)
```

**功能：** 橙色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### static let Yellow

```cangjie
public static let Yellow: Color = Color(0xffffff00)
```

**功能：** 黄色。

**类型：** [Color](#class-color)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### init(UInt8, UInt8, UInt8, ?Float32)

```cangjie
public init(red: UInt8, green: UInt8, blue: UInt8, alpha!: ?Float32 = None)
```

**功能：** 使用红、绿、蓝和透明度值创建颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|red|UInt8|是|-|RGB中红色通道取值。|
|green|UInt8|是|-|RGB中绿色通道取值。|
|blue|UInt8|是|-|RGB中蓝色通道取值。|
|alpha|?Float32|否|None|**命名参数。** 透明通道取值，取值范围 [0.0-1.0]。|

### init(UInt32)

```cangjie
public init(value: UInt32)
```

**功能：** 使用32位无符号整数值创建颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|UInt32|是|-|Uint32颜色取值。alpha，R，G，B通道按顺序各占输入的8位，若只输入R,G,B三个通道，则alpha通道默认取0xff。|

### func toUInt32()

```cangjie
public func toUInt32(): UInt32
```

**功能：** 转为UInt32颜色取值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|UInt32|UInt32颜色取值。|

## class ReuseParams

```cangjie
public class ReuseParams
```

**功能：** aboutToReuse生命周期函数的参数，开发者可以从中获取可复用组件的构造参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(Array\<(String, Any)>)

```cangjie
public init(arr: Array<(String, Any)>)
```

**功能：** 创建一个ReuseParams对象，通常情况下开发者不会调用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|arr|Array\<(String, Any)>|是|-|存放组件构造参数元组的数组。|

### func get\<T>(String)

```cangjie
public func get<T>(key: String): ?T
```

**功能：** 通过key获取对应的构造参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|key|String|是|-|构造参数的名称。|

**返回值：**

|类型|说明|
|:----|:----|
|?T|构造参数的值。|

## class KeyEvent

```cangjie
public class KeyEvent
```

**功能：** 按键事件。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var keyText

```cangjie
public var keyText: String
```

**功能：** 按键的键值。

**类型：** String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var keyType

```cangjie
public var keyType: KeyType
```

**功能：** 按键的类型。

**类型：** [KeyType](#enum-keytype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var keyCode

```cangjie
public var keyCode: Int32
```

**功能：** 按键的键值。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var keySource

```cangjie
public var keySource: KeySource
```

**功能：** 触发当前按键的输入设备类型。

**类型：** [KeySource](#enum-keysource)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var metaKey

```cangjie
public var metaKey: Int32
```

**功能：** 按键发生时元键的状态，1表示按压态，0表示未按压态。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var deviceId

```cangjie
public var deviceId: Int64
```

**功能：** 触发当前按键的输入设备ID。

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var timestamp

```cangjie
public var timestamp: Int64
```

**功能：** 按键发生时的时间戳。

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(String, KeyType, Int32, KeySource, Int32, Int64, Int64)

```cangjie
public init(keyText: String, keyType: KeyType, keyCode: Int32, keySource: KeySource, metaKey: Int32,
        deviceId: Int64, timestamp: Int64)
```

**功能：** 构造按键事件类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|keyText|String|是|-|按键的键值。|
|keyType|[KeyType](#enum-keytype)|是|-|按键的类型。|
|keyCode|Int32|是|-|按键的键值。|
|keySource|[KeySource](#enum-keysource)|是|-|触发当前按键的输入设备类型。|
|metaKey|Int32|是|-|按键发生时元键的状态，1表示按压态，0表示未按压态。|
|deviceId|Int64|是|-|触发当前按键的输入设备ID。|
|timestamp|Int64|是|-|按键发生时的时间戳。|

### func stopPropagation()

```cangjie
public func stopPropagation(): Unit
```

**功能：** 阻塞事件冒泡传递。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class TouchObject

```cangjie
public class TouchObject
```

**功能：** 表示当前发生变化的手指信息类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var id

```cangjie
public var id: Int32
```

**功能：** 手指唯一标识符。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var screenX

```cangjie
public var screenX: Float64
```

**功能：** 触摸点相对于设备屏幕左边沿的X坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var screenY

```cangjie
public var screenY: Float64
```

**功能：** 触摸点相对于设备屏幕上边沿的Y坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var touchType

```cangjie
public var touchType: TouchType
```

**功能：** 触摸事件的类型。

**类型：** [TouchType](#enum-touchtype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: Float64
```

**功能：** 触摸点相对于被触摸元素左边沿的X坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: Float64
```

**功能：** 触摸点相对于被触摸元素上边沿的Y坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(TouchType, Int32, Float64, Float64, Float64, Float64)

```cangjie
public init(touchType: TouchType, id: Int32, screenX: Float64, screenY: Float64, x: Float64, y: Float64)
```

**功能：** 构造触摸事件类型对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|touchType|[TouchType](#enum-touchtype)|是|-|触摸事件的类型。|
|id|Int32|是|-|手指唯一标识符。|
|screenX|Float64|是|-|触摸点相对于设备屏幕左边沿的X坐标。|
|screenY|Float64|是|-|触摸点相对于设备屏幕上边沿的Y坐标。|
|x|Float64|是|-|触摸点相对于被触摸元素左边沿的X坐标。|
|y|Float64|是|-|触摸点相对于被触摸元素上边沿的Y坐标。|

## class BaseEvent

```cangjie
sealed abstract class BaseEvent
```

**功能：** 基础事件类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var target

```cangjie
public var target: ?EventTarget
```

**功能：** 触发事件的元素对象。

**类型：** ?[EventTarget](#class-eventtarget)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var timestamp

```cangjie
public var timestamp: Int64
```

**功能：** 事件时间戳，触发事件时距离系统启动的时间间隔。单位：ns

**类型：** Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var source

```cangjie
public var source: ?SourceType
```

**功能：** 事件输入设备的类型。

**类型：** ?[SourceType](#enum-sourcetype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var deviceId

```cangjie
public var deviceId: ?Int64
```

**功能：** 触发当前事件的输入设备ID。初始值：0，取值范围：[0, +∞)。

**类型：** ?Int64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class ClickEvent

```cangjie
public class ClickEvent <: BaseEvent
```

**功能：** 描述点击事件的类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [BaseEvent](#class-baseevent)

### var displayX

```cangjie
public var displayX: Float64
```

**功能：** 标记点击点在屏幕左上角的横向绝对坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var displayY

```cangjie
public var displayY: Float64
```

**功能：** 标记点击点在屏幕左上角的纵向绝对坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var windowX

```cangjie
public var windowX: Float64
```

**功能：** 定位点击点在应用窗口左上角的横向坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var windowY

```cangjie
public var windowY: Float64
```

**功能：** 定位点击点在应用窗口左上角的纵向坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: Float64
```

**功能：** 记录点击点在元素内部的横向位置坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: Float64
```

**功能：** 记录点击点在元素内部的纵向位置坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class DragItemInfo

```cangjie
public class DragItemInfo
```

**功能：** 拖拽过程中显示的组件信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var builder

```cangjie
public var builder: ?CustomBuilder
```

**功能：** 使用自定义的生成器进行绘图，如果设置了pixelMap，则该值无效。

**类型：** ?[CustomBuilder](#type-custombuilder)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var extraInfo

```cangjie
public var extraInfo: ?String
```

**功能：** 配置拖拽项的描述。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var pixelMap

```cangjie
public var pixelMap: ?PixelMap
```

**功能：** 设置拖拽过程中显示的图片。

**类型：** ?[PixelMap](../ImageKit/cj-apis-image.md#class-pixelmap)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?PixelMap, ?CustomBuilder, ?String)

```cangjie
public init(pixelMap: ?PixelMap, builder: ?CustomBuilder, extraInfo: ?String)
```

**功能：** 创建一个DragItemInfo类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|pixelMap|?[PixelMap](../ImageKit/cj-apis-image.md#class-pixelmap)|是|-|设置拖拽过程中显示的图片。|
|builder|?[CustomBuilder](#type-custombuilder)|是|-|使用自定义生成器进行绘图，如果设置了pixelMap，则忽略此值。|
|extraInfo|?String|是|-|拖拽项的描述。|

## class MouseEvent

```cangjie
public class MouseEvent <: BaseEvent
```

**功能：** 用于描述鼠标事件的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [BaseEvent](#class-baseevent)

### var button

```cangjie
public var button: MouseButton
```

**功能：** 鼠标按键。

**类型：** [MouseButton](#enum-mousebutton)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var screenX

```cangjie
public var screenX: Float64
```

**功能：** 点击触点相对于屏幕左上角的x轴坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var screenY

```cangjie
public var screenY: Float64
```

**功能：** 点击触点相对于屏幕左上角的y轴坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: Float64
```

**功能：** 点击触点相对于当前组件左上角的x轴坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: Float64
```

**功能：** 点击触点相对于当前组件左上角的y轴坐标。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var action

```cangjie
public var action: MouseAction
```

**功能：** 事件动作。

**类型：** [MouseAction](#enum-mouseaction)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(Int64, Float64, Float64, Float64, Float64, MouseButton, MouseAction)

```cangjie
public init(timestamp: Int64, screenX: Float64, screenY: Float64, x: Float64, y: Float64, button: MouseButton,action: MouseAction)
```

**功能：** 构造鼠标事件类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|timestamp|Int64|是|-|触发事件时的时间戳。|
|screenX|Float64|是|-|点击触点相对于屏幕左上角的x轴坐标。|
|screenY|Float64|是|-|点击触点相对于屏幕左上角的y轴坐标。|
|x|Float64|是|-|点击触点相对于当前组件左上角的x轴坐标。|
|y|Float64|是|-|点击触点相对于当前组件左上角的y轴坐标。|
|button|[MouseButton](#enum-mousebutton)|是|-|鼠标按键。|
|action|[MouseAction](#enum-mouseaction)|是|-|事件动作。|

## class TouchEvent

```cangjie
public class TouchEvent <: BaseEvent
```

**功能：** 非事件注入场景下，changedTouches是按屏幕显示刷新率重采样的点，touches是按器件刷新率报上来的点，changedTouches的数据可能会和touches里面的不相同。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [BaseEvent](#class-baseevent)

### var eventType

```cangjie
public var eventType: TouchType
```

**功能：** 触摸事件的类型。

**类型：** [TouchType](#enum-touchtype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var touches

```cangjie
public var touches: Array<TouchObject>
```

**功能：** 全部手指信息。

**类型：** Array\<[TouchObject](#class-touchobject)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var changedTouches

```cangjie
public var changedTouches: Array<TouchObject>
```

**功能：** 当前发生变化的手指信息。

**类型：** Array\<[TouchObject](#class-touchobject)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func stopPropagation()

```cangjie
public func stopPropagation(): Unit
```

**功能：** 停止事件传播。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class GestureType

```cangjie
sealed abstract class GestureType
```

**功能：** 定义手势类型。该类是所有手势类型的基类，具体的手势类型均继承自该类，可通过[gesture](./cj-universal-attribute-gesture.md)或[parallelGesture](./cj-universal-attribute-gesture.md#func-parallelgesturegesturetype)绑定到组件上。

> **说明：**
>
> 当前版本的具体手势类型仅有[PanGesture](./cj-basic-gestures-pangesture.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## class GestureEvent

```cangjie
public class GestureEvent <: BaseEvent
```

**功能：** 定义手势事件信息。继承自[BaseEvent](#class-baseevent)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**父类型：**

- [BaseEvent](#class-baseevent)

### var offsetX

```cangjie
public var offsetX: Float64
```

**功能：** 手势事件相对于手指按下位置的x轴偏移量，单位为vp，用于PanGesture手势触发场景，从左向右滑动offsetX为正，反之为负。取值范围：(-∞, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var offsetY

```cangjie
public var offsetY: Float64
```

**功能：** 手势事件相对于手指按下位置的y轴偏移量，单位为vp，用于PanGesture手势触发场景，从上向下滑动offsetY为正，反之为负。取值范围：(-∞, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var repeat

```cangjie
public var repeat: Bool
```

**功能：** 是否为重复触发事件，用于LongPressGesture手势触发场景。true表示重复触发事件，false表示非重复触发事件。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var fingerList

```cangjie
public var fingerList: Array<FingerInfo>
```

**功能：** 手势事件的触点信息列表。输入源为触屏产生的手势，fingerList中会包含触发事件的所有触点信息；由鼠标发起的手势，fingerList中只会有一条记录；触摸板的事件大类与鼠标一致，所以由触摸板发起的手势，fingerList只会携带一条记录。

> **说明：**
>
> 1. 对于触屏产生的手势，手指索引编号与位置对应，即fingerList[index]的id为index。先按下且未参与当前手势触发的手指，在fingerList中对应位置为空。
> 2. 当使用键盘或手柄触发手势时，不存在手指信息，fingerList为空。

**类型：** Array\<[FingerInfo](#class-fingerinfo)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var fingerInfos

```cangjie
public var fingerInfos: ?Array<FingerInfo>
```

**功能：** 手势事件的有效触点信息。输入源为触屏产生的手势，fingerInfos中会包含触发事件的所有触点信息；由鼠标发起的手势，fingerInfos中只会有一条记录；触摸板的事件大类与鼠标一致，所以由触摸板发起的手势，fingerInfos只会携带一条记录。

> **说明：**
> fingerInfos只会记录参与触摸的有效手指信息，先按下但未参与当前手势触发的手指在fingerInfos中不会显示。默认值为空数组[]，返回空数组时，表示当前无有效触点信息。

**类型：** ?Array\<[FingerInfo](#class-fingerinfo)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var angle

```cangjie
public var angle: Float64
```

**功能：** 用于RotationGesture手势触发场景时，表示旋转角度，单位为deg；用于SwipeGesture手势触发场景时，表示快滑手势的角度，即手指滑动的瞬时方向与水平正方向的夹角，单位为deg。

> **说明：**
> 旋转角度计算方式：RotationGesture手势被识别到后，连接两根手指之间的线被识别为起始线条，随着手指的滑动，手指之间的线条会发生旋转，根据起始线条两端点和当前线条两端点的坐标，使用反正切函数分别计算其相对于水平方向的夹角，最后arctan2(cy2-cy1,cx2-cx1)-arctan2(y2-y1,x2-x1)为旋转的角度。以起始线条为坐标系，顺时针旋转为0到180度，逆时针旋转为0到-180度。取值范围：[-180, 180]。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var speed

```cangjie
public var speed: Float64
```

**功能：** 快滑手势速度，即所有手指相对当前组件元素原始区域滑动的平均速度，单位为vp/s，用于SwipeGesture手势触发场景。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var scale

```cangjie
public var scale: Float64
```

**功能：** 缩放比例，用于PinchGesture手势触发场景。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var pinchCenterX

```cangjie
public var pinchCenterX: Float64
```

**功能：** 捏合手势中心点相对于当前组件元素原始区域左上角的x轴坐标，单位为vp，用于PinchGesture手势触发场景。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var pinchCenterY

```cangjie
public var pinchCenterY: Float64
```

**功能：** 捏合手势中心点相对于当前组件元素原始区域左上角的y轴坐标，单位为vp，用于PinchGesture手势触发场景。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var velocityX

```cangjie
public var velocityX: Float64
```

**功能：** 用于PanGesture手势中，获取当前手势的x轴方向速度。坐标轴原点为屏幕左上角，分正负方向速度，从左往右为正，反之为负。单位为vp/s。取值范围：(-∞, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var velocityY

```cangjie
public var velocityY: Float64
```

**功能：** 用于PanGesture手势中，获取当前手势的y轴方向速度。坐标轴原点为屏幕左上角，分正负方向速度，从上往下为正，反之为负。单位为vp/s。取值范围：(-∞, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var velocity

```cangjie
public var velocity: Float64
```

**功能：** 用于PanGesture手势中，获取当前手势的主方向速度。为xy轴方向速度的平方和的算术平方根。单位为vp/s。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var tapLocation

```cangjie
public var tapLocation: ?EventLocationInfo
```

**功能：** 用于点击手势中，获取当前手势的坐标信息。在非点击手势中，tapLocation返回值为None。

**类型：** ?[EventLocationInfo](#class-eventlocationinfo)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## class FingerInfo

```cangjie
public class FingerInfo
```

**功能：** 定义手指信息类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var id

```cangjie
public var id: Int32
```

**功能：** 手指的索引编号，由按下手指的数量决定，按下一根手指为0，之后每按下1根手指索引编号加一。

> **说明：**
> 鼠标（索引编号为1001）、鼠标滚轮（索引编号为0）、触摸板双指滑动（索引编号为0）的索引编号也会被转化为手指的索引编号。取值范围：[0, 9)。

**类型：** Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalDisplayX

```cangjie
public var globalDisplayX: ?Float64
```

**功能：** 相对于全局屏幕左上角的x轴坐标，单位为vp。未返回时（值为None），表示当前无全局屏幕x轴坐标信息。取值范围：[0, +∞)。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalDisplayY

```cangjie
public var globalDisplayY: ?Float64
```

**功能：** 相对于全局屏幕左上角的y轴坐标，单位为vp。未返回时（值为None），表示当前无全局屏幕y轴坐标信息。取值范围：[0, +∞)。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalX

```cangjie
public var globalX: Float64
```

**功能：** 相对于应用窗口左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalY

```cangjie
public var globalY: Float64
```

**功能：** 相对于应用窗口左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var localX

```cangjie
public var localX: Float64
```

**功能：** 相对于当前组件元素原始区域左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var localY

```cangjie
public var localY: Float64
```

**功能：** 相对于当前组件元素原始区域左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var displayX

```cangjie
public var displayX: Float64
```

**功能：** 相对于屏幕左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var displayY

```cangjie
public var displayY: Float64
```

**功能：** 相对于屏幕左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var hand

```cangjie
public var hand: ?InteractionHand
```

**功能：** 表示事件是由左手点击还是右手点击触发。未返回时（值为None），表示当前事件无左手或右手点击信息。

**类型：** ?[InteractionHand](#enum-interactionhand)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## class EventLocationInfo

```cangjie
public class EventLocationInfo
```

**功能：** 定义点击手势的坐标信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var x

```cangjie
public var x: Float64
```

**功能：** 相对于组件左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var y

```cangjie
public var y: Float64
```

**功能：** 相对于组件左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var windowX

```cangjie
public var windowX: Float64
```

**功能：** 相对于窗口左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var windowY

```cangjie
public var windowY: Float64
```

**功能：** 相对于窗口左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var displayX

```cangjie
public var displayX: Float64
```

**功能：** 相对于屏幕左上角的x轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var displayY

```cangjie
public var displayY: Float64
```

**功能：** 相对于屏幕左上角的y轴坐标，单位为vp。取值范围：[0, +∞)。

**类型：** Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalDisplayX

```cangjie
public var globalDisplayX: ?Float64
```

**功能：** 以主屏幕左上角为坐标原点的x轴坐标，单位为vp。未返回时（值为None），表示当前无全局屏幕x轴坐标信息。取值范围：[0, +∞)。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var globalDisplayY

```cangjie
public var globalDisplayY: ?Float64
```

**功能：** 以主屏幕左上角为坐标原点的y轴坐标，单位为vp。未返回时（值为None），表示当前无全局屏幕y轴坐标信息。取值范围：[0, +∞)。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## class EventTarget

```cangjie
public class EventTarget
```

**功能：** 事件目标对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var area

```cangjie
public var area: Area
```

**功能：** 事件目标区域。

**类型：** [Area](#class-area)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(Area)

```cangjie
public init(area: Area)
```

**功能：** 构造一个EventTarget对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|area|[Area](#class-area)|是|-|事件目标区域。|

## class Area

```cangjie
public class Area
```

**功能：** 当前目标区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var width

```cangjie
public var width: Length
```

**功能：** 定义目标元素的宽度。

**类型：** [Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var height

```cangjie
public var height: Length
```

**功能：** 定义目标元素的高度。

**类型：** [Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var position

```cangjie
public var position: Position
```

**功能：** 定义目标元素左上角与父元素左上角的相对位置。

**类型：** [Position](#class-position)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var globalPosition

```cangjie
public var globalPosition: Position
```

**功能：** 定义目标元素左上角与屏幕左上角的位置关系。

**类型：** [Position](#class-position)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(Length, Length, Position, Position)

```cangjie
public init(width: Length, height: Length, position: Position, globalPosition: Position)
```

**功能：** 构造一个Area类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|width|[Length](#interface-length)|是|-|目标元素的宽度，单位为vp。|
|height|[Length](#interface-length)|是|-|目标元素的高度，单位为vp。|
|position|[Position](#class-position)|是|-|目标元素左上角相对父元素左上角的位置。|
|globalPosition|[Position](#class-position)|是|-|目标元素左上角相对页面左上角的位置。|

## class Position

```cangjie
public class Position
```

**功能：** 位置信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: ?Length
```

**功能：** 定义x轴坐标。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: ?Length
```

**功能：** 定义y轴坐标。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length)

```cangjie
public init(x!: ?Length = None, y!: ?Length = None)
```

**功能：** 构造一个Position类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|x|?[Length](#interface-length)|否|None|**命名参数。** x轴坐标，单位为vp。|
|y|?[Length](#interface-length)|否|None|**命名参数。** y轴坐标，单位为vp。|

## class MotionPathOptions

```cangjie
public class MotionPathOptions
```

**功能：** 设置动画路径选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var path

```cangjie
public var path: ?String
```

**功能：** 设置动画路径。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var from

```cangjie
public var from: ?Float64
```

**功能：** 设置动画路径的起始位置。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var to

```cangjie
public var to: ?Float64
```

**功能：** 设置动画路径的结束位置。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var rotatable

```cangjie
public var rotatable: ?Bool
```

**功能：** 设置动画路径是否可旋转。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?String, ?Float64, ?Float64, ?Bool)

```cangjie
public init(path!: ?String, from!: ?Float64 = None, to!: ?Float64 = None, rotatable!: ?Bool = None)
```

**功能：** 构造一个MotionPathOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|path|?String|是|-|**命名参数。** 设置动画路径的起始位置。|
|from|?Float64|否|None|**命名参数。** 设置动画路径的起始位置。初始值为0.0。|
|to|?Float64|否|None|**命名参数。** 设置动画路径的结束位置。初始值为1.0。|
|rotatable|?Bool|否|None|**命名参数。** 设置动画路径是否可旋转。初始值为false。|

## class SharedTransitionOptions

```cangjie
public class SharedTransitionOptions
```

**功能：** 共享转场选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var duration

```cangjie
public var duration: ?Int32
```

**功能：** 描述共享元素转场动效播放时长。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var curve

```cangjie
public var curve: ?Curve
```

**功能：** 动画曲线。

**类型：** ?[Curve](#enum-curve)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var delay

```cangjie
public var delay: ?Int32
```

**功能：** 延迟播放时间。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var motionPath

```cangjie
public var motionPath: ?MotionPathOptions
```

**功能：** 设置共享转场的运动路径。

**类型：** ?[MotionPathOptions](#class-motionpathoptions)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var zIndex

```cangjie
public var zIndex: ?Int32
```

**功能：** 设置Z轴。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var effectType

```cangjie
public var effectType: ?SharedTransitionEffectType
```

**功能：** 动画类型。

**类型：** ?[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Int32, ?Curve, ?Int32, ?MotionPathOptions, ?Int32, ?SharedTransitionEffectType)

```cangjie
public init(duration!: ?Int32 = None, curve!: ?Curve = None, delay!: ?Int32 = None, motionPath!: ?MotionPathOptions = None, zIndex!: ?Int32 = None, effectType!: ?SharedTransitionEffectType = None)
```

**功能：** 构造一个SharedTransitionOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|duration|?Int32|否|None|**命名参数。** 描述共享元素转场动效播放时长。<br>初始值：1000。<br>单位：毫秒。<br>取值范围：[0, +∞)。|
|curve|?[Curve](#enum-curve)|否|None|**命名参数。** 动画曲线。<br>初始值：Curve.Linear。|
|delay|?Int32|否|None|**命名参数。** 延迟播放时间。<br>初始值：0。<br>单位：毫秒。|
|motionPath|?[MotionPathOptions](#class-motionpathoptions)|否|None|**命名参数。** 设置共享转场的运动路径。<br>初始值：MotionPathOptions(path: "")。|
|zIndex|?Int32|否|None|**命名参数。** 设置Z轴。<br>取值范围：(-∞, +∞)。<br>初始值：0。|
|effectType|?[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)|否|None|**命名参数。** 动画类型。<br>初始值为SharedTransitionEffectType.Exchange。|

## class AnimateParam

```cangjie
public class AnimateParam
```

**功能：** 设置动画效果相关参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var duration

```cangjie
public var duration: ?Int32
```

**功能：** 动画持续时间，单位为毫秒。设置小于0的值时按0处理。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var tempo

```cangjie
public var tempo: ?Float32
```

**功能：** 动画播放速度，值越大动画播放越快，值越小播放越慢，为0时无动画效果。

**类型：** ?Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var curve

```cangjie
public var curve: ?Curve
```

**功能：** 动画曲线。

**类型：** ?[Curve](#enum-curve)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var delay

```cangjie
public var delay: ?Int32
```

**功能：** 动画延迟播放时间，单位为ms(毫秒)，默认不延时播放。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var iterations

```cangjie
public var iterations: ?Int32
```

**功能：** 动画播放次数。默认播放一次，设置为-1时表示无限次播放。设置为0时表示无动画效果。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var playMode

```cangjie
public var playMode: ?PlayMode
```

**功能：** 动画播放模式，默认播放完成后重头开始播放。

**类型：** ?[PlayMode](#enum-playmode)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onFinish

```cangjie
public var onFinish: Option<() -> Unit>
```

**功能：** 动画播放完成回调。

**类型：** Option\<() -> Unit>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var finishCallbackType

```cangjie
public var finishCallbackType: ?FinishCallbackType
```

**功能：** 在动画中定义onFinish回调的类型。

**类型：** ?[FinishCallbackType](#enum-finishcallbacktype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var expectedFrameRateRange

```cangjie
public var expectedFrameRateRange: Option<ExpectedFrameRateRange>
```

**功能：** 设置动画的期望帧率。

**类型：** Option<[ExpectedFrameRateRange](#class-expectedframeraterange)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Int32, ?Float32, ?Curve, ?Int32, ?Int32, ?PlayMode, Option\<() -> Unit>, ?FinishCallbackType, Option\<ExpectedFrameRateRange>)

```cangjie
public init(duration!: ?Int32 = None, tempo!: ?Float32 = None, curve!: ?Curve = None, delay!: ?Int32 = None, iterations!: ?Int32 = None, playMode!: ?PlayMode = None, onFinish!: Option<() -> Unit> = Option.None, finishCallbackType!: ?FinishCallbackType = None, expectedFrameRateRange!: Option<ExpectedFrameRateRange> = Option.None)
```

**功能：** 构造一个AnimateParam对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|duration|?Int32|否|None|**命名参数。** 动画持续时间，单位为毫秒。设置小于0的值时按0处理。<br>初始值：1000。<br>**说明：**<br>1. 可以通过在持续时间为0的动画闭包函数中改变属性，以实现停止该属性动画的效果。<br>2. 设置小于0的值时按0处理。|
|tempo|?Float32|否|None|**命名参数。** 动画播放速度，值越大动画播放越快，值越小播放越慢，为0时无动画效果。<br>初始值：1.0。<br>取值范围：[0, +∞)。|
|curve|?[Curve](#enum-curve)|否|None|**命名参数。** 动画曲线。初始值为Curve.EaseInOut。|
|delay|?Int32|否|None|**命名参数。** 动画延迟播放时间，单位为ms(毫秒)。<br>初始值：0。<br>取值范围：(-∞, +∞)。<br>**说明：**<br>delay>=0为延迟播放，delay<0表示提前播放。对于delay<0的情况：当delay的绝对值小于实际动画时长，动画将在开始后第一帧直接运动到delay绝对值的时刻的状态；当delay的绝对值大于等于实际动画时长，动画将在开始后第一帧直接运动到终点状态。其中实际动画时长等于单次动画时长乘以动画播放次数。|
|iterations|?Int32|否|None|**命名参数。** 动画播放次数。设置为-1时表示无限次播放。设置为0时表示无动画效果。<br>初始值：1。<br>取值范围：[-1, +∞)。|
|playMode|?[PlayMode](#enum-playmode)|否|None|**命名参数。** 动画播放模式，默认播放完成后重头开始播放。<br>初始值：PlayMode.Normal。|
|onFinish|Option\<() -> Unit>|否|Option.None|**命名参数。** 动画播放完成回调。|
|finishCallbackType|?[FinishCallbackType](#enum-finishcallbacktype)|否|None|**命名参数。** 在动画中定义onFinish回调的类型。<br>初始值：FinishCallbackType.Removed。|
|expectedFrameRateRange|Option<[ExpectedFrameRateRange](#class-expectedframeraterange)>|否|Option.None|**命名参数。** 设置动画的期望帧率。|

## class HorizontalAlignParam

```cangjie
public class HorizontalAlignParam
```

**功能：** 水平对齐方式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var anchor

```cangjie
public var anchor: ?String
```

**功能：** 设置组件水平对齐的锚点。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var align

```cangjie
public var align: ?HorizontalAlign
```

**功能：** 设置组件水平方向对齐方式。

**类型：** ?[HorizontalAlign](#enum-horizontalalign)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?String, ?HorizontalAlign)

```cangjie
public init(anchor: ?String, align: ?HorizontalAlign)
```

**功能：** 构造一个HorizontalAlignment对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|anchor|?String|是|-|设置组件水平对齐的锚点。|
|align|?[HorizontalAlign](#enum-horizontalalign)|是|-|设置组件水平方向对齐方式。|

## class VerticalAlignParam

```cangjie
public class VerticalAlignParam
```

**功能：** 垂直对齐方式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var anchor

```cangjie
public var anchor: ?String
```

**功能：** 设置组件垂直对齐的锚点。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var align

```cangjie
public var align: ?VerticalAlign
```

**功能：** 设置组件垂直方向对齐方式。

**类型：** ?[VerticalAlign](#enum-verticalalign)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?String, ?VerticalAlign)

```cangjie
public init(anchor: ?String, align: ?VerticalAlign)
```

**功能：** 构造一个VerticalAlignment对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|anchor|?String|是|-|设置组件垂直对齐的锚点。|
|align|?[VerticalAlign](#enum-verticalalign)|是|-|设置组件垂直方向对齐方式。|

## class Bias

```cangjie
public class Bias
```

**功能：** 设置组件对齐的偏移量。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var horizontal

```cangjie
public var horizontal: ?Float32
```

**功能：** 设置组件水平方向的偏移量。

**类型：** ?Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var vertical

```cangjie
public var vertical: ?Float32
```

**功能：** 设置组件垂直方向的偏移量。

**类型：** ?Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Float32, ?Float32)

```cangjie
public init(horizontal!: ?Float32 = None, vertical!: ?Float32 = None)
```

**功能：** 构造一个Bias对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|horizontal|?Float32|否|None|**命名参数。** 设置组件水平方向的偏移量。初始值为0.5。|
|vertical|?Float32|否|None|**命名参数。** 设置组件垂直方向的偏移量。初始值为0.5。|

## class Fonts

```cangjie
public class Fonts
```

**功能：** 文本样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var size

```cangjie
public var size: ?Length
```

**功能：** 设置文本尺寸，使用fp单位。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var weight

```cangjie
public var weight: ?FontWeight
```

**功能：** 设置文本的字体粗细。

**类型：** ?[FontWeight](#enum-fontweight)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var family

```cangjie
public var family: ?String
```

**功能：** 设置文本的字体列表。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var style

```cangjie
public var style: ?FontStyle
```

**功能：** 设置文本的字体样式。

**类型：** ?[FontStyle](#enum-fontstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?FontWeight, ?ResourceStr, ?FontStyle)

```cangjie
public init(size!: ?Length = None, weight!: ?FontWeight = None, family!: ?ResourceStr = None, style!: ?FontStyle = None)
```

**功能：** 构造一个Fonts对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|size|?[Length](#interface-length)|否|None|**命名参数。** 设置文本尺寸，Length为Int64、Float64类型时，使用fp单位。不支持百分比设置。初始值为16.fp。|
|weight|?[FontWeight](#enum-fontweight)|否|None|**命名参数。** 设置文本的字体粗细。初始值为FontWeight.Normal。|
|family|?[ResourceStr](#interface-resourcestr)|否|None|**命名参数。** 设置文本的字体列表。使用多个字体，使用','进行分割，优先级按顺序生效。例如：'Arial, HarmonyOS Sans'。当前支持'HarmonyOS Sans'字体。初始值为"HarmonyOS Sans"。|
|style|?[FontStyle](#enum-fontstyle)|否|None|**命名参数。** 设置文本的字体样式。初始值为FontStyle.Normal。|

## class BorderRadiuses

```cangjie
public class BorderRadiuses
```

**功能：** 圆角类型，用于描述组件边框圆角半径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var topLeft

```cangjie
public var topLeft: ?Length
```

**功能：** 组件左上角圆角半径。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var topRight

```cangjie
public var topRight: ?Length
```

**功能：** 组件右上角圆角半径。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bottomLeft

```cangjie
public var bottomLeft: ?Length
```

**功能：** 组件左下角圆角半径。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bottomRight

```cangjie
public var bottomRight: ?Length
```

**功能：** 组件右下角圆角半径。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(topLeft!: ?Length = None, topRight!: ?Length = None, bottomLeft!: ?Length = None, bottomRight!: ?Length = None)
```

**功能：** 初始化一个BorderRadiuses对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|topLeft|?[Length](#interface-length)|否|None|**命名参数。** 组件左上角圆角半径。初始值为0.vp。|
|topRight|?[Length](#interface-length)|否|None|**命名参数。** 组件右上角圆角半径。，初始值为0.vp。|
|bottomLeft|?[Length](#interface-length)|否|None|**命名参数。** 组件左下角圆角半径。初始值为0.vp。|
|bottomRight|?[Length](#interface-length)|否|None|**命名参数。** 组件右下角圆角半径。初始值为0.vp。|

## class Margin

```cangjie
public class Margin
```

**功能：** 外边距类型，用于描述组件不同方向的外边距。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(top!: ?Length = None, right!: ?Length = None, bottom!: ?Length = None, left!: ?Length = None)
```

**功能：** 初始化外边距类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|top|?[Length](#interface-length)|否|None|**命名参数。** 上外边距，组件顶部距组件外元素的尺寸。初始值为0.vp。|
|right|?[Length](#interface-length)|否|None|**命名参数。** 右外边距，组件右边界距组件外元素的尺寸。初始值为0.vp。|
|bottom|?[Length](#interface-length)|否|None|**命名参数。** 下外边距，组件底部距组件外元素的尺寸。初始值为0.vp。|
|left|?[Length](#interface-length)|否|None|**命名参数。** 左外边距，组件左边界距组件外元素的尺寸。初始值为0.vp。|

## class ShadowOptions

```cangjie
public class ShadowOptions
```

**功能：** 阴影选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var radius

```cangjie
public var radius: ?Float64
```

**功能：** 设置阴影的模糊半径。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var shadowType

```cangjie
public var shadowType: ?ShadowType
```

**功能：** 设置阴影类型。

**类型：** ?[ShadowType](#enum-shadowtype)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var color

```cangjie
public var color: ?ResourceColor
```

**功能：** 设置阴影颜色。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offsetX

```cangjie
public var offsetX: ?Float64
```

**功能：** 设置阴影的水平偏移量。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offsetY

```cangjie
public var offsetY: ?Float64
```

**功能：** 设置阴影的垂直偏移量。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var fill

```cangjie
public var fill: ?Bool
```

**功能：** 是否填充。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Float64, ?ShadowType, ?ResourceColor, ?Float64, ?Float64, ?Bool)

```cangjie
public init(radius!: ?Float64, shadowType!: ?ShadowType = None, color!: ?ResourceColor = None, offsetX!: ?Float64 = None, offsetY!: ?Float64 = None, fill!: ?Bool = None)
```

**功能：** 构造一个ShadowOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|radius|?Float64|是|-|**命名参数。** 设置阴影的模糊半径。<br>初始值：<br>API version 26之前，初始值为0.0，设置大于0.0时，阴影生效；<br>从API version 26开始，初始值为-1.0，大于等于0.0时，阴影生效。|
|shadowType|?[ShadowType](#enum-shadowtype)|否|None|**命名参数。** 设置阴影类型。初始值为ShadowType.Color。|
|color|?[ResourceColor](#interface-resourcecolor)|否|None|**命名参数。** 设置阴影颜色。初始值为Color.Black。|
|offsetX|?Float64|否|None|**命名参数。** 设置阴影的水平偏移量。初始值为0.0。|
|offsetY|?Float64|否|None|**命名参数。** 设置阴影的垂直偏移量。初始值为0.0。|
|fill|?Bool|否|None|**命名参数。** 设置阴影是否填充。初始值为false。|

## class Offset

```cangjie
public class Offset
```

**功能：** 相对布局完成位置坐标偏移量。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var dx

```cangjie
public var dx: ?Length
```

**功能：** 水平方向偏移量。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var dy

```cangjie
public var dy: ?Length
```

**功能：** 竖直方向偏移量。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length)

```cangjie
public init(dx: ?Length, dy: ?Length)
```

**功能：** 构建一个Offset类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|dx|?[Length](#interface-length)|是|-|x点坐标。|
|dy|?[Length](#interface-length)|是|-|y点坐标。|

## class ExpectedFrameRateRange

```cangjie
public class ExpectedFrameRateRange
```

**功能：** 设置动画的期望帧率范围。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var min

```cangjie
public var min: ?Int32
```

**功能：** 最小帧率值。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var max

```cangjie
public var max: ?Int32
```

**功能：** 最大帧率值。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var expected

```cangjie
public var expected: ?Int32
```

**功能：** 期望的帧率值。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Int32, ?Int32, ?Int32)

```cangjie
public init(min!: ?Int32, max!: ?Int32, expected!: ?Int32)
```

**功能：** 构造一个ExpectedFrameRateRange对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|min|?Int32|是|-|**命名参数。** 最小帧率值。|
|max|?Int32|是|-|**命名参数。** 最大帧率值。|
|expected|?Int32|是|-|**命名参数。** 期望的帧率值。|

## class AlignRuleOption

```cangjie
public class AlignRuleOption
```

**功能：** 设置组件对齐规则选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var left

```cangjie
public var left: ?HorizontalAlignParam
```

**功能：** 设置组件左侧对齐方式。

**类型：** ?[HorizontalAlignParam](#class-horizontalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var right

```cangjie
public var right: ?HorizontalAlignParam
```

**功能：** 设置组件右侧对齐方式。

**类型：** ?[HorizontalAlignParam](#class-horizontalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var middle

```cangjie
public var middle: ?HorizontalAlignParam
```

**功能：** 设置组件水平居中对齐方式。

**类型：** ?[HorizontalAlignParam](#class-horizontalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var top

```cangjie
public var top: ?VerticalAlignParam
```

**功能：** 设置组件顶部对齐方式。

**类型：** ?[VerticalAlignParam](#class-verticalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bottom

```cangjie
public var bottom: ?VerticalAlignParam
```

**功能：** 设置组件底部对齐方式。

**类型：** ?[VerticalAlignParam](#class-verticalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var center

```cangjie
public var center: ?VerticalAlignParam
```

**功能：** 设置组件垂直居中对齐方式。

**类型：** ?[VerticalAlignParam](#class-verticalalignparam)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bias

```cangjie
public var bias: ?Bias
```

**功能：** 设置组件对齐的偏移量。

**类型：** ?[Bias](#class-bias)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?HorizontalAlignParam, ?HorizontalAlignParam, ?HorizontalAlignParam, ?VerticalAlignParam, ?VerticalAlignParam, ?VerticalAlignParam, ?Bias)

```cangjie
public init(left!: ?HorizontalAlignParam = None, right!: ?HorizontalAlignParam = None, middle!: ?HorizontalAlignParam = None, top!: ?VerticalAlignParam = None, bottom!: ?VerticalAlignParam = None, center!: ?VerticalAlignParam = None, bias!: ?Bias = None)
```

**功能：** 构造一个AlignRuleOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|left|?[HorizontalAlignParam](#class-horizontalalignparam)|否|None|**命名参数。** 设置组件左侧对齐方式。|
|right|?[HorizontalAlignParam](#class-horizontalalignparam)|否|None|**命名参数。** 设置组件右侧对齐方式。|
|middle|?[HorizontalAlignParam](#class-horizontalalignparam)|否|None|**命名参数。** 设置组件水平居中对齐方式。|
|top|?[VerticalAlignParam](#class-verticalalignparam)|否|None|**命名参数。** 设置组件顶部对齐方式。|
|bottom|?[VerticalAlignParam](#class-verticalalignparam)|否|None|**命名参数。** 设置组件顶部对齐方式。|
|center|?[VerticalAlignParam](#class-verticalalignparam)|否|None|**命名参数。** 设置组件垂直居中对齐方式。|
|bias|?[Bias](#class-bias)|否|None|**命名参数。** 设置组件对齐的偏移量。初始值为Bias()。|

## class EdgeEffectOptions

```cangjie
public class EdgeEffectOptions
```

**功能：** [edgeEffect](./cj-scroll-swipe-list.md#func-edgeeffectedgeeffect-edgeeffectoptions)属性参数对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var alwaysEnabled

```cangjie
public var alwaysEnabled: Bool
```

**功能：** 组件内容尺寸小于组件自身尺寸时，是否启用边缘滑动效果。true：启用；false：不启用。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var effectEdge

```cangjie
public var effectEdge: ?Int32
```

**功能：** 设置边缘效果生效的边缘。取值为1表示只有起始边生效，取值为2表示只有末尾边生效。默认值为None，表示起始边和末尾边同时生效。设置为其它异常值时，默认起始边和末尾边同时生效。如果需要起始边和末尾边都不生效，可将edgeEffect设置为EdgeEffect.None。

**类型：** ?Int32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### init(Bool, ?Int32)

```cangjie
public init(
    alwaysEnabled: Bool,
    effectEdge!: ?Int32 = None
)
```

**功能：** 构造函数，用于创建一个EdgeEffectOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|alwaysEnabled|Bool|是|-|组件内容尺寸小于组件自身尺寸时，是否启用边缘滑动效果。|
|effectEdge|?Int32|否|None|设置边缘效果生效的边缘。取值为1表示只有起始边生效，取值为2表示只有末尾边生效。默认值为None，表示起始边和末尾边同时生效。设置为其它异常值时，默认起始边和末尾边同时生效。如果需要起始边和末尾边都不生效，可将edgeEffect设置为EdgeEffect.None。|

## class EdgeStyles

```cangjie
public class EdgeStyles
```

**功能：** 边框样式，用于描述组件边框四条边的样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var top

```cangjie
public var top: ?BorderStyle
```

**功能：** 设置组件上边框样式。

**类型：** ?[BorderStyle](#enum-borderstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var right

```cangjie
public var right: ?BorderStyle
```

**功能：** 设置组件右边框样式。

**类型：** ?[BorderStyle](#enum-borderstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bottom

```cangjie
public var bottom: ?BorderStyle
```

**功能：** 设置组件下边框样式。

**类型：** ?[BorderStyle](#enum-borderstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var left

```cangjie
public var left: ?BorderStyle
```

**功能：** 设置组件左边框样式。

**类型：** ?[BorderStyle](#enum-borderstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?BorderStyle, ?BorderStyle, ?BorderStyle, ?BorderStyle)

```cangjie
public init(top!: ?BorderStyle = None, right!: ?BorderStyle = None, bottom!: ?BorderStyle = None, left!: ?BorderStyle = None)
```

**功能：** 构造EdgeStyles对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|top|?[BorderStyle](#enum-borderstyle)|否|None|**命名参数。** 组件上边框样式。初始值为BorderStyle.Solid。|
|right|?[BorderStyle](#enum-borderstyle)|否|None|**命名参数。** 组件右边框样式。初始值为BorderStyle.Solid。|
|bottom|?[BorderStyle](#enum-borderstyle)|否|None|**命名参数。** 组件下边框样式。初始值为BorderStyle.Solid。|
|left|?[BorderStyle](#enum-borderstyle)|否|None|**命名参数。** 组件左边框样式。初始值为BorderStyle.Solid。|

## class MultiShadowOptions

```cangjie
public open class MultiShadowOptions
```

**功能：** 多阴影选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var radius

```cangjie
public var radius: ?Length
```

**功能：** 阴影模糊半径。
单位：vp。

> **注意**:
>
> 小于或等于0的值将作为默认值处理。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offsetX

```cangjie
public var offsetX: ?Length
```

**功能：** 设置阴影的水平偏移量。
单位：vp。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offsetY

```cangjie
public var offsetY: ?Length
```

**功能：** 设置阴影的垂直偏移量。
单位：vp。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class PickerTextStyle

```cangjie
public class PickerTextStyle
```

**功能：** 选择器文本样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var color

```cangjie
public var color: ?ResourceColor
```

**功能：** 设置选择器文本颜色。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var font

```cangjie
public var font: ?Font
```

**功能：** 设置选择器文本字体。

**类型：** ?[Font](#class-font)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?ResourceColor, ?Font)

```cangjie
public init(color!: ?ResourceColor = None, font!: ?Font = None)
```

**功能：** 构造一个PickerTextStyle对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|color|?[ResourceColor](#interface-resourcecolor)|否|None|**命名参数。** 设置选择器文本颜色。|
|font|?[Font](#class-font)|否|None|**命名参数。** 设置选择器文本字体。|

## class Font

```cangjie
public class Font
```

**功能：** 字体样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var size

```cangjie
public var size: ?Length
```

**功能：** 设置文本尺寸，使用fp单位。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var weight

```cangjie
public var weight: ?FontWeight
```

**功能：** 设置文本的字体粗细。

**类型：** ?[FontWeight](#enum-fontweight)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var family

```cangjie
public var family: ?ResourceStr
```

**功能：** 设置文本的字体列表。

**类型：** ?[ResourceStr](#interface-resourcestr)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var style

```cangjie
public var style: ?FontStyle
```

**功能：** 设置文本的字体样式。

**类型：** ?[FontStyle](#enum-fontstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?FontWeight, ?ResourceStr, ?FontStyle)

```cangjie
public init(size!: ?Length = None, weight!: ?FontWeight = None, family!: ?ResourceStr = None, style!: ?FontStyle = None)
```

**功能：** 构造一个Font对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|size|?[Length](#interface-length)|否|None|**命名参数。** 设置文本尺寸，Length为Int64、Float64类型时，使用fp单位。不支持百分比设置。初始值为16.fp。|
|weight|?[FontWeight](#enum-fontweight)|否|None|**命名参数。** 设置文本的字体粗细。初始值为FontWeight.Normal。|
|family|?[ResourceStr](#interface-resourcestr)|否|None|**命名参数。**设置文本的字体列表。使用多个字体，使用','进行分割，优先级按顺序生效。例如：'Arial, HarmonyOS Sans'。初始值为"HarmonyOS Sans"。|
|style|?[FontStyle](#enum-fontstyle)|否|None|**命名参数。** 设置文本的字体样式。初始值为FontStyle.Normal。|

## class BlurOptions

```cangjie
public class BlurOptions
```

**功能：** 灰阶模糊参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var grayscale

```cangjie
public var grayscale: ?VArray<Float32, $2>
```

**功能：** 灰阶模糊参数，参数取值范围[0, 127]。

**类型：** ?VArray<Float32, $2>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?VArray\<Float32, \$2>)

```cangjie
public init(grayscale: ?VArray<Float32, $2>)
```

**功能：** 构造BlurOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|grayscale|?VArray<Float32, $2>|是|-|灰阶模糊参数，参数取值范围[0, 127]。|

## class ForegroundBlurStyleOptions

```cangjie
public class ForegroundBlurStyleOptions
```

**功能：** 内容模糊选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var colorMode

```cangjie
public var colorMode: ?ThemeColorMode
```

**功能：** 内容模糊效果使用的深浅色模式。

**类型：** ?[ThemeColorMode](#enum-themecolormode)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var adaptiveColor

```cangjie
public var adaptiveColor: ?AdaptiveColor
```

**功能：** 内容模糊效果使用的取色模式。

**类型：** ?[AdaptiveColor](#enum-adaptivecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var blurOptions

```cangjie
public var blurOptions: ?BlurOptions
```

**功能：** 灰阶模糊参数。

**类型：** ?[BlurOptions](#class-bluroptions)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var scale

```cangjie
public var scale: ?Float32
```

**功能：** 内容模糊效果程度。取值范围：[0.0, 1.0]。

**类型：** ?Float32

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?ThemeColorMode, ?AdaptiveColor, ?BlurOptions, ?Float32)

```cangjie
public init(colorMode!: ?ThemeColorMode = None, adaptiveColor!: ?AdaptiveColor = None, blurOptions!: ?BlurOptions = None, scale!: ?Float32 = None)
```

**功能：** 构造一个ForegroundBlurStyleOptions类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|colorMode|?[ThemeColorMode](#enum-themecolormode)|否|None|**命名参数。** 内容模糊效果使用的深浅色模式。初始值为ThemeColorMode.System。|
|adaptiveColor|?[AdaptiveColor](#enum-adaptivecolor)|否|None|**命名参数。** 内容模糊效果使用的取色模式。初始值为AdaptiveColor.Default。|
|blurOptions|?[BlurOptions](#class-bluroptions)|否|None|**命名参数。** 灰阶模糊参数。初始值为BlurOptions([0.0, 0.0])。|
|scale|?Float32|否|None|**命名参数。** 内容模糊效果程度。<br>取值范围：[0.0, 1.0]。初始值为1.0。|

## class PopupButton

```cangjie
public class PopupButton
```

**功能：** 构建弹窗按钮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var value

```cangjie
public var value: ?String
```

**功能：** 按钮的文本内容。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var action

```cangjie
public var action: () -> Unit
```

**功能：** 按钮的点击事件。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?String, () -> Unit)

```cangjie
public init(value!: ?String, action!: () -> Unit)
```

**功能：** 构建弹窗按钮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|?String|是|-|**命名参数。** 按钮的文本内容。|
|action|() -> Unit|是|-|**命名参数。** 按钮的点击事件。|

## class PopupStateChangeParam

```cangjie
public class PopupStateChangeParam
```

**功能：** 按钮的点击事件。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var isVisible

```cangjie
public var isVisible: Bool
```

**功能：** 弹窗是否可见。

**类型：** Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(Bool)

```cangjie
public init(value: Bool)
```

**功能：** 设置弹窗状态参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|Bool|是|-|弹窗是否可见。|

## class PopupOptions

```cangjie
public class PopupOptions
```

**功能：** 弹窗的参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var message

```cangjie
public var message: ?String
```

**功能：** 设置弹窗信息内容。

**类型：** ?String

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var placement

```cangjie
public var placement: ?Placement
```

**功能：** 设置popup组件相对于目标的显示位置，默认值为Placement.Bottom。如果同时设置了placementOnTop和placement，则以placement的设置生效。

**类型：** ?[Placement](#enum-placement)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var primaryButton

```cangjie
public var primaryButton: ?PopupButton
```

**功能：** 设置第一个按钮。value: 弹窗里主按钮的文本。action: 点击主按钮的回调函数。

**类型：** ?[PopupButton](#class-popupbutton)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var secondaryButton

```cangjie
public var secondaryButton: ?PopupButton
```

**功能：** 设置第二个按钮。 value: 弹窗里辅助按钮的文本。action: 点击辅助按钮的回调函数。

**类型：** ?[PopupButton](#class-popupbutton)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onStateChange

```cangjie
public var onStateChange: ?(PopupStateChangeParam) -> Unit
```

**功能：** 设置弹窗状态变化事件回调，参数为弹窗当前的显示状态。

**类型：** ?([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**功能：** 设置popup箭头在弹窗处的偏移。箭头在气泡上下方时，数值为0表示箭头居最左侧，偏移量为箭头至最左侧的距离，默认居中。箭头在气泡左右侧时，偏移量为箭头至最上侧的距离，默认居中。如果显示在屏幕边缘，气泡会自动左右偏移，数值为0时箭头始终指向绑定组件。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var showInSubWindow

```cangjie
public var showInSubWindow: ?Bool
```

**功能：** 设置是否在子窗口显示气泡，默认值为false，不显示。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var mask

```cangjie
public var mask: ?ResourceColor
```

**功能：** 设置遮罩层的颜色。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var messageOptions

```cangjie
public var messageOptions: ?PopupMessageOptions
```

**功能：** 设置弹窗信息文本参数。

**类型：** ?[PopupMessageOptions](#class-popupmessageoptions)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var targetSpace

```cangjie
public var targetSpace: ?Length
```

**功能：** 设置popup与目标的间隙。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offset

```cangjie
public var offset: ?Position
```

**功能：** 设置popup组件相对于placement设置的显示位置的偏移。不支持设置百分比。

**类型：** ?[Position](#class-position)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**功能：** 设置是否显示箭头。默认值：true。当页面可用空间无法让气泡完全避让时，气泡会覆盖到组件上并且不显示箭头。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var popupColor

```cangjie
public var popupColor: ?ResourceColor
```

**功能：** 设置提示气泡的颜色。如需去除模糊背景填充效果，需将backgroundBlurStyle设置为BlurStyle.NONE。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var autoCancel

```cangjie
public var autoCancel: ?Bool
```

**功能：** 页面有操作时，是否自动关闭气泡。默认值：true。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var width

```cangjie
public var width: ?Length
```

**功能：** 设置弹出窗口的宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowPointPosition

```cangjie
public var arrowPointPosition: Option<ArrowPointPosition>
```

**功能：** 设置气泡尖角相对于父组件显示位置，气泡尖角在垂直和水平方向上有 "Start"、"Center"、"End"三个位置点可选。以上所有位置点均位于父组件区域所在的范围内，不会超出父组件的边界范围。

**类型：** Option<[ArrowPointPosition](#enum-arrowpointposition)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowWidth

```cangjie
public var arrowWidth: ?Length
```

**功能：** 箭头的宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowHeight

```cangjie
public var arrowHeight: ?Length
```

**功能：** 箭头的高度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var radius

```cangjie
public var radius: ?Length
```

**功能：** 弹出窗口的圆角。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var shadow

```cangjie
public var shadow: ?ShadowStyle
```

**功能：** 设置气泡阴影。

**类型：** ?[ShadowStyle](#enum-shadowstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**功能：** 设置气泡模糊背景参数。

**类型：** ?[BlurStyle](#enum-blurstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**功能：** 自定义设置popup弹窗显示和退出的动画效果。

> **说明：**
>
> - 如果不设置，则使用默认的显示/退出动效。
> - 显示动效中按back键，打断显示动效，执行退出动效，动画效果为显示动效与退出动效的曲线叠加后的效果。
> - 退出动效中按back键，不会打断退出动效，退出动效继续执行，back键不被响应。

**类型：** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onWillDismiss

```cangjie
public var onWillDismiss: ?(DismissPopupAction) -> Unit
```

**功能：** 设置拦截退出事件且执行回调函数。

> **说明：**
>
> 在onWillDismiss回调中，不能再做onWillDismiss拦截。

**类型：** ?([DismissPopupAction](#class-dismisspopupaction)) -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var followTransformOfTarget

```cangjie
public var followTransformOfTarget: ?Bool
```

**功能：** 气泡绑定的宿主组件或其宿主组件的父容器添加了旋转、缩放等变换时，设置气泡是否能显示在对应变化后的位置上。默认值：false。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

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

**功能：** 构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|message|?String|是|-|**命名参数。** 设置弹窗信息内容。|
|placement|?[Placement](#enum-placement)|否|Option.None|**命名参数。** 设置popup组件相对于目标的显示位置。|
|primaryButton|?[PopupButton](#class-popupbutton)|否|None|**命名参数。** 设置第一个按钮。初始值为PopupButton(value: "", action: {=>})。|
|secondaryButton|?[PopupButton](#class-popupbutton)|否|None|**命名参数。** 设置第二个按钮。初始值为PopupButton(value: "", action: {=>})。|
|onStateChange|Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit>|否|Option.None|**命名参数。** 设置弹窗状态变化事件回调。|
|arrowOffset|?[Length](#interface-length)|否|None|**命名参数。** 设置popup箭头在弹窗处的偏移。初始值为0.vp。|
|showInSubWindow|?Bool|否|None|**命名参数。** 设置是否在子窗口显示气泡。初始值为false。|
|mask|?[Color](#class-color)|否|None|**命名参数。** 设置遮罩层的颜色。初始值为Color(0x1000000)。|
|messageOptions|?[PopupMessageOptions](#class-popupmessageoptions)|否|None|**命名参数。** 设置弹窗信息文本参数。初始值为PopupMessageOptions()。|
|targetSpace|?[Length](#interface-length)|否|None|**命名参数。** 设置popup与目标的间隙。初始值为0.vp。|
|enableArrow|?Bool|否|None|**命名参数。** 是否启用箭头，初始值为true。|
|offset|?[Position](#class-position)|否|None|**命名参数。** 设置popup组件相对于placement设置的显示位置的偏移。初始值为Position(x:0.0, y: 0.0)。|
|popupColor|?[Color](#class-color)|否|None|**命名参数。** 设置提示气泡的颜色。初始值为Color(0x1000000)。|
|autoCancel|?Bool|否|None|**命名参数。** 页面有操作时，设置是否自动关闭气泡。初始值为true。|
|width|?[Length](#interface-length)|否|None|**命名参数。** 设置弹窗宽度。初始值为0.vp。|
|arrowPointPosition|?[ArrowPointPosition](#enum-arrowpointposition)|否|None|**命名参数。** 设置气泡尖角相对于父组件显示位置。|
|arrowWidth|?[Length](#interface-length)|否|None|**命名参数。** 箭头宽度。初始值为16.vp。|
|arrowHeight|?[Length](#interface-length)|否|None|**命名参数。** 箭头高度。初始值为8.vp。|
|radius|?[Length](#interface-length)|否|None|**命名参数。** 设置气泡圆角半径。初始值为20.vp。|
|shadow|?[ShadowStyle](#enum-shadowstyle)|否|None|**命名参数。** 设置气泡阴影。初始值为ShadowStyle.OuterDefaultMD。|
|backgroundBlurStyle|?[BlurStyle](#enum-blurstyle)|否|Option.None|**命名参数。** 设置气泡模糊背景参数。初始值为BlurStyle.ComponentUltraThick。|
|transition|?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)|否|Option.None|**命名参数。** 自定义设置popup弹窗显示和退出的动画效果。|
|onWillDismiss|Option\<([DismissPopupAction](#class-dismisspopupaction)) -> Unit>|否|None|**命名参数。**设置拦截退出事件且执行回调函数。|
|followTransformOfTarget|?Bool|否|None|**命名参数。** 气泡绑定的宿主组件或其宿主组件的父容器添加了旋转、缩放等变换时，设置气泡是否能显示在对应变化后的位置上。|

## class MenuElement

```cangjie
public class MenuElement
```

**功能：** 配置菜单项图标和文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?ResourceStr, () -> Unit)

```cangjie
public init(value!: ?ResourceStr, action!: () -> Unit)
```

**功能：** 创建MenuElement对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|?[ResourceStr](#interface-resourcestr)|是|-|**命名参数。** 菜单项文本。|
|action|() -> Unit|是|-|**命名参数。** 点击菜单项的事件回调。|

## class CustomPopupOptions

```cangjie
public class CustomPopupOptions
```

**功能：** 弹出弹窗的参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var builder

```cangjie
public var builder: CustomBuilder
```

**功能：** 提示气泡内容的构造器。

> **说明：**
>
> popup为通用属性，自定义popup中不支持再次弹出popup。对builder下的第一层容器组件不支持使用position属性，如果使用将导致气泡不显示。builder中若使用自定义组件，自定义组件的aboutToAppear和aboutToDisappear生命周期与popup弹窗的显隐无关，不能使用其生命周期判断popup弹窗的显隐。

**类型：** [CustomBuilder](#type-custombuilder)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var placement

```cangjie
public var placement: ?Placement
```

**功能：** 设置气泡组件优先显示的位置，当前位置显示不下时，会自动调整位置

**类型：** ?[Placement](#enum-placement)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var backgroundColor

```cangjie
public var backgroundColor: ?Color
```

**功能：** 设置提示气泡背景颜色。

**类型：** ?[Color](#class-color)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**功能：** 设置是否显示箭头。如果箭头所在方位侧的气泡长度不足以显示下箭头，则会默认不显示箭头。例如placement设置为Left，此时如果气泡高度小于箭头的宽度（32.vp）与气泡圆角两倍（48.vp）之和（80.vp），则实际不会显示箭头。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var autoCancel

```cangjie
public var autoCancel: ?Bool
```

**功能：** 页面有操作时，设置是否自动关闭气泡。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onStateChange

```cangjie
public var onStateChange: Option<(PopupStateChangeParam) -> Unit>
```

**功能：** 设置弹窗状态变化事件回调，参数为弹窗当前的显示状态。

**类型：** Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var popupColor

```cangjie
public var popupColor: ?Color
```

**功能：** 设置提示气泡的颜色。如需去除模糊背景填充效果，需将backgroundBlurStyle设置为BlurStyle.NONE。

**类型：** ?[Color](#class-color)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**功能：** 设置popup箭头在弹窗处的偏移。箭头在气泡上下方时，数值为0表示箭头居最左侧，偏移量为箭头至最左侧的距离，默认居中。箭头在气泡左右侧时，偏移量为箭头至最上侧的距离，默认居中。如果显示在屏幕边缘，气泡会自动左右偏移，数值为0时箭头始终指向绑定组件。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var showInSubWindow

```cangjie
public var showInSubWindow: ?Bool
```

**功能：** 设置是否在子窗口显示气泡，默认值为false，不显示。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var mask

```cangjie
public var mask: ?Color
```

**功能：** 设置遮罩层的颜色。

**类型：** ?[Color](#class-color)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var targetSpace

```cangjie
public var targetSpace: ?Length
```

**功能：** 设置popup与目标的间隙。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offset

```cangjie
public var offset: ?Position
```

**功能：** 设置popup组件相对于placement设置的显示位置的偏移。不支持设置百分比。

**类型：** ?[Position](#class-position)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var width

```cangjie
public var width: ?Length
```

**功能：** 设置弹窗宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowPointPosition

```cangjie
public var arrowPointPosition: Option<ArrowPointPosition>
```

**功能：** 设置气泡尖角相对于父组件显示位置，气泡尖角在垂直和水平方向上有 "Start"、"Center"、"End"三个位置点可选。以上所有位置点均位于父组件区域所在的范围内，不会超出父组件的边界范围。

**类型：** Option<[ArrowPointPosition](#enum-arrowpointposition)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowWidth

```cangjie
public var arrowWidth: ?Length
```

**功能：** 设置箭头宽度。若所设置的箭头宽度超过所在边的长度减去两倍的气泡圆角大小，则不绘制气泡箭头。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowHeight

```cangjie
public var arrowHeight: ?Length
```

**功能：** 箭头的高度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var radius

```cangjie
public var radius: ?Length
```

**功能：** 弹出窗口的圆角。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var shadow

```cangjie
public var shadow: ?ShadowStyle
```

**功能：** 弹出窗口阴影的样式。

**类型：** ?[ShadowStyle](#enum-shadowstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**功能：** 弹出窗口的背景模糊样式。

**类型：** ?[BlurStyle](#enum-blurstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var focusable

```cangjie
public var focusable: ?Bool
```

**功能：** 设置气泡弹出后是否获焦。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var transition

```cangjie
public var transition: Option<TransitionEffect>
```

**功能：** 自定义设置popup弹窗显示和退出的动画效果。

**类型：** Option<[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onWillDismiss

```cangjie
public var onWillDismiss: Option<(DismissPopupAction) -> Unit>
```

**功能：** 设置拦截退出事件且执行回调函数。

> **说明：**
>
> 在onWillDismiss回调中，不能再做onWillDismiss拦截。

**类型：** Option<([DismissPopupAction](#class-dismisspopupaction)) -> Unit>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var followTransformOfTarget

```cangjie
public var followTransformOfTarget: ?Bool
```

**功能：** 气泡绑定的宿主组件或其宿主组件的父容器添加了旋转、缩放等变换时，气泡是否能显示在对应变化后的位置上。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(() -> Unit, ?Placement, ?Color, ?Bool, ?Bool, Option\<(PopupStateChangeParam) -> Unit>, ?Bool, ?Color, ?Length, ?Color, ?Length, ?Position, ?Length, ?ArrowPointPosition, ?Length, ?Length, ?Length, ?ShadowStyle, ?BlurStyle, ?Bool, Option\<TransitionEffect>, Option\<(DismissPopupAction) -> Unit>, ?Bool)

```cangjie
public init(
    builder!: () -> Unit,
    placement!: ?Placement = Option.None,
    popupColor!: ?Color = None,
    enableArrow!: ?Bool = None,
    autoCancel!: ?Bool = None,
    onStateChange!: Option<(PopupStateChangeParam) -> Unit> = Option.None,
    showInSubWindow!: ?Bool = None,
    backgroundColor!: ?Color = None,
    arrowOffset!: ?Length = None,
    mask!: ?Color = None,
    targetSpace!: ?Length = None,
    offset!: ?Position = None,
    width!: ?Length = None,
    arrowPointPosition!: ?ArrowPointPosition = None,
    arrowWidth!: ?Length = None,
    arrowHeight!: ?Length = None,
    radius!: ?Length = None,
    shadow!: ?ShadowStyle = None,
    backgroundBlurStyle!: ?BlurStyle = Option.None,
    focusable!: ?Bool = None,
    transition!: Option<TransitionEffect> = Option.None,
    onWillDismiss!: Option<(DismissPopupAction) -> Unit> = None,
    followTransformOfTarget!: ?Bool = None
)
```

**功能：** 构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|builder|() -> Unit|是|-|**命名参数。** 提示气泡内容的构造器。<br> **说明：** 仅支持接收@Builder修饰的自定义构建函数。|
|placement|?[Placement](#enum-placement)|否|Option.None|**命名参数。** 气泡组件优先显示的位置。<br>**说明：** 当前位置显示不下时，会自动调整位置。初始值为Placement.Bottom。|
|popupColor|?[Color](#class-color)|否|None|**命名参数。** 提示气泡的背景颜色。初始值为Color(0x1000000)。|
|enableArrow|?Bool|否|None|**命名参数。** 是否显示箭头。<br>**说明：** 如果箭头所在方位侧的气泡长度不足以显示下箭头，则会默认不显示箭头。比如：placement设置为Left，但气泡高度小于箭头的宽度（32vp），则实际不会显示箭头。初始值为true。|
|autoCancel|?Bool|否|None|**命名参数。** 页面有操作时，是否自动关闭气泡。初始值为true。|
|onStateChange|Option<([PopupStateChangeParam](#class-popupstatechangeparam)) -> Unit>|否|Option.None|**命名参数。** 弹窗状态变化事件回调，参数为弹窗当前的显示状态。|
|showInSubWindow|?Bool|否|None|**命名参数。** 是否在子窗口显示气泡。初始值为false。|
|backgroundColor|?[Color](#class-color)|否|None|**命名参数。** 提示气泡的背景颜色。初始值为Color(0x1000000)。|
|arrowOffset|?[Length](#interface-length)|否|None|**命名参数。** popup箭头在弹窗处的偏移。<br>**说明：** 箭头在气泡上下方时，数值为0表示箭头居最左侧，偏移量为箭头至最左侧的距离，默认居中。箭头在气泡左右侧时，偏移量为箭头至最上侧的距离，默认居中。如果显示在屏幕边缘，气泡会自动左右偏移，数值为0时箭头始终指向绑定组件。初始值为0.vp。|
|mask|?[Color](#class-color)|否|None|**命名参数。** 提示气泡遮障层的颜色。|
|targetSpace|?[Length](#interface-length)|否|None|**命名参数。** 设置popup与目标的间隙。初始值为0.vp。|
|offset|?[Position](#class-position)|否|None|**命名参数。** popup组件相对于placement设置的显示位置的偏移。<br>**说明：** 不支持设置百分比。 |
|width|?[Length](#interface-length)|否|None|**命名参数。** 弹窗宽度。<br>**说明：**  showInSubWindow=true时最大高度为设备屏幕高度，showInSubWindow=false时最大高度为应用窗口高度。高度限定逻辑=最大高度-状态栏高度（没有时高度为0）-dock栏高度（没有时高度为0）-40VP-40VP。初始值为0.vp。|
|arrowPointPosition|?[ArrowPointPosition](#enum-arrowpointposition)|否|None|**命名参数。** 气泡尖角相对于父组件显示位置，气泡尖角在垂直和水平方向上有 ”Start“、”Center“、”End“三个位置点可选。以上所有位置点均位于父组件区域的范围内，不会超出父组件的边界范围。|
|arrowWidth|?[Length](#interface-length)|否|None|**命名参数。** 箭头宽度。<br>**说明：** 若所设置的箭头宽度超过所在边的长度减去两倍的气泡圆角大小，则不绘制气泡箭头。初始值为16.vp。|
|arrowHeight|?[Length](#interface-length)|否|None|**命名参数。** 箭头高度。<br>**说明：** 不支持设置百分比。初始值为16.vp。|

## class SheetOptions

```cangjie
public class SheetOptions <: BindOptions
```

**功能：** 配置半模态页面的可选属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [BindOptions](#class-bindoptions)

### init(Option\<ResourceColor>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<() -> Unit>, Option\<SheetSize>, Option\<Array\<SheetSize>>, Option\<SheetType>, Option\<Bool>, Option\<Bool>, Option\<BlurStyle>, Option\<Color>, Option\<() -> Unit>, Option\<Bool>, Option\<(SheetDismiss) -> Unit>, Option\<(DismissSheetAction) -> Unit>, Option\<(SpringBackAction) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<(Float32) -> Unit>, Option\<Length>, Option\<Color>, Option\<EdgeStyles>, Option\<Length>, Option\<ShadowOptions>, Option\<SheetMode>, Option\<ScrollSizeMode>)

```cangjie
public init(backgroundColor!: Option<ResourceColor> = Option.None, onAppear!: Option<() -> Unit> = Option.None, onDisappear!: Option<() -> Unit> = Option.None, onWillAppear!: Option<() -> Unit> = Option.None, onWillDisappear!: Option<() -> Unit> = Option.None, height!: Option<SheetSize> = Option.None, detents!: Option<Array<SheetSize>> = Option.None, preferType!: Option<SheetType> = Option.None, showClose!: Option<Bool> = Option.None, dragBar!: Option<Bool> = Option.None, blurStyle!: Option<BlurStyle> = Option.None, maskColor!: Option<Color> = Option.None, title!: Option<() -> Unit> = Option.None, enableOutsideInteractive!: Option<Bool> = Option.None, shouldDismiss!: Option<(SheetDismiss) -> Unit> = Option.None, onWillDismiss!: Option<(DismissSheetAction) -> Unit> = Option.None, onWillSpringBackWhenDismiss!: Option<(SpringBackAction) -> Unit> = Option.None, onHeightDidChange!: Option<(Float32) -> Unit> = Option.None, onDetentsDidChange!: Option<(Float32) -> Unit> = Option.None, onWidthDidChange!: Option<(Float32) -> Unit> = Option.None, onTypeDidChange!: Option<(Float32) -> Unit> = Option.None, borderWidth!: Option<Length> = None, borderColor!: Option<Color> = None, borderStyle!: Option<EdgeStyles> = None, width!: Option<Length> = None, shadow!: Option<ShadowOptions> = None, mode!: Option<SheetMode> = None, scrollSizeMode!: Option<ScrollSizeMode> = None)
```

**功能：** 构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|backgroundColor|Option<[ResourceColor](#interface-resourcecolor)>|否|Option.None|**命名参数。** 半模态页面的背板颜色。默认值为Color.White。|
|onAppear|Option\<() -> Unit>|否|Option.None|**命名参数。** 半模态页面显示（动画结束后）回调函数。|
|onDisappear|Option\<() -> Unit>|否|Option.None|**命名参数。** 半模态页面回退（动画结束后）回调函数。|
|onWillAppear|Option\<() -> Unit>|否|Option.None|**命名参数。** 半模态页面显示（动画开始前）回调函数。|
|onWillDisappear|Option\<() -> Unit>|否|Option.None|**命名参数。** 半模态页面回退（动画开始前）回调函数。<br>**说明：**<br>不允许在onWillDisappear函数中修改状态变量，可能会导致组件行为不稳定。|
|height|Option<[SheetSize](#enum-sheetsize)>|否|Option.None|**命名参数。** 半模态高度。<br>**说明：**<br>底部弹窗竖屏时，当设置detents时，该属性设置无效。<br>底部弹窗竖屏时，最大高度为距离信号栏8vp。<br>底部弹窗横屏时，该属性设置无效，高度为距离屏幕顶部8vp。<br>居中弹窗和跟手弹窗设置类型为SheetSize.Large和SheetSize.Mudium无效，显示默认高度560vp。居中弹窗和跟手弹窗最小高度为320vp，最大高度为窗口短边的90%。当使用Length设置的高度和使用SheetSize.FitContent自适应的高度大于最大高度，则显示最大高度，小于最小高度，则显示最小高度。|
|detents|Option<Array<[SheetSize](#enum-sheetsize)>>|否|Option.None|**命名参数。** 半模态页面的切换高度档位。<br>**说明：**<br>底部弹窗竖屏生效，元组中第一个高度为初始高度。<br>面板可跟手滑动切换档位，松手后是否滑动至目标档位有两个判断条件：速度和距离。速度超过阈值，则执行滑动至与手速方向一致的目标档位；速度小于阈值，则引入距离判断条件，当位移距离>当前位置与目标位置的1/2，滑动至与手速方向一致的目标档位，位移距离当前位置与目标位置的1/2，返回至当前档位。速度阈值：1000，距离阈值：50%。|
|preferType|Option<[SheetType](#enum-sheettype)>|否|Option.None|**命名参数。** 半模态页面的样式。<br>**说明：**<br>preferType不可设置为SheetType.Bottom|
|showClose|Option\<Bool>|否|Option.None|**命名参数。** 是否显示关闭图标，默认显示关闭图标。使用关闭图标关闭半模态页面时，需要在onDisappear回调函数中将isShow参数置为false。|
|dragBar|Option\<Bool>|否|Option.None|**命名参数。** 是否显示控制条。<br>**说明：**<br>半模态面板的dentents属性设置多个不同高度并且设置生效时，默认显示控制条。否则不显示控制条。|
|blurStyle|Option\<[BlurStyle](#enum-blurstyle)>|否|Option.None|**命名参数。** 半模态面板的模糊背景。|
|maskColor|Option<[Color](#class-color)>|否|Option.None|**命名参数。** 半模态页面的背景蒙层颜色。|
|title|Option\<() -> Unit>|否|Option.None|**命名参数。** 半模态面板的标题。<br>**说明：** 仅支持接收@Builder修饰的自定义构建函数。|
|enableOutsideInteractive|Option\<Bool>|否|Option.None|**命名参数。** **命名参数。**  半模态所在页面是否允许交互。<br>**说明：**<br>设置为true时允许交互，不显示蒙层；设置为false时不允许交互，显示蒙层；若不进行设置，默认底部弹窗与居中弹窗不允许交互，跟手弹窗允许交互。当设置为true时，maskColor设置无效。|
|shouldDismiss|Option<([SheetDismiss](#class-sheetdismiss)) -> Unit>|否|Option.None|**命名参数。** 半模态页面交互式关闭回调函数。<br>**说明：**<br>当用户执行下拉关闭/back事件/点击蒙层关闭/关闭按钮关闭交互操作时，如果注册该回调函数，则不会立刻关闭。|
|onWillDismiss|Option<([DismissSheetAction](#class-dismisssheetaction)) -> Unit>|否|Option.None|**命名参数。** 半模态页面的交互式关闭回调函数允许开发者注册，以获取关闭操作的类型，并决定是否关闭半模态状态。<br>**说明：**<br>当用户触发关闭操作时，若已注册回调函数，则不会立即关闭页面，而是由开发者通过回调函数中的reason参数判断关闭操作的类型，进而根据具体原因自主选择是否关闭半模态页面。如果不注册该回调函数，则用户执行关闭操作时，正常关闭半模态，无其他行为。在onWillDismiss回调中，不能再做onWillDismiss拦截。建议在二次确认场景使用。|
|onWillSpringBackWhenDismiss|Option<([SpringBackAction](#class-springbackaction)) -> Unit>|否|Option.None|**命名参数。**  半模态页面交互式关闭前控制回弹函数允许开发者注册，以控制半模态页面交互式关闭时的回弹效果。<br>**说明：**<br>当用户触发执行下拉关闭操作并同时注册该回调函数与shouldDimiss或onWillDismiss时，由开发者控制下滑关闭时是否回弹。在回调函数中可以通过调用springBack来实现回弹效果。也可以通过不调用springBack来取消回弹效果。<br>若不注册该回调函数，但注册shouldDimiss或onWillDismiss时，则默认在下滑关闭时，会触发回弹效果，回弹后再根据shouldDimiss或onWillDismiss内的回调行为决定半模态是否关闭。<br>如果不注册该回调函数，且未注册shouldDimiss或onWillDismiss时，默认在下滑关闭时，触发半模态关闭。|
|onHeightDidChange|Option\<(Float32) -> Unit>|否|Option.None|**命名参数。** **命名参数。**  半模态页面高度变化回调函数。<br>**说明：**<br>底部弹窗时，只有档位变化和拖拽跟手才返回每一帧高度，拉起半模态和避让软键盘只返回最后的高度，其他弹窗只在半模态拉起返回最后高度。返回值为px。|
|onDetentsDidChange|Option\<(Float32) -> Unit>|否|Option.None|**命名参数。**  半模态页面档位变化回调函数。<br>**说明：**<br>底部弹窗时，档位变化返回最后的高度。返回值为px。|
|onWidthDidChange|Option\<(Float32) -> Unit>|否|Option.None|**命名参数。**  半模态页面宽度变化回调函数。<br>**说明：**<br>宽度变化时返回最后的宽度。返回值为px。|
|onTypeDidChange|Option\<(Float32) -> Unit>|否|Option.None|**命名参数。**  半模态页面形态变化回调函数。<br>**说明：**<br>形态变化时返回最后的形态。|
|borderWidth|Option<[Length](#interface-length)>|否|None|**命名参数。**  设置半模态页面的边框宽度。可分别设置4个边框宽度。<br>百分比参数方式：以父元素半模态页面宽的百分比来设置半模态页面的边框宽度。<br>当半模态页面左边框和右边框大于半模态页面宽度，半模态页面上边框和下边框大于半模态页面高度，显示可能不符合预期。<br>**说明：**<br>底部弹窗时，底部边框宽度设置无效。|
|borderColor|Option<[Color](#class-color)>|否|None|**命名参数。**  设置半模态页面的边框颜色。如果使用borderColor属性，需要和borderWidth属性一起使用。<br>**说明：**<br>底部弹窗时，底部边框颜色设置无效。|
|borderStyle|Option<[EdgeStyles](#class-edgestyles)>|否|None|**命名参数。**  设置半模态页面的边框样式。如果使用borderStyle属性，需要和borderWidth属性一起使用。<br>**说明：**<br>底部弹窗时，底部边框样式设置无效。|
|width|Option<[Length](#interface-length)>|否|None|**命名参数。**  设置半模态页面的宽度。百分比参数方式：以父元素宽的百分比来设置半模态页面的宽度。|
|shadow|Option<[ShadowOptions](#class-shadowoptions)>|否|None|**命名参数。** 阴影。<br>初始值：<br>API version 26之前，初始值为ShadowOptions(radius: 0.0)；<br>从API version 26开始，初始值为ShadowOptions(radius: -1.0)。|
|mode|Option<[SheetMode](#enum-sheetmode)>|否|None|**命名参数。**  设置半模态页面的阴影。|
|scrollSizeMode|Option<[ScrollSizeMode](#enum-scrollsizemode)>|否|None|**命名参数。**  设置半模态面板滑动时，内容区域刷新时机。|

## class PopupMessageOptions

```cangjie
public class PopupMessageOptions
```

**功能：** 弹窗信息文本参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var textColor

```cangjie
public var textColor: ?ResourceColor
```

**功能：** 设置弹窗信息文本颜色。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var font

```cangjie
public var font: ?Font
```

**功能：** 设置弹窗信息字体属性。不支持设置family。

**类型：** ?[Font](#class-font)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?ResourceColor, ?Font)

```cangjie
public init(textColor!: ?ResourceColor = None, font!: ?Font = None)
```

**功能：** 构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|textColor|?[ResourceColor](#interface-resourcecolor)|否|None|**命名参数。** 弹窗信息文本颜色。初始值为Color(0x000000)。|
|font|?[Font](#class-font)|否|None|**命名参数。** 弹窗信息字体属性。初始值为Font()。|

## class OverlayOffset

```cangjie
public class OverlayOffset
```

**功能：** 设置浮层的偏移量。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: ?Float64
```

**功能：** 横向偏移量。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: ?Float64
```

**功能：** 纵向偏移量。

**类型：** ?Float64

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Float64, ?Float64)

```cangjie
public init(x!: ?Float64 = None, y!: ?Float64 = None)
```

**功能：** 构造浮层偏移量。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|x|?Float64|否|None|**命名参数。** 横向偏移量。初始值为0.0。|
|y|?Float64|否|None|**命名参数。** 纵向偏移量。初始值为0.0。|

## class EdgeWidths

```cangjie
public class EdgeWidths
```

**功能：** 设置弹窗背板的边框宽度。引入该对象时，至少传入一个参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var top

```cangjie
public var top: ?Length
```

**功能：** 上侧边框宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var right

```cangjie
public var right: ?Length
```

**功能：** 右侧边框宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var bottom

```cangjie
public var bottom: ?Length
```

**功能：** 下侧边框宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var left

```cangjie
public var left: ?Length
```

**功能：** 左侧边框宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(top!: ?Length = None, right!: ?Length = None, bottom!: ?Length = None, left!: ?Length = None)
```

**功能：** 构造EdgeWidths对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|top|?[Length](#interface-length)|否|None|**命名参数。** 上侧边框宽度。初始值为0.vp。|
|right|?[Length](#interface-length)|否|None|**命名参数。** 右侧边框宽度。初始值为0.vp。|
|bottom|?[Length](#interface-length)|否|None|**命名参数。** 下侧边框宽度。初始值为0.vp。|
|left|?[Length](#interface-length)|否|None|**命名参数。** 左侧边框宽度。初始值为0.vp。|

## class ResizableOptions

```cangjie
public class ResizableOptions
```

**功能：** 图像拉伸时可调整大小的图像选项，用于定义图片中可拉伸区域与固定不变的区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### var slice

```cangjie
public var slice: ?EdgeWidths
```

**功能：** 边框宽度类型，用于描述组件边框不同方向的宽度。

> **说明：**
>
> - 只有当bottom和right同时大于0时，该属性生效。
> - 当设置了top时，图片顶部拉伸，图片的像素值保持不变。
> - 当设置了right时，图片右部拉伸，图片的像素值保持不变。
> - 当设置了bottom时，图片底部拉伸，图片的像素值保持不变。
> - 当设置了left时，图片左部拉伸，图片的像素值保持不变。
> - 每个方向的宽度默认值为0，传入数字时默认单位为vp。

**类型：** ?[EdgeWidths](#class-edgewidths)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### init(?EdgeWidths)

```cangjie
public init(slice!: ?EdgeWidths)
```

**功能：** 构造ResizableOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|slice|?[EdgeWidths](#class-edgewidths)|是|-|**命名参数。** 边框宽度类型，用于描述组件边框不同方向的宽度。|

## class BindOptions

```cangjie
public open class BindOptions
```

**功能：** 配置半模态页面的可选属性

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?ResourceColor, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?() -> Unit)

```cangjie
public init(backgroundColor!: ?ResourceColor = None, onAppear!: ?() -> Unit = None, onDisappear!: ?() -> Unit = None, onWillAppear!: ?() -> Unit = None, onWillDisappear!: ?() -> Unit = None)
```

**功能：** 配置半模态页面的可选属性构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|backgroundColor|?[ResourceColor](#interface-resourcecolor)|否|None|**命名参数。** 半模态页面的背板颜色。默认值：**Color.White**。|
|onAppear|?() -> Unit|否|None|**命名参数。** 半模态页面显示（动画结束后）回调函数。|
|onDisappear|?() -> Unit|否|None|**命名参数。** 半模态页面回退（动画结束后）回调函数。|
|onWillAppear|?() -> Unit|否|None|**命名参数。** 半模态页面显示（动画开始前）回调函数。|
|onWillDisappear|?() -> Unit|否|None|**命名参数。** 半模态页面回退（动画开始前）回调函数。<br>**说明：** 不允许在onWillDisappear函数中修改状态变量，可能会导致组件行为不稳定。|

## class ContentCoverOptions

```cangjie
public class ContentCoverOptions <: BindOptions
```

**功能：** 全屏模态页面转场

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：**

- [BindOptions](#class-bindoptions)

### init(?ModalTransition, ?(DismissContentCoverAction) -> Unit, ?TransitionEffect, ?ResourceColor, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?() -> Unit)

```cangjie
public init(
    modalTransition!: ?ModalTransition = Option.None,
    onWillDismiss!: ?(DismissContentCoverAction) -> Unit = Option.None,
    transition!: ?TransitionEffect = Option.None,
    backgroundColor!: ?ResourceColor = Option.None,
    onAppear!: ?() -> Unit = Option.None,
    onDisappear!: ?() -> Unit = Option.None,
    onWillAppear!: ?() -> Unit = Option.None,
    onWillDisappear!: ?() -> Unit = Option.None
)
```

**功能：** 构造一个ContentCoverOptions类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|modalTransition|?[ModalTransition](#enum-modaltransition)|否|Option.None|**命名参数。** 全屏模态页面的转场方式。|
|onWillDismiss|?([DismissContentCoverAction](#class-dismisscontentcoveraction))-> Unit|否|Option.None|**命名参数。** 内容覆盖交互式关闭时的回调函数。|
|transition|?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)|否|Option.None|**命名参数。** 全屏模态页面交互式关闭回调函数。|
|backgroundColor|?[ResourceColor](#interface-resourcecolor)|否|Option.None|**命名参数。** sheet的背景色。默认值：**Color.White**。|
|onAppear|?() -> Unit|否|Option.None|**命名参数。** 全模态页面显示（动画结束后）回调函数。|
|onDisappear|?() -> Unit|否|Option.None|**命名参数。** 全模态页面回退（动画结束后）回调函数。|
|onWillAppear|?() -> Unit|否|Option.None|**命名参数。** 全模态页面显示（动画开始前）回调函数。|
|onWillDisappear|?() -> Unit|否|Option.None|**命名参数。** 全模态页面回退（动画开始前）回调函数。|

## class SheetDismiss

```cangjie
public class SheetDismiss
```

**功能：** 控制半模态的关闭类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**功能：** 半模态面板关闭回调函数。开发者需要退出时调用，不需要退出时无需调用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class SpringBackAction

```cangjie
public class SpringBackAction
```

**功能：** 控制半模态关闭前的回弹类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func springBack()

```cangjie
public func springBack(): Unit
```

**功能：** 半模态页面关闭前控制回弹函数，开发者需要半模态回弹时调用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class Rectangle

```cangjie
public class Rectangle
```

**功能：** 定义区域位置类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var x

```cangjie
public var x: ?Length
```

**功能：** 触摸点相对于组件左上角的x轴坐标。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var y

```cangjie
public var y: ?Length
```

**功能：** 触摸点相对于组件左上角的y轴坐标。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var width

```cangjie
public var width: ?Length
```

**功能：** 触摸热区的宽度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var height

```cangjie
public var height: ?Length
```

**功能：** 触摸热区的高度。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Length, ?Length, ?Length, ?Length)

```cangjie
public init(x!: ?Length = None, y!: ?Length = None, width!: ?Length = None, height!: ?Length = None)
```

**功能：** 构造一个Rectangle类型的对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|x|?[Length](#interface-length)|否|None|**命名参数。** 触摸点相对于组件左上角的x轴坐标。初始值为0.vp。|
|y|?[Length](#interface-length)|否|None|**命名参数。** 触摸点相对于组件左上角的y轴坐标。初始值为0.vp。|
|width|?[Length](#interface-length)|否|None|**命名参数。** 触摸热区的宽度。初始值为100.percent。|
|height|?[Length](#interface-length)|否|None|**命名参数。** 触摸热区的高度。初始值为100.percent。|

## class DismissPopupAction

```cangjie
public class DismissPopupAction
```

**功能：** 设置popup交互式关闭拦截开关及拦截回调函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### let reason

```cangjie
public let reason: DismissReason
```

**功能：** 关闭原因，返回本次拦截popup消失的事件原因。

**类型：** [DismissReason](#enum-dismissreason)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**功能：** 半模态页面关闭回调函数。开发者需要退出页面时调用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class ContextMenuOptions

```cangjie
public class ContextMenuOptions
```

**功能：** 配置弹出菜单的参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var offset

```cangjie
public var offset: ?Position
```

**功能：** 菜单弹出位置的偏移量，不会导致菜单显示超出屏幕范围。

**类型：** ?[Position](#class-position)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var placement

```cangjie
public var placement: Option<Placement>
```

**功能：** 菜单组件优先显示的位置，当前位置显示不下时，会自动调整位置。

**类型：** Option<[Placement](#enum-placement)>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var enableArrow

```cangjie
public var enableArrow: ?Bool
```

**功能：** 是否显示箭头。如果菜单的大小和位置不足以放置箭头时，不会显示箭头。

**类型：** ?Bool

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var arrowOffset

```cangjie
public var arrowOffset: ?Length
```

**功能：** 箭头在菜单处的偏移。偏移量必须合法且转换为具体数值时大于0才会生效，另外该值生效时不会导致箭头超出菜单四周的安全距离。

**类型：** ?[Length](#interface-length)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var preview

```cangjie
public var preview: ?CustomBuilder
```

**功能：** 长按悬浮菜单或使用bindContextMenu显示菜单的预览内容样式，为用户自定义的内容。

**类型：** ?[CustomBuilder](#type-custombuilder)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var previewAnimationOptions

```cangjie
public var previewAnimationOptions: ?ContextMenuAnimationOptions
```

**功能：** 控制长按预览显示动画开始倍率和结束倍率（相对预览原图比例）。

**类型：** ?[ContextMenuAnimationOptions](#class-contextmenuanimationoptions)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onAppear

```cangjie
public var onAppear: ?() -> Unit
```

**功能：** 菜单弹出时的事件回调。

**类型：** ?() -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var onDisappear

```cangjie
public var onDisappear: ?() -> Unit
```

**功能：** 菜单消失时的事件回调。

**类型：** ?() -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var aboutToAppear

```cangjie
public var aboutToAppear: ?() -> Unit
```

**功能：** 菜单显示动效前的事件回调。

**类型：** ?() -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var aboutToDisappear

```cangjie
public var aboutToDisappear: ?() -> Unit
```

**功能：** 菜单退出动效前的事件回调。

**类型：** ?() -> Unit

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var backgroundColor

```cangjie
public var backgroundColor: ?ResourceColor
```

**功能：** 弹窗背板颜色。

**类型：** ?[ResourceColor](#interface-resourcecolor)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var backgroundBlurStyle

```cangjie
public var backgroundBlurStyle: ?BlurStyle
```

**功能：** 弹窗背板模糊材质。

**类型：** ?[BlurStyle](#enum-blurstyle)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**功能：** 设置菜单显示和退出的过渡效果。

**类型：** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?Position, Option\<Placement>, ?Bool, ?Length, Option\<() -> Unit>, ?ContextMenuAnimationOptions, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?() -> Unit, ?ResourceColor, ?BlurStyle, ?TransitionEffect, ?BorderRadiuses, ?Margin)

```cangjie
public init(
    offset!: ?Position = None,
    placement!: Option<Placement> = Option.None,
    enableArrow!: ?Bool = None,
    arrowOffset!: ?Length = None,
    preview!: Option<() -> Unit> = Option.None,
    previewAnimationOptions!: ?ContextMenuAnimationOptions = None,
    onAppear!: ?() -> Unit = None,
    onDisappear!: ?() -> Unit = None,
    aboutToAppear!: ?() -> Unit = None,
    aboutToDisappear!: ?() -> Unit = None,
    backgroundColor!: ?ResourceColor = None,
    backgroundBlurStyle!: ?BlurStyle = Option.None,
    transition!: ?TransitionEffect = None,
    borderRadius!: ?BorderRadiuses = None,
    layoutRegionMargin!: ?Margin = None
)
```

**功能：** 创建ContextMenuOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|offset|?[Position](#class-position)|否|None|**命名参数。** 菜单弹出位置的偏移量，不会导致菜单显示超出屏幕范围。<br> **说明：**<br> 菜单类型为相对⽗组件区域弹出时，⾃动根据菜单位置属性 (placement)将区域的宽或⾼计⼊偏移量中。<br> 当菜单相对父组件出现在上侧时（placement设置为Placement.TopLeft，Placement.Top，Placement.TopRight），x为正值，菜单相对组件向右进行偏移，y为正值，菜单相对组件向上进行偏移。<br> 当菜单相对父组件出现在下侧时（placement设置为Placement.BottomLeft，Placement.Bottom，Placement.BottomRight），x为正值，菜单相对组件向右进行偏移，y为正值，菜单相对组件向下进行偏移。<br> 当菜单相对父组件出现在左侧时（placement设置为Placement.LeftTop，Placement.Left，Placement.LeftBottom），x为正值，菜单相对组件向左进行偏移，y为正值，菜单相对组件向下进行偏移。<br> 当菜单相对父组件出现在右侧时（placement设置为Placement.RightTop，Placement.Right，Placement.RightBottom），x为正值，菜单相对组件向右进行偏移，y为正值，菜单相对组件向下进行偏移。<br> 如果菜单调整了显示位置（与placement初始值主方向不⼀致），则偏移值 (offset) 失效。|
|placement|Option\<[Placement](#enum-placement)>|否|Option.None|**命名参数。** 菜单组件优先显示的位置，当前位置显示不下时，会自动调整位置。<br> **说明：**<br> placement值设置为undefined、null或没有设置此选项时，按未设置placement处理，当使用bindMenu，按初始值：Placement.BottomLeft设置。|
|enableArrow|?Bool|否|None| **命名参数。** 是否显示箭头。如果菜单的大小和位置不足以放置箭头时，不会显示箭头。<br> **说明：** <br> enableArrow为true时，placement未设置或者值为非法值，默认在目标物上方显示，否则按照placement的位置优先显示。当前位置显示不下时，会自动调整位置，enableArrow为undefined时，不显示箭头。|
|arrowOffset|?[Length](#interface-length)|否|None| **命名参数。** 箭头在菜单处的偏移。偏移量必须合法且转换为具体数值时大于0才会生效，另外该值生效时不会导致箭头超出菜单四周的安全距离。<br> 单位：vp<br> **说明：**<br> 箭头距菜单四周的安全距离为菜单圆角大小与箭头宽度的一半之和。<br> 根据配置的placement来计算是在水平还是垂直方向上偏移。<br> 箭头在菜单水平方向时，偏移量为箭头至最左侧箭头安全距离处的距离。箭头在菜单垂直方向时，偏移量为箭头至最上侧箭头安全距离处的距离。<br> 根据配置的placement的不同，箭头展示的默认位置不同：<br> 在菜单不发生避让的情况下，placement设置为Placement.Top、Placement.Bottom时，箭头显示在水平方向且默认居中；<br> placement设置为Placement.Left、Placement.Right时，箭头显示在垂直方向且默认居中；<br> placement设置为Placement.TopLeft、Placement.BottomLeft时，箭头默认显示在水平方向，且距离菜单左侧边缘距离为箭头安全距离；<br> placement设置为Placement.TopRight、Placement.BottomRight时，箭头默认显示在水平方向，且距离菜单右侧距离为箭头安全距离；<br> placement设置为Placement.LeftTop、Placement.RightTop时，箭头默认显示在垂直方向，且距离菜单上侧距离为箭头安全距离；<br> placement设置为Placement.LeftBottom、Placement.RightBottom时，箭头默认显示在垂直方向，且距离菜单下侧距离为箭头安全距离。|
|preview|Option\<() -> Unit>|否|Option.None| **命名参数。** 长按悬浮菜单或使用bindContextMenu显示菜单的预览内容样式，为用户自定义的内容。<br> **说明：** <br> - 仅支持接收@Builder修饰的自定义构建函数。<br> - 不支持responseType为ResponseType.RightClick时触发，如果responseType为ResponseType.RightClick，则不会显示预览内容。<br> - 当未设置preview参数时，enableArrow参数生效。<br> - 当preview参数设置为CustomBuilder时，enableArrow为true时也不显示箭头。|
|previewAnimationOptions|?[ContextMenuAnimationOptions](#class-contextmenuanimationoptions)|否|None|**命名参数。** 控制长按预览显示动画开始倍率和结束倍率（相对预览原图比例）。|
|onAppear|?() -> Unit|否|None| **命名参数。** 菜单弹出时的事件回调。|
|onDisappear|?() -> Unit|否|None| **命名参数。** 菜单消失时的事件回调。|
|aboutToAppear|?() -> Unit|否|None| **命名参数。** 菜单显示动效前的事件回调。|
|aboutToDisappear|?() -> Unit|否|None| **命名参数。** 菜单退出动效前的事件回调。|
|backgroundColor|?[ResourceColor](#interface-resourcecolor)|否|None|**命名参数。** 弹窗背板颜色。初始值为Color.Transparent。|
|backgroundBlurStyle|?[BlurStyle](#enum-blurstyle)|否|Option.None| **命名参数。** 弹窗背板模糊材质。|
|transition|?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)|否|None| **命名参数。** 菜单显示和退出的过渡效果。<br> **说明：**<br> 菜单退出动效过程中，进行横竖屏切换，菜单会避让。二级菜单不继承自定义动效。弹出过程可以点击二级菜单，退出动效执行过程不允许点击二级菜单。<br> 详细描述见TransitionEffect对象说明。|
|borderRadius|?[BorderRadiuses](#class-borderradiuses)|否|None| **命名参数。** 设置菜单显示区域的圆角。|
|layoutRegionMargin|?[Margin](#class-margin)|否|None| **命名参数。** 设置菜单的布局区域的边距。|

## class DismissContentCoverAction

```cangjie
public class DismissContentCoverAction
```

**功能：** 用于处理全屏模态页面关闭逻辑的核心回调类，负责在用户触发关闭操作时，通过回调机制拦截关闭行为。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### let reason

```cangjie
public let reason: DismissReason
```

**功能：** 关闭原因类型。

**类型：** [DismissReason](#enum-dismissreason)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**功能：** 显式触发模态页面关闭操作，是唯一控制关闭的入口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## class ContextMenuAnimationOptions

```cangjie
public class ContextMenuAnimationOptions
```

**功能：** 控制长按预览显示动画开始倍率和结束倍率（相对预览原图比例）参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var scale

```cangjie
public var scale: ?VArray<Float64, $2>
```

**功能：** 动画开始和结束时相对预览原图缩放比例。

**类型：** ?VArray<Float64, $2>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var transition

```cangjie
public var transition: ?TransitionEffect
```

**功能：** 设置菜单显示和退出的过渡效果。

**类型：** ?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var hoverScale

```cangjie
public var hoverScale: ?VArray<Float64, $2>
```

**功能：** 设置预览自定义长按场景下，浮起原组件截图的缩放动画开始和结束时相对预览原图缩放比例，且有与预览图的切换的过渡动效。

**类型：** ?VArray<Float64, $2>

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### init(?VArray\<Float64, \$2>, ?TransitionEffect, ?VArray\<Float64, \$2>)

```cangjie
public init(scale!: ?VArray<Float64, $2> = None, transition!: ?TransitionEffect = None, hoverScale!: ?VArray<Float64, $2> = None)
```

**功能：** 构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|scale|?VArray<Float64, $2>|否|None| **命名参数。** 动画开始和结束时相对预览原图缩放比例。<br> **说明：** 缩放比例需要根据实际开发场景设置，建议设置值为小于预览图宽度或布局的最大限制。|
|transition|?[TransitionEffect](./cj-animation-transition.md#class-transitioneffect)|否|None| **命名参数。** 菜单显示和退出的过渡效果。<br> **说明：** 菜单退出动效过程中，进行横竖屏切换，菜单会避让。二级菜单不继承自定义动效。弹出过程可以点击二级菜单，退出动效执行过程不允许点击二级菜单。详细描述见TransitionEffect对象说明。|
|hoverScale|?VArray<Float64, $2>|否|None| **命名参数。** 预览自定义长按场景下，浮起原组件截图的缩放动画开始和结束时相对预览原图缩放比例，且有与预览图的切换的过渡动效。<br> **说明：** 倍率设置参数小于等于0时，不生效。<br> 设置transition接口时，不生效。<br>使用此接口且同时使用scale接口时，scale接口起始值不生效。<br> 为保障最佳体验，最终预览图尺寸不建议小于原组件截图尺寸。当前预览动效宽高会受组件截图和自定义预览大小影响，请根据实际使用情况自行保障展示效果。|

## class DismissSheetAction

```cangjie
public class DismissSheetAction
```

**功能：** 半模态页面关闭回调函数类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### var reason

```cangjie
public var reason: DismissReason
```

**功能：** 半模态页面关闭原因。

**类型：** [DismissReason](#enum-dismissreason)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func dismiss()

```cangjie
public func dismiss(): Unit
```

**功能：** 半模态页面关闭回调函数。开发者需要退出页面时调用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum LengthUnit

```cangjie
public enum LengthUnit
```

**功能：** 长度单位。

**扩展：**

- [extend LengthUnit <: Equatable\<LengthUnit>](#extend-lengthunit--equatablelengthunit)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**父类型：** Equatable\<[LengthUnit](#enum-lengthunit)>

### Px

```cangjie
Px
```

**功能：** 基本像素单位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vp

```cangjie
Vp
```

**功能：** 屏幕密度单位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fp

```cangjie
Fp
```

**功能：** 字体像素单位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Percent

```cangjie
Percent
```

**功能：** 百分比。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Lpx

```cangjie
Lpx
```

**功能：** 逻辑像素单位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### func getValue()

```cangjie
public func getValue(): Int32
```

**功能：** 获取LengthUnit的值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|Int32|LengthUnit的值。|

### static func parse(Int32)

```cangjie
public static func parse(value: Int32): LengthUnit
```

**功能：** 解析Int32值为LengthUnit。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|value|Int32|是|-|要解析的值。|

**返回值：**

|类型|说明|
|:----|:----|
|[LengthUnit](#enum-lengthunit)|解析后的LengthUnit。|

## enum ModalTransition

```cangjie
public enum ModalTransition
```

**功能：** 全屏模态切换动画。

**扩展：**

- [extend ModalTransition <: Equatable\<ModalTransition>](#extend-modaltransition--equatablemodaltransition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 全屏模态上下切换动画。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 全屏模态无转场动画。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Alpha

```cangjie
Alpha
```

**功能：** 全屏模态透明度渐变动画。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SheetSize

```cangjie
public enum SheetSize
```

**功能：** 设置半模态页面的切换高度档位。

**扩展：**

- [extend SheetSize <: Equatable\<SheetSize>](#extend-sheetsize--equatablesheetsize)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Medium

```cangjie
Medium
```

**功能：** 指定半模态高度为屏幕高度一半。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Large

```cangjie
Large
```

**功能：** 指定半模态高度几乎为屏幕高度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FitContent

```cangjie
FitContent
```

**功能：** 指定半模态高度为适应内容的高度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SheetType

```cangjie
public enum SheetType
```

**功能：** 设置半模态弹窗的样式。

**扩展：**

- [extend SheetType <: Equatable\<SheetType>](#extend-sheettype--equatablesheettype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 底部弹窗。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 居中弹窗。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Popup

```cangjie
Popup
```

**功能：** 跟手弹窗。跟手弹窗面板不支持跟手滑动，下滑面板不关闭。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SheetMode

```cangjie
public enum SheetMode
```

**功能：** 设置半模态页面的显示层级。

**扩展：**

- [extend SheetMode <: Equatable\<SheetMode>](#extend-sheetmode--equatablesheetmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Overlay

```cangjie
Overlay
```

**功能：** 设置半模态面板在当前UIContext内顶层显示，在所有页面之上。和弹窗类组件显示在一个层级。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Embedded

```cangjie
Embedded
```

**功能：** 设置半模态面板在当前页面内的顶层显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ScrollSizeMode

```cangjie
public enum ScrollSizeMode
```

**功能：** 设置半模态面板滑动时，内容区域刷新时机。

**扩展：**

- [extend ScrollSizeMode <: Equatable\<ScrollSizeMode>](#extend-scrollsizemode--equatablescrollsizemode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FollowDetent

```cangjie
FollowDetent
```

**功能：** 设置半模态面板跟手滑动结束后更新内容显示区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Continuous

```cangjie
Continuous
```

**功能：** 设置半模态面板在滑动过程中持续更新内容显示区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum KeySource

```cangjie
public enum KeySource
```

**功能：** 按键来源。

**扩展：**

- [extend KeySource <: Equatable\<KeySource>](#extend-keysource--equatablekeysource)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Unknown

```cangjie
Unknown
```

**功能：** 输入设备类型未知。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Keyboard

```cangjie
Keyboard
```

**功能：** 键盘按键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum KeyType

```cangjie
public enum KeyType
```

**功能：** 按键的类型。

**扩展：**

- [extend KeyType <: Equatable\<KeyType>](#extend-keytype--equatablekeytype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Unknown

```cangjie
Unknown
```

**功能：** 未知类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Down

```cangjie
Down
```

**功能：** 按键按下。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Up

```cangjie
Up
```

**功能：** 按键释放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ModifierKey

```cangjie
public enum ModifierKey
```

**功能：** 输入法修饰键类型。

**扩展：**

- [extend ModifierKey <: Equatable\<ModifierKey>](#extend-modifierkey--equatablemodifierkey)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ctrl

```cangjie
Ctrl
```

**功能：** 表示键盘上Ctrl键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Shift

```cangjie
Shift
```

**功能：** 表示键盘上Shift键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Alt

```cangjie
Alt
```

**功能：** 表示键盘上Alt键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FunctionKey

```cangjie
public enum FunctionKey
```

**功能：** 键盘功能键。

**扩展：**

- [extend FunctionKey <: CombinationKeyType](#extend-functionkey--combinationkeytype)
- [extend FunctionKey <: Equatable\<FunctionKey>](#extend-functionkey--equatablefunctionkey)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Esc

```cangjie
Esc
```

**功能：** Escape键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F1

```cangjie
F1
```

**功能：** F1键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F2

```cangjie
F2
```

**功能：** F2键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F3

```cangjie
F3
```

**功能：** F3键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F4

```cangjie
F4
```

**功能：** F4键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F5

```cangjie
F5
```

**功能：** F5键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F6

```cangjie
F6
```

**功能：** F6键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F7

```cangjie
F7
```

**功能：** F7键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F8

```cangjie
F8
```

**功能：** F8键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F9

```cangjie
F9
```

**功能：** F9键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F10

```cangjie
F10
```

**功能：** F10键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F11

```cangjie
F11
```

**功能：** F11键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### F12

```cangjie
F12
```

**功能：** F12键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Tab

```cangjie
Tab
```

**功能：** Tab键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum DataPanelType

```cangjie
public enum DataPanelType
```

**功能：** 数据面板类型。

**扩展：**

- [extend DataPanelType <: Equatable\<DataPanelType>](#extend-datapaneltype--equatabledatapaneltype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Circle

```cangjie
Circle
```

**功能：** 环形数据面板。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Line

```cangjie
Line
```

**功能：** 线型数据面板。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ItemState

```cangjie
public enum ItemState
```

**功能：** 项目状态。

**扩展：**

- [extend ItemState <: Equatable\<ItemState>](#extend-itemstate--equatableitemstate)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 正常状态，右侧文本按钮正常显示，可点击进入下一个StepperItem。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Disabled

```cangjie
Disabled
```

**功能：** 不可用状态，右侧文本按钮灰度显示，不可点击进入下一个StepperItem。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Waiting

```cangjie
Waiting
```

**功能：** 等待状态，右侧文本按钮不显示，显示等待进度条，不可点击进入下一个StepperItem。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Skip

```cangjie
Skip
```

**功能：** 跳过状态，右侧文本按钮默认显示"跳过"，此时可在Stepper的onSkip回调中自定义相关逻辑。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum RefreshStatus

```cangjie
public enum RefreshStatus
```

**功能：** 下拉状态。

**扩展：**

- [extend RefreshStatus <: Equatable\<RefreshStatus>](#extend-refreshstatus--equatablerefreshstatus)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Inactive

```cangjie
Inactive
```

**功能：** 下拉刷新的刷新状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Drag

```cangjie
Drag
```

**功能：** 下拉中，下拉距离小于刷新距离。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OverDrag

```cangjie
OverDrag
```

**功能：** 下拉中，下拉距离超过刷新距离。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Refresh

```cangjie
Refresh
```

**功能：** 下拉后，弹回到刷新距离并进入刷新状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Done

```cangjie
Done
```

**功能：** 刷新结束，返回初始状态（顶部）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SeekMode

```cangjie
public enum SeekMode
```

**功能：** 跳转模式。

**扩展：**

- [extend SeekMode <: Equatable\<SeekMode>](#extend-seekmode--equatableseekmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PreviousKeyframe

```cangjie
PreviousKeyframe
```

**功能：** 跳转到前一个最近的关键帧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NextKeyframe

```cangjie
NextKeyframe
```

**功能：** 跳转到后一个最近的关键帧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ClosestKeyframe

```cangjie
ClosestKeyframe
```

**功能：** 跳转到最近的关键帧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Accurate

```cangjie
Accurate
```

**功能：** 精准跳转，不论是否为关键帧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum PlaybackSpeed

```cangjie
public enum PlaybackSpeed
```

**功能：** 定义播放速度。

**扩展：**

- [extend PlaybackSpeed <: Equatable\<PlaybackSpeed>](#extend-playbackspeed--equatableplaybackspeed)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpeedForward075X

```cangjie
SpeedForward075X
```

**功能：** 0.75倍速播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpeedForward100X

```cangjie
SpeedForward100X
```

**功能：** 1.00倍速播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpeedForward125X

```cangjie
SpeedForward125X
```

**功能：** 1.25倍速播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpeedForward175X

```cangjie
SpeedForward175X
```

**功能：** 1.75倍速播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpeedForward200X

```cangjie
SpeedForward200X
```

**功能：** 2.00倍速播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SelectStatus

```cangjie
public enum SelectStatus
```

**功能：** 多选框选择状态类型。

**扩展：**

- [extend SelectStatus <: Equatable\<SelectStatus>](#extend-selectstatus--equatableselectstatus)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### All

```cangjie
All
```

**功能：** 群组多选择框全部选择。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Part

```cangjie
Part
```

**功能：** 群组多选择框部分选择。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 群组多选择框全部没有选择。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum AnimationStatus

```cangjie
public enum AnimationStatus
```

**功能：** 动画播放状态。

**扩展：**

- [extend AnimationStatus <: Equatable\<AnimationStatus>](#extend-animationstatus--equatableanimationstatus)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Initial

```cangjie
Initial
```

**功能：** 动画初始状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Running

```cangjie
Running
```

**功能：** 动画正在播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Paused

```cangjie
Paused
```

**功能：** 动画已暂停。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Stopped

```cangjie
Stopped
```

**功能：** 动画已停止。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FillMode

```cangjie
public enum FillMode
```

**功能：** 当前播放方向下，动画开始前和结束后的状态。

**扩展：**

- [extend FillMode <: Equatable\<FillMode>](#extend-fillmode--equatablefillmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 动画未执行时不会将任何样式应用于目标，动画播放完成之后恢复初始默认状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Forwards

```cangjie
Forwards
```

**功能：** 目标将保留动画执行期间最后一个关键帧的状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Backwards

```cangjie
Backwards
```

**功能：** 动画将在应用于目标时立即应用第一个关键帧中定义的值，并在delay期间保留此值。第一个关键帧取决于playMode，playMode为Normal或Alternate时为from的状态，playMode为Reverse或AlternateReverse时为to的状态。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Both

```cangjie
Both
```

**功能：** 动画将遵循Forwards和Backwards的规则，从而在两个方向上扩展动画属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SwipeEdgeEffect

```cangjie
public enum SwipeEdgeEffect
```

**功能：** 滑动效果。

**扩展：**

- [extend SwipeEdgeEffect <: Equatable\<SwipeEdgeEffect>](#extend-swipeedgeeffect--equatableswipeedgeeffect)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Spring

```cangjie
Spring
```

**功能：** ListItem划动距离超过划出组件大小后可以继续划动，松手后按照弹簧阻尼曲线回弹。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** ListItem划动距离不能超过划出组件大小。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SharedTransitionEffectType

```cangjie
public enum SharedTransitionEffectType
```

**功能：** 共享元素转场动效类型。

**扩展：**

- [extend SharedTransitionEffectType <: Equatable\<SharedTransitionEffectType>](#extend-sharedtransitioneffecttype--equatablesharedtransitioneffecttype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Static

```cangjie
Static
```

**功能：** 目标页面元素的位置保持不变，可以配置透明度动画。目前，只有为重定向到目标页面而配置的静态效果才会生效。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Exchange

```cangjie
Exchange
```

**功能：** 将源页面元素移动到目标页面元素位置并适当缩放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ScrollState

```cangjie
public enum ScrollState
```

**功能：** 设置当前滑动状态

**扩展：**

- [extend ScrollState <: Equatable\<ScrollState>](#extend-scrollstate--equatablescrollstate)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Idle

```cangjie
Idle
```

**功能：** 未滑动状态

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Scroll

```cangjie
Scroll
```

**功能：** 手指拖动状态

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fling

```cangjie
Fling
```

**功能：** 拖拽结束之后的惯性滑动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageSmoothingQuality

```cangjie
public enum ImageSmoothingQuality
```

**功能：** 设置图像平滑度。

**扩展：**

- [extend ImageSmoothingQuality <: Equatable\<ImageSmoothingQuality>](#extend-imagesmoothingquality--equatableimagesmoothingquality)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Low

```cangjie
Low
```

**功能：** 低画质。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Medium

```cangjie
Medium
```

**功能：** 中画质。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### High

```cangjie
High
```

**功能：** 高画质。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum GestureMask

```cangjie
public enum GestureMask
```

**功能：** 手势掩码。

**扩展：**

- [extend GestureMask <: Equatable\<GestureMask>](#extend-gesturemask--equatablegesturemask)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 不屏蔽子组件的手势，按照默认手势识别顺序进行识别。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### IgnoreInternal

```cangjie
IgnoreInternal
```

**功能：** 屏蔽子组件的手势，包括子组件上系统内置的手势，如子组件为List组件时，内置的滑动手势同样会被屏蔽。若父子组件区域存在部分重叠，则只会屏蔽父子组件重叠的部分。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SwipeDirection

```cangjie
public enum SwipeDirection
```

**功能：** 触发滑动手势的滑动方向。

**扩展：**

- [extend SwipeDirection <: Equatable\<SwipeDirection>](#extend-swipedirection--equatableswipedirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Horizontal

```cangjie
Horizontal
```

**功能：** 水平方向，手指滑动方向与x轴夹角小于45度时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vertical

```cangjie
Vertical
```

**功能：** 竖直方向，手指滑动方向与y轴夹角小于45度时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### All

```cangjie
All
```

**功能：** 所有方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum PanDirection

```cangjie
public enum PanDirection
```

**功能：** 拖动手势方向。

**扩展：**

- [extend PanDirection <: Equatable\<PanDirection>](#extend-pandirection--equatablepandirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 所有方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 向左拖动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 向右拖动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Horizontal

```cangjie
Horizontal
```

**功能：** 水平方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Up

```cangjie
Up
```

**功能：** 向上拖动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Down

```cangjie
Down
```

**功能：** 向下拖动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vertical

```cangjie
Vertical
```

**功能：** 竖直方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### All

```cangjie
All
```

**功能：** 所有方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Computed(UInt32)

```cangjie
Computed(UInt32)
```

**功能：** 支持逻辑与(&)和逻辑或(|)运算。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### operator func |(PanDirection)

```cangjie
public operator func |(right: PanDirection): PanDirection
```

**功能：** 对PanDirection执行逻辑或(|)运算。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|right|[PanDirection](#enum-pandirection)|是|-|要进行逻辑或运算的PanDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|[PanDirection](#enum-pandirection)|逻辑或运算的结果。|

### operator func &(PanDirection)

```cangjie
public operator func &(right: PanDirection): PanDirection
```

**功能：** 对PanDirection执行逻辑与(&)运算。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|right|[PanDirection](#enum-pandirection)|是|-|要进行逻辑与运算的PanDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|[PanDirection](#enum-pandirection)|逻辑与运算的结果。|

## enum GestureMode

```cangjie
public enum GestureMode
```

**功能：** 组合手势的识别模式。

**扩展：**

- [extend GestureMode <: Equatable\<GestureMode>](#extend-gesturemode--equatablegesturemode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Sequence

```cangjie
Sequence
```

**功能：** 顺序识别，按照手势的注册顺序识别手势，直到所有手势识别成功。若有一个手势识别失败，后续手势识别均失败。顺序识别手势组仅有最后一个手势可以响应onActionEnd。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Parallel

```cangjie
Parallel
```

**功能：** 并发识别，注册的手势同时识别，直到所有手势识别结束，手势识别互相不影响。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Exclusive

```cangjie
Exclusive
```

**功能：** 互斥识别，注册的手势同时识别，若有一个手势识别成功，则结束手势识别。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum InteractionHand

```cangjie
public enum InteractionHand
```

**功能：** 定义事件是由左手点击触发还是右手点击触发。

**扩展：**

- [extend InteractionHand <: Equatable\<InteractionHand>](#extend-interactionhand--equatableinteractionhand)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### None

```cangjie
None
```

**功能：** 未指定。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Left

```cangjie
Left
```

**功能：** 左手交互。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Right

```cangjie
Right
```

**功能：** 右手交互。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## enum Axis

```cangjie
public enum Axis
```

**功能：** 轴方向。

**扩展：**

- [extend Axis <: Equatable\<Axis>](#extend-axis--equatableaxis)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vertical

```cangjie
Vertical
```

**功能：** 方向为纵向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Horizontal

```cangjie
Horizontal
```

**功能：** 方向为横向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ResponseType

```cangjie
public enum ResponseType
```

**功能：** 响应类型。

**扩展：**

- [extend ResponseType <: Equatable\<ResponseType>](#extend-responsetype--equatableresponsetype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RightClick

```cangjie
RightClick
```

**功能：** 通过鼠标右键触发菜单弹出。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LongPress

```cangjie
LongPress
```

**功能：** 通过长按触发菜单弹出。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum CopyOptions

```cangjie
public enum CopyOptions
```

**功能：** 输入的文本复制模式。

**扩展：**

- [extend CopyOptions <: Equatable\<CopyOptions>](#extend-copyoptions--equatablecopyoptions)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 不支持复制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### InApp

```cangjie
InApp
```

**功能：** 支持应用内复制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LocalDevice

```cangjie
LocalDevice
```

**功能：** 支持设备内复制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TouchType

```cangjie
public enum TouchType
```

**功能：** 触摸触发方式。

**扩展：**

- [extend TouchType <: Equatable\<TouchType>](#extend-touchtype--equatabletouchtype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Down

```cangjie
Down
```

**功能：** 手指按下时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Up

```cangjie
Up
```

**功能：** 手指抬起时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Move

```cangjie
Move
```

**功能：** 手指按压态在屏幕上移动时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Cancel

```cangjie
Cancel
```

**功能：** 触摸事件取消时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Unknown

```cangjie
Unknown
```

**功能：** 未知触摸操作时触发。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SideBarContainerType

```cangjie
public enum SideBarContainerType
```

**功能：** 容器内侧边栏样式枚举。

**扩展：**

- [extend SideBarContainerType <: Equatable\<SideBarContainerType>](#extend-sidebarcontainertype--equatablesidebarcontainertype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Embed

```cangjie
Embed
```

**功能：** 侧边栏嵌入到组件内，和内容区并列显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Overlay

```cangjie
Overlay
```

**功能：** 侧边栏浮在内容区上面。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** Web的深色模式为跟随系统。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SideBarPosition

```cangjie
public enum SideBarPosition
```

**功能：** 设置侧边栏显示位置。

**扩展：**

- [extend SideBarPosition <: Equatable\<SideBarPosition>](#extend-sidebarposition--equatablesidebarposition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 侧边栏位于容器左侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 侧边栏位于容器右侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SourceType

```cangjie
public enum SourceType
```

**功能：** 事件输入设备。

**扩展：**

- [extend SourceType <: Equatable\<SourceType>](#extend-sourcetype--equatablesourcetype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Unknown

```cangjie
Unknown
```

**功能：** 未知设备。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Mouse

```cangjie
Mouse
```

**功能：** 鼠标输入。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TouchScreen

```cangjie
TouchScreen
```

**功能：** 触摸屏类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum MouseButton

```cangjie
public enum MouseButton
```

**功能：** 鼠标按键。

**扩展：**

- [extend MouseButton <: Equatable\<MouseButton>](#extend-mousebutton--equatablemousebutton)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 无按键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 鼠标左键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 鼠标右键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Middle

```cangjie
Middle
```

**功能：** 鼠标中键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Back

```cangjie
Back
```

**功能：** 鼠标后退键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Forward

```cangjie
Forward
```

**功能：** 鼠标前进键。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum MouseAction

```cangjie
public enum MouseAction
```

**功能：** 鼠标动作。

**扩展：**

- [extend MouseAction <: Equatable\<MouseAction>](#extend-mouseaction--equatablemouseaction)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 无操作。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Press

```cangjie
Press
```

**功能：** 鼠标按键按下。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Release

```cangjie
Release
```

**功能：** 鼠标按键松开。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Move

```cangjie
Move
```

**功能：** 鼠标移动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Hover

```cangjie
Hover
```

**功能：** 鼠标悬浮。**说明：** 该枚举值无效。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SliderStyle

```cangjie
public enum SliderStyle
```

**功能：** Slider的滑块与滑轨显示样式。

**扩展：**

- [extend SliderStyle <: Equatable\<SliderStyle>](#extend-sliderstyle--equatablesliderstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OutSet

```cangjie
OutSet
```

**功能：** 滑块在滑轨内。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### InSet

```cangjie
InSet
```

**功能：** 旋钮在内样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageInterpolation

```cangjie
public enum ImageInterpolation
```

**功能：** 图像插值方式。

**扩展：**

- [extend ImageInterpolation <: Equatable\<ImageInterpolation>](#extend-imageinterpolation--equatableimageinterpolation)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 无插值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### High

```cangjie
High
```

**功能：** 高质量插值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Medium

```cangjie
Medium
```

**功能：** 中等质量插值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Low

```cangjie
Low
```

**功能：** 低质量插值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BarState

```cangjie
public enum BarState
```

**功能：** 滚动条的显示模式。

**扩展：**

- [extend BarState <: Equatable\<BarState>](#extend-barstate--equatablebarstate)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Off

```cangjie
Off
```

**功能：** 不显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** 按需显示（触摸时显示，2秒后消失）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### On

```cangjie
On
```

**功能：** 常驻显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Visibility

```cangjie
public enum Visibility
```

**功能：** 当前组件显示或隐藏。

**扩展：**

- [extend Visibility <: Equatable\<Visibility>](#extend-visibility--equatablevisibility)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Visible

```cangjie
Visible
```

**功能：** 显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Hidden

```cangjie
Hidden
```

**功能：** 隐藏，但参与布局进行占位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 隐藏，但不参与布局，不进行占位。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum HitTestMode

```cangjie
public enum HitTestMode
```

**功能：** 设置组件的触摸命中测试模式，控制触摸事件的命中与阻断策略。

**扩展：**

- [extend HitTestMode <: Equatable\<HitTestMode>](#extend-hittestmode--equatablehittestmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Default

```cangjie
Default
```

**功能：** 默认触摸测试模式。自身及子节点响应触摸测试，会阻断兄弟节点的触摸测试，不影响祖先节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Block

```cangjie
Block
```

**功能：** 自身响应触摸测试，并阻断子节点、兄弟节点及祖先节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Transparent

```cangjie
Transparent
```

**功能：** 自身及子节点响应触摸测试，同时不阻断兄弟节点及祖先节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### None

```cangjie
None
```

**功能：** 自身不响应触摸测试，同时不阻断子节点、兄弟节点及祖先节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### BlockHierarchy

```cangjie
BlockHierarchy
```

**功能：** 自身及子节点响应触摸测试，阻断所有优先级较低的兄弟节点和父节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### BlockDescendants

```cangjie
BlockDescendants
```

**功能：** 自身不响应触摸测试，所有后代（孩子、孙子等）也不响应触摸测试，不影响祖先节点的触摸测试。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## enum HoverEffect

```cangjie
public enum HoverEffect
```

**功能：** 设置组件的鼠标悬浮态显示效果。

**扩展：**

- [extend HoverEffect <: Equatable\<HoverEffect>](#extend-hovereffect--equatablehovereffect)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Auto

```cangjie
Auto
```

**功能：** 使用组件的系统默认悬浮效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Scale

```cangjie
Scale
```

**功能：** 放大缩小效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Highlight

```cangjie
Highlight
```

**功能：** 背景淡入淡出的强调效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### None

```cangjie
None
```

**功能：** 不设置效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## enum LineCapStyle

```cangjie
public enum LineCapStyle
```

**功能：** 线条样式。

**扩展：**

- [extend LineCapStyle <: Equatable\<LineCapStyle>](#extend-linecapstyle--equatablelinecapstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Butt

```cangjie
Butt
```

**功能：** 线条两端为平行线，不额外扩展

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Round

```cangjie
Round
```

**功能：** 在线条两端延伸半个圆，直径等于线宽

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Square

```cangjie
Square
```

**功能：** 在线条两端延伸半个圆，直径等于线宽

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ProgressType

```cangjie
public enum ProgressType
```

**功能：** Progress组件的样式类型。

**扩展：**

- [extend ProgressType <: Equatable\<ProgressType>](#extend-progresstype--equatableprogresstype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Linear

```cangjie
Linear
```

**功能：** 线性样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ring

```cangjie
Ring
```

**功能：** 环形无刻度样式，环形圆环逐渐显示至完全填充效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Eclipse

```cangjie
Eclipse
```

**功能：** 圆形样式，显示类似月圆月缺的进度展示效果，从月牙逐渐变化至满月。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ScaleRing

```cangjie
ScaleRing
```

**功能：** 环形有刻度样式，显示类似时钟刻度形式的进度展示效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Capsule

```cangjie
Capsule
```

**功能：** 胶囊样式，头尾两端圆弧处的进度展示效果与Eclipse相同；中段处的进度展示效果与Linear相同。高度大于宽度的时候自适应垂直显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageRenderMode

```cangjie
public enum ImageRenderMode
```

**功能：** 图像渲染模式。

**扩展：**

- [extend ImageRenderMode <: Equatable\<ImageRenderMode>](#extend-imagerendermode--equatableimagerendermode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Original

```cangjie
Original
```

**功能：** 按照原图进行渲染，包括颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Template

```cangjie
Template
```

**功能：** 将图片渲染为模板图片，忽略图片的颜色信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum NavigationType

```cangjie
public enum NavigationType
```

**功能：** 页面路由方式。

**扩展：**

- [extend NavigationType <: Equatable\<NavigationType>](#extend-navigationtype--equatablenavigationtype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Push

```cangjie
Push
```

**功能：** 跳转到应用内的指定页面。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Replace

```cangjie
Replace
```

**功能：** 用应用内的某个页面替换当前页面，并销毁被替换的页面。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Back

```cangjie
Back
```

**功能：** 返回到指定的页面。指定的页面不存在栈中时不响应。未传入指定的页面时返回上一页。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SwiperDisplayMode

```cangjie
public enum SwiperDisplayMode
```

**功能：** Swiper在主轴上的尺寸大小模式枚举。

**扩展：**

- [extend SwiperDisplayMode <: Equatable\<SwiperDisplayMode>](#extend-swiperdisplaymode--equatableswiperdisplaymode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Stretch

```cangjie
Stretch
```

**功能：** Swiper滑动一页的宽度为Swiper组件自身的宽度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Curve

```cangjie
public enum Curve
```

**功能：** 动画曲线。

**扩展：**

- [extend Curve <: Equatable\<Curve>](#extend-curve--equatablecurve)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Linear

```cangjie
Linear
```

**功能：** 表示动画从头到尾的速度都是相同的。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ease

```cangjie
Ease
```

**功能：** 表示动画以低速开始，然后加快，在结束前变慢，CubicBezier(0.25, 0.1, 0.25, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EaseIn

```cangjie
EaseIn
```

**功能：** 表示动画以低速开始，CubicBezier(0.42, 0.0, 1.0, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EaseOut

```cangjie
EaseOut
```

**功能：** 表示动画以低速结束，CubicBezier(0.0, 0.0, 0.58, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EaseInOut

```cangjie
EaseInOut
```

**功能：** 表示动画以低速开始和结束，CubicBezier(0.42, 0.0, 0.58, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FastOutSlowIn

```cangjie
FastOutSlowIn
```

**功能：** 标准曲线，cubic-bezier(0.4, 0.0, 0.2, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LinearOutSlowIn

```cangjie
LinearOutSlowIn
```

**功能：** 减速曲线，cubic-bezier(0.0, 0.0, 0.2, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FastOutLinearIn

```cangjie
FastOutLinearIn
```

**功能：** 加速曲线，cubic-bezier(0.4, 0.0, 1.0, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ExtremeDeceleration

```cangjie
ExtremeDeceleration
```

**功能：** 急缓曲线，cubic-bezier(0.0, 0.0, 0.0, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Sharp

```cangjie
Sharp
```

**功能：** 锐利曲线，CubicBezier(0.4, 0.0, 0.6, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Rhythm

```cangjie
Rhythm
```

**功能：** 节奏曲线，CubicBezier(0.7, 0.0, 0.2, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Smooth

```cangjie
Smooth
```

**功能：** 平滑曲线，CubicBezier(0.4, 0.0, 0.2, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Friction

```cangjie
Friction
```

**功能：** 阻尼曲线，CubicBezier(0.2, 0.0, 0.2, 1.0)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum EdgeEffect

```cangjie
public enum EdgeEffect
```

**功能：** 边缘滑动效果。

**扩展：**

- [extend EdgeEffect <: Equatable\<EdgeEffect>](#extend-edgeeffect--equatableedgeeffect)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Spring

```cangjie
Spring
```

**功能：** 弹性物理动效，滑动到边缘后可以根据初始速度或通过触摸事件继续滑动一段距离，松手后回弹。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fade

```cangjie
Fade
```

**功能：** 阴影效果，滑动到边缘后会有圆弧状的阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 滑动到边缘后无效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Edge

```cangjie
public enum Edge
```

**功能：** 滚动到容器边缘。

**扩展：**

- [extend Edge <: Equatable\<Edge>](#extend-edge--equatableedge)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 竖直方向上边缘。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 水平方向起始位置。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 竖直方向下边缘。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 水平方向末尾位置。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Placement

```cangjie
public enum Placement
```

**功能：** 气泡提示位置设置。

**扩展：**

- [extend Placement <: Equatable\<Placement>](#extend-placement--equatableplacement)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 气泡提示位于组件左侧，与组件左侧中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 气泡提示位于组件右侧，与组件右侧中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 气泡提示位于组件上侧，与组件上侧中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 气泡提示位于组件下侧，与组件下侧中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopLeft

```cangjie
TopLeft
```

**功能：** 气泡提示位于组件上侧，与组件左侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopRight

```cangjie
TopRight
```

**功能：** 气泡提示位于组件上侧，与组件右侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomLeft

```cangjie
BottomLeft
```

**功能：** 气泡提示位于组件下侧，与组件左侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomRight

```cangjie
BottomRight
```

**功能：** 气泡提示位于组件下侧，与组件右侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LeftTop

```cangjie
LeftTop
```

**功能：** 气泡提示位于组件左侧，与组件上侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LeftBottom

```cangjie
LeftBottom
```

**功能：** 气泡提示位于组件左侧，与组件下侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RightTop

```cangjie
RightTop
```

**功能：** 气泡提示位于组件右侧，与组件上侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RightBottom

```cangjie
RightBottom
```

**功能：** 气泡提示位于组件右侧，与组件下侧边缘对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum LineJoinStyle

```cangjie
public enum LineJoinStyle
```

**功能：** 路径段连接方式。

**扩展：**

- [extend LineJoinStyle <: Equatable\<LineJoinStyle>](#extend-linejoinstyle--equatablelinejoinstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Miter

```cangjie
Miter
```

**功能：** 使用尖角连接路径段。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Round

```cangjie
Round
```

**功能：** 使用圆角连接路径段。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bevel

```cangjie
Bevel
```

**功能：** 使用斜角连接路径段。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BarPosition

```cangjie
public enum BarPosition
```

**功能：** 设置TabBar的布局位置。

**扩展：**

- [extend BarPosition <: Equatable\<BarPosition>](#extend-barposition--equatablebarposition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 位于首部。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 位于尾部。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BarMode

```cangjie
public enum BarMode
```

**功能：** TabBar布局模式枚举。

**扩展：**

- [extend BarMode <: Equatable\<BarMode>](#extend-barmode--equatablebarmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fixed

```cangjie
Fixed
```

**功能：** 所有TabBar均分屏幕宽度，TabBar不可滚动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Scrollable

```cangjie
Scrollable
```

**功能：** 所有TabBar按照自身尺寸布局，TabBar可滚动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ShadowType

```cangjie
public enum ShadowType
```

**功能：** 阴影类型。

**扩展：**

- [extend ShadowType <: Equatable\<ShadowType>](#extend-shadowtype--equatableshadowtype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Color

```cangjie
Color
```

**功能：** 颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Blur

```cangjie
Blur
```

**功能：** 模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextDecorationType

```cangjie
public enum TextDecorationType
```

**功能：** 装饰线类型枚举。

**扩展：**

- [extend TextDecorationType <: Equatable\<TextDecorationType>](#extend-textdecorationtype--equatabletextdecorationtype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 不使用文本装饰线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Underline

```cangjie
Underline
```

**功能：** 在文字下方加下划线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Overline

```cangjie
Overline
```

**功能：** 文字上划线修饰。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LineThrough

```cangjie
LineThrough
```

**功能：** 穿过文本的修饰线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextAlign

```cangjie
public enum TextAlign
```

**功能：** 文本对齐方式。

**扩展：**

- [extend TextAlign <: Equatable\<TextAlign>](#extend-textalign--equatabletextalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 水平对齐首部。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 水平居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 水平对齐尾部。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextOverflow

```cangjie
public enum TextOverflow
```

**功能：** 文本超长时的显示方式。

**扩展：**

- [extend TextOverflow <: Equatable\<TextOverflow>](#extend-textoverflow--equatabletextoverflow)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Clip

```cangjie
Clip
```

**功能：** 文本超长时按最大行截断显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ellipsis

```cangjie
Ellipsis
```

**功能：** 文本超长时显示不下的文本用省略号代替。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 文本超长时按最大行截断显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum WordBreak

```cangjie
public enum WordBreak
```

**功能：** 设置文本断行规则。

**扩展：**

- [extend WordBreak <: Equatable\<WordBreak>](#extend-wordbreak--equatablewordbreak)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** CJK(中文、日文、韩文)文本可以在任意2个字符间断行，而Non-CJK文本（如英文等）只能在空白符处断行。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BreakAll

```cangjie
BreakAll
```

**功能：** 对于Non-CJK的文本，可在任意2个字符间断行。对于CJK与NORMAL效果一致。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BreakWord

```cangjie
BreakWord
```

**功能：** 与BREAKALL相同，对于Non-CJK的文本可在任意2个字符间断行，一行文本中有断行破发点（如空白符）时，优先按破发点换行，保障单词优先完整显示。若整一行文本均无断行破发点时，则在任意2个字符间断行。对于CJK与NORMAL效果一致。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageRepeat

```cangjie
public enum ImageRepeat
```

**功能：** 图片重复方式。

**扩展：**

- [extend ImageRepeat <: Equatable\<ImageRepeat>](#extend-imagerepeat--equatableimagerepeat)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NoRepeat

```cangjie
NoRepeat
```

**功能：** 不重复绘制图片。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### X

```cangjie
X
```

**功能：** 只在水平轴上重复绘制图片。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Y

```cangjie
Y
```

**功能：** 只在竖直轴上重复绘制图片。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### XY

```cangjie
XY
```

**功能：** 在两个轴上重复绘制图片。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageSize

```cangjie
public enum ImageSize
```

**功能：** 图片尺寸显示设置。

**扩展：**

- [extend ImageSize <: Equatable\<ImageSize>](#extend-imagesize--equatableimagesize)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Contain

```cangjie
Contain
```

**功能：** 保持宽高比进行缩小或者放大，使得图片完全显示在显示边界内。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Cover

```cangjie
Cover
```

**功能：** 保持宽高比进行缩小或者放大，使得图片两边都大于或等于显示边界。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** 使用Flex容器中默认配置。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ShadowStyle

```cangjie
public enum ShadowStyle
```

**功能：** 阴影样式。

**扩展：**

- [extend ShadowStyle <: Equatable\<ShadowStyle>](#extend-shadowstyle--equatableshadowstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterDefaultXS

```cangjie
OuterDefaultXS
```

**功能：** 超小阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterDefaultSM

```cangjie
OuterDefaultSM
```

**功能：** 小阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterDefaultMD

```cangjie
OuterDefaultMD
```

**功能：** 中阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterDefaultLG

```cangjie
OuterDefaultLG
```

**功能：** 大阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterFloatingSM

```cangjie
OuterFloatingSM
```

**功能：** 浮动小阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OuterFloatingMD

```cangjie
OuterFloatingMD
```

**功能：** 浮动中阴影。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextCase

```cangjie
public enum TextCase
```

**功能：** 文本大小写格式。

**扩展：**

- [extend TextCase <: Equatable\<TextCase>](#extend-textcase--equatabletextcase)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 保持文本原有大小写。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LowerCase

```cangjie
LowerCase
```

**功能：** 文本采用全小写。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### UpperCase

```cangjie
UpperCase
```

**功能：** 文本采用全大写。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BorderStyle

```cangjie
public enum BorderStyle
```

**功能：** 边框样式，用于描述组件边框四条边的样式。

**扩展：**

- [extend BorderStyle <: Equatable\<BorderStyle>](#extend-borderstyle--equatableborderstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Solid

```cangjie
Solid
```

**功能：** 显示为一条实线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Dashed

```cangjie
Dashed
```

**功能：** 显示为一系列短的方形虚线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Dotted

```cangjie
Dotted
```

**功能：** 显示为一系列圆点，圆点半径为borderWidth的一半。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageFit

```cangjie
public enum ImageFit
```

**功能：** 图片的显示适配方式。

**扩展：**

- [extend ImageFit <: Equatable\<ImageFit>](#extend-imagefit--equatableimagefit)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fill

```cangjie
Fill
```

**功能：** 不保持宽高比进行缩放，图片会被拉伸以填满整个显示边界。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Contain

```cangjie
Contain
```

**功能：** 保持宽高比进行缩小或者放大，使得图片完全显示在显示边界内。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Cover

```cangjie
Cover
```

**功能：** 保持宽高比进行缩小或者放大，使得图片两边都大于或等于显示边界。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** 默认值，保持原图的比例不变。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 图片不进行任何缩放，保持原始尺寸显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ScaleDown

```cangjie
ScaleDown
```

**功能：** 图片会按照比例缩小，但不会放大，保持宽高比。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Direction

```cangjie
public enum Direction
```

**功能：** 元素布局方向。

**扩展：**

- [extend Direction <: Equatable\<Direction>](#extend-direction--equatabledirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ltr

```cangjie
Ltr
```

**功能：** 元素从左到右布局。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Rtl

```cangjie
Rtl
```

**功能：** 元素从右到左布局。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** 使用默认布局方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ScrollDirection

```cangjie
public enum ScrollDirection
```

**功能：** 滚动方向枚举。

**扩展：**

- [extend ScrollDirection <: Equatable\<ScrollDirection>](#extend-scrolldirection--equatablescrolldirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vertical

```cangjie
Vertical
```

**功能：** 仅支持竖直方向滚动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Horizontal

```cangjie
Horizontal
```

**功能：** 仅支持水平方向滚动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 不支持滚动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## enum ScrollBarDirection

```cangjie
public enum ScrollBarDirection
```

**功能：** 设置滚动条的方向。

**扩展：**

- [extend ScrollBarDirection <: Equatable\<ScrollBarDirection>](#extend-scrollbardirection--equatablescrollbardirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Vertical

```cangjie
Vertical
```

**功能：** 设置滚动条方向为纵向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Horizontal

```cangjie
Horizontal
```

**功能：** 设置滚动条方向为横向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SliderChangeMode

```cangjie
public enum SliderChangeMode
```

**功能：** Slider拖动或点击时触发事件的状态值。

**扩展：**

- [extend SliderChangeMode <: Equatable\<SliderChangeMode>](#extend-sliderchangemode--equatablesliderchangemode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Begin

```cangjie
Begin
```

**功能：** 鼠标接触或者按下滑块。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Moving

```cangjie
Moving
```

**功能：** 正在拖动滑块过程中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 手势/鼠标离开滑块。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Click

```cangjie
Click
```

**功能：** 点击滑动条使滑块位置移动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum IndexerAlign

```cangjie
public enum IndexerAlign
```

**功能：** 索引器对齐方式。

**扩展：**

- [extend IndexerAlign <: Equatable\<IndexerAlign>](#extend-indexeralign--equatableindexeralign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 左对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 右对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum InputType

```cangjie
public enum InputType
```

**功能：** 表示输入框的类型。

**扩展：**

- [extend InputType <: Equatable\<InputType>](#extend-inputtype--equatableinputtype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 表示基本输入模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Number

```cangjie
Number
```

**功能：** 表示纯数字输入模式，仅能输入表示数字的字符。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Email

```cangjie
Email
```

**功能：** mail地址输入模式，仅能输入标准邮箱格式支持的字符。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Password

```cangjie
Password
```

**功能：** 表示密码输入模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**功能：** 表示电话号码输入模式。支持输入数字、空格、+ 、-、*、#、(、)，长度不限。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum EnterKeyType

```cangjie
public enum EnterKeyType
```

**功能：** 表示键盘操作按钮的类型。

**扩展：**

- [extend EnterKeyType <: Equatable\<EnterKeyType>](#extend-enterkeytype--equatableenterkeytype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Go

```cangjie
Go
```

**功能：** 显示为开始样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Search

```cangjie
Search
```

**功能：** 显示为搜索样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Send

```cangjie
Send
```

**功能：** c

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Next

```cangjie
Next
```

**功能：** 显示为下一步样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Done

```cangjie
Done
```

**功能：** 显示为完成样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Previous

```cangjie
Previous
```

**功能：** 显示为上一步样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NewLine

```cangjie
NewLine
```

**功能：** 显示为换行样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FlexDirection

```cangjie
public enum FlexDirection
```

**功能：** Flex布局容器方向。

**扩展：**

- [extend FlexDirection <: Equatable\<FlexDirection>](#extend-flexdirection--equatableflexdirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Row

```cangjie
Row
```

**功能：** 主轴与行方向一致作为布局模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Column

```cangjie
Column
```

**功能：** 主轴与列方向一致作为布局模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RowReverse

```cangjie
RowReverse
```

**功能：** 与Row方向相反方向进行布局。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ColumnReverse

```cangjie
ColumnReverse
```

**功能：** 与Column相反方向进行布局。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FlexWrap

```cangjie
public enum FlexWrap
```

**功能：** FlexWrap枚举描述。

**扩展：**

- [extend FlexWrap <: Equatable\<FlexWrap>](#extend-flexwrap--equatableflexwrap)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NoWrap

```cangjie
NoWrap
```

**功能：** Flex容器的元素单行/列布局，子元素尽可能约束在容器内。当子元素有最小尺寸约束等设置时，Flex容器不会对其强制弹性压缩。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Wrap

```cangjie
Wrap
```

**功能：** Flex容器的元素多行/列排布，子项允许超出容器。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### WrapReverse

```cangjie
WrapReverse
```

**功能：** 与Wrap方向相反方向进行布局。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FlexAlign

```cangjie
public enum FlexAlign
```

**功能：** Flex容器对齐方式。

**扩展：**

- [extend FlexAlign <: Equatable\<FlexAlign>](#extend-flexalign--equatableflexalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 元素在主轴方向头部对齐，第一个元素与行首对齐，其他元素与前一个对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 元素在主轴方向中心对齐，第一个元素与行首的距离与最后一个元素与行尾距离相同。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 元素在主轴方向尾部对齐，最后一个元素与行尾对齐，其他元素与后一个对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpaceBetween

```cangjie
SpaceBetween
```

**功能：** Flex主轴方向均匀分配弹性元素，相邻元素之间距离相同。第一个元素与行首对齐，最后一个元素与行尾对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpaceAround

```cangjie
SpaceAround
```

**功能：** Flex主轴方向均匀分配弹性元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离是相邻元素之间距离的一半。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SpaceEvenly

```cangjie
SpaceEvenly
```

**功能：** Flex主轴方向均匀分配弹性元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离与相邻元素之间距离相同。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ItemAlign

```cangjie
public enum ItemAlign
```

**功能：** 元素对齐方式。

**扩展：**

- [extend ItemAlign <: Equatable\<ItemAlign>](#extend-itemalign--equatableitemalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** 使用Flex容器中默认配置。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 元素在Flex容器中，交叉轴方向首部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** ListItem在List中，交叉轴方向居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** ListItem在List中，交叉轴方向尾部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Stretch

```cangjie
Stretch
```

**功能：** 元素在Flex容器中，交叉轴方向拉伸填充。容器为Flex且设置Wrap为FlexWrap.Wrap或FlexWrap.WrapReverse时，元素拉伸到与当前行/列交叉轴长度最长的元素尺寸。其余情况下，无论元素尺寸是否设置，均拉伸到容器尺寸。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Baseline

```cangjie
Baseline
```

**功能：** 图片下边沿与文本BaseLine对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ToggleType

```cangjie
public enum ToggleType
```

**功能：** 开关组件类型。

**扩展：**

- [extend ToggleType <: Equatable\<ToggleType>](#extend-toggletype--equatabletoggletype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Checkbox

```cangjie
Checkbox
```

**功能：** 提供单选框样式。
Checkbox默认样式为圆形。
通用属性margin的默认值为：top 14.px, right 14.px, bottom 14.px, left 14.px。
默认尺寸为：宽为20.vp, 高为20.vp。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Switch

```cangjie
Switch
```

**功能：** 提供开关样式。
通用属性margin的默认值为：top 6.px, right 14.px, bottom 6.px, left 14.px。
默认尺寸为：宽为36.vp, 高为20.vp。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Button

```cangjie
Button
```

**功能：** 提供状态按钮样式，如果子组件有文本设置，则相应的文本内容会显示在按钮内部。
初始尺寸为：高为28.vp，宽无初始值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FontStyle

```cangjie
public enum FontStyle
```

**功能：** 字体样式。

**扩展：**

- [extend FontStyle <: Equatable\<FontStyle>](#extend-fontstyle--equatablefontstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 标准字体样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Italic

```cangjie
Italic
```

**功能：** 斜体字体样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Alignment

```cangjie
public enum Alignment
```

**功能：** 对齐方式。

**扩展：**

- [extend Alignment <: Equatable\<Alignment>](#extend-alignment--equatablealignment)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopStart

```cangjie
TopStart
```

**功能：** 顶部起始端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 顶部横向居中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopEnd

```cangjie
TopEnd
```

**功能：** 顶部尾端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 起始端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 横向和纵向居中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 尾端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomStart

```cangjie
BottomStart
```

**功能：** 底部起始端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 底部横向居中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomEnd

```cangjie
BottomEnd
```

**功能：** 底部尾端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum HorizontalAlign

```cangjie
public enum HorizontalAlign
```

**功能：** 水平方向对齐方式。

**扩展：**

- [extend HorizontalAlign <: Equatable\<HorizontalAlign>](#extend-horizontalalign--equatablehorizontalalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 按照语言方向起始端对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 居中对齐。使用默认对齐模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 按照语言方向末端对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum VerticalAlign

```cangjie
public enum VerticalAlign
```

**功能：** 垂直方向上对齐方式。

**扩展：**

- [extend VerticalAlign <: Equatable\<VerticalAlign>](#extend-verticalalign--equatableverticalalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 顶部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 居中对齐，默认对齐方式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 底部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FontWeight

```cangjie
public enum FontWeight
```

**功能：** 设置文本的字体粗细，设置过大可能会在不同字体下有截断。

**扩展：**

- [extend FontWeight <: Equatable\<FontWeight>](#extend-fontweight--equatablefontweight)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 字体粗细正常。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bold

```cangjie
Bold
```

**功能：** 字体较粗。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bolder

```cangjie
Bolder
```

**功能：** 字体非常粗。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Lighter

```cangjie
Lighter
```

**功能：** 字体较细。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Medium

```cangjie
Medium
```

**功能：** 字体粗细适中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Regular

```cangjie
Regular
```

**功能：** 字体粗细稍粗。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W100

```cangjie
W100
```

**功能：** 100（最细）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W200

```cangjie
W200
```

**功能：** 200。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W300

```cangjie
W300
```

**功能：** 300。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W400

```cangjie
W400
```

**功能：** 400（正常）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W500

```cangjie
W500
```

**功能：** 500。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W600

```cangjie
W600
```

**功能：** 600。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W700

```cangjie
W700
```

**功能：** 700。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W800

```cangjie
W800
```

**功能：** 800。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### W900

```cangjie
W900
```

**功能：** 900（最粗）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ListItemAlign

```cangjie
public enum ListItemAlign
```

**功能：** ListItem在List中，交叉轴方向的对齐方式。

**扩展：**

- [extend ListItemAlign <: Equatable\<ListItemAlign>](#extend-listitemalign--equatablelistitemalign)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** ListItem在List中，交叉轴方向首部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** ListItem在List中，交叉轴方向居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** ListItem在List中，交叉轴方向尾部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum StickyStyle

```cangjie
public enum StickyStyle
```

**功能：** 设置ListItemGroup中header和footer是否要吸顶或吸底。

**扩展：**

- [extend StickyStyle <: Equatable\<StickyStyle>](#extend-stickystyle--equatablestickystyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 设置ListItemGroup的header不吸顶，footer不吸底。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Header

```cangjie
Header
```

**功能：** 设置ListItemGroup的header吸顶。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Footer

```cangjie
Footer
```

**功能：** 设置ListItemGroup的footer吸底。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum RichEditorSpanType

```cangjie
public enum RichEditorSpanType
```

**功能：** 表示Span类型信息。

**扩展：**

- [extend RichEditorSpanType <: Equatable\<RichEditorSpanType>](#extend-richeditorspantype--equatablericheditorspantype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Text

```cangjie
Text
```

**功能：** 表示Span为文字类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Image

```cangjie
Image
```

**功能：** 表示Span为图像类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Mixed

```cangjie
Mixed
```

**功能：** 表示Span为图文混合类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ImageSpanAlignment

```cangjie
public enum ImageSpanAlignment
```

**功能：** 图片基于行高的对齐方式。

**扩展：**

- [extend ImageSpanAlignment <: Equatable\<ImageSpanAlignment>](#extend-imagespanalignment--equatableimagespanalignment)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 图片上边沿与行上边沿对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 图片中间与行中间对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 图片下边沿与行下边沿对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Baseline

```cangjie
Baseline
```

**功能：** 图片下边沿与文本BaseLine对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum RichEditorDeleteDirection

```cangjie
public enum RichEditorDeleteDirection
```

**功能：** 表示删除操作的方向。

**扩展：**

- [extend RichEditorDeleteDirection <: Equatable\<RichEditorDeleteDirection>](#extend-richeditordeletedirection--equatablericheditordeletedirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Backward

```cangjie
Backward
```

**功能：** 表示向后删除。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Forward

```cangjie
Forward
```

**功能：** 表示向前删除。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum MixedMode

```cangjie
public enum MixedMode
```

**功能：** 设置混合内容安全加载模式。

**扩展：**

- [extend MixedMode <: Equatable\<MixedMode>](#extend-mixedmode--equatablemixedmode)

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### All

```cangjie
All
```

**功能：** 宽松模式：允许加载HTTP和HTTPS混合内容。所有不安全的内容都可以被加载。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### Compatible

```cangjie
Compatible
```

**功能：** 兼容模式：混合内容兼容性模式，部分不安全的内容可能被加载。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 严格模式：不允许加载HTTP和HTTPS混合内容。不允许安全来源（secure origin）加载不安全来源（insecure origin）的内容。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

## enum PlayMode

```cangjie
public enum PlayMode
```

**功能：** 动画播放方向设置。

**扩展：**

- [extend PlayMode <: Equatable\<PlayMode>](#extend-playmode--equatableplaymode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 动画正向播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Reverse

```cangjie
Reverse
```

**功能：** 动画反向播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Alternate

```cangjie
Alternate
```

**功能：** 动画在奇数次（1, 3, 7...）正向播放，在偶数次（2, 4, 6...）反向播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### AlternateReverse

```cangjie
AlternateReverse
```

**功能：** 动画在奇数次（1, 3, 7...）反向播放，在偶数次（2, 4, 6...）正向播放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum GradientDirection

```cangjie
public enum GradientDirection
```

**功能：** 梯度方向。

**扩展：**

- [extend GradientDirection <: Equatable\<GradientDirection>](#extend-gradientdirection--equatablegradientdirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 从右到左。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 从下到上。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 从左到右。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 从上到下。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LeftTop

```cangjie
LeftTop
```

**功能：** 左上。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LeftBottom

```cangjie
LeftBottom
```

**功能：** 左下。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RightTop

```cangjie
RightTop
```

**功能：** 右上。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RightBottom

```cangjie
RightBottom
```

**功能：** 右下。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 无。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum RenderFit

```cangjie
public enum RenderFit
```

**功能：** 组件内容填充样式。

**扩展：**

- [extend RenderFit <: Equatable\<RenderFit>](#extend-renderfit--equatablerenderfit)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持顶部中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持底部中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持左侧对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持右侧对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopLeft

```cangjie
TopLeft
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持左上角对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopRight

```cangjie
TopRight
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持右上角对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomLeft

```cangjie
BottomLeft
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持左下角对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomRight

```cangjie
BottomRight
```

**功能：** 保持动画终态的内容大小，并且内容始终与组件保持右下角对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeFill

```cangjie
ResizeFill
```

**功能：** 不考虑动画终态内容的宽高比，并且内容始终缩放到组件的大小。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeContain

```cangjie
ResizeContain
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内，且与组件保持中心对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeContainTopLeft

```cangjie
ResizeContainTopLeft
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内。当组件宽方向有剩余时，内容与组件保持左侧对齐，当组件高方向有剩余时，内容与组件保持顶部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeContainBottomRight

```cangjie
ResizeContainBottomRight
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容的两边都恰好大于或等于组件两边。当内容宽方向有剩余时，内容与组件保持右侧对齐，显示内容的右侧部分。当内容高方向有剩余时，内容与组件保持底部对齐，显示内容的底侧部分。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeCover

```cangjie
ResizeCover
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容两边都大于或等于组件两边，且与组件保持中心对齐，显示内容的中间部分。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeCoverTopLeft

```cangjie
ResizeCoverTopLeft
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容的两边都恰好大于或等于组件两边。当内容宽方向有剩余时，内容与组件保持左侧对齐，显示内容的左侧部分。当内容高方向有剩余时，内容与组件保持顶部对齐，显示内容的顶侧部分。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ResizeCoverBottomRight

```cangjie
ResizeCoverBottomRight
```

**功能：** 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内。当组件宽方向有剩余时，内容与组件保持右侧对齐，当组件高方向有剩余时，内容与组件保持底部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum DialogAlignment

```cangjie
public enum DialogAlignment
```

**功能：** 弹窗在竖直方向上的对齐方式。

**扩展：**

- [extend DialogAlignment <: Equatable\<DialogAlignment>](#extend-dialogalignment--equatabledialogalignment)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 垂直顶部对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 垂直居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 底部横向居中。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 默认对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopStart

```cangjie
TopStart
```

**功能：** 对齐左上角。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TopEnd

```cangjie
TopEnd
```

**功能：** 对齐右上角。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### CenterStart

```cangjie
CenterStart
```

**功能：** 左侧居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### CenterEnd

```cangjie
CenterEnd
```

**功能：** 右侧居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomStart

```cangjie
BottomStart
```

**功能：** 底部起始端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BottomEnd

```cangjie
BottomEnd
```

**功能：** 底部尾端。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BarrierDirection

```cangjie
public enum BarrierDirection
```

**功能：** 定义屏障线的方向。

**扩展：**

- [extend BarrierDirection <: Equatable\<BarrierDirection>](#extend-barrierdirection--equatablebarrierdirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Left

```cangjie
Left
```

**功能：** 屏障在其所有referencedId的最左侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Right

```cangjie
Right
```

**功能：** 屏障在其所有referencedId的最右侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 屏障在其所有referencedId的最上方。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** Barrier将定位在所有引用组件的底部。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SafeAreaType

```cangjie
public enum SafeAreaType
```

**功能：** 扩展安全区域的枚举类型。

**扩展：**

- [extend SafeAreaType <: Equatable\<SafeAreaType>](#extend-safeareatype--equatablesafeareatype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### System

```cangjie
System
```

**功能：** 默认系统非安全区域，包括状态栏和导航栏。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Cutout

```cangjie
Cutout
```

**功能：** 设备的非安全区域，如刘海屏或打孔屏。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Keyboard

```cangjie
Keyboard
```

**功能：** 软键盘区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum SafeAreaEdge

```cangjie
public enum SafeAreaEdge
```

**功能：** 扩展安全区域的方向。

**扩展：**

- [extend SafeAreaEdge <: Equatable\<SafeAreaEdge>](#extend-safeareaedge--equatablesafeareaedge)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Top

```cangjie
Top
```

**功能：** 上方区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Bottom

```cangjie
Bottom
```

**功能：** 下方区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 前部区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 尾部区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ColoringStrategy

```cangjie
public enum ColoringStrategy
```

**功能：** 智能取色枚举类型。

**扩展：**

- [extend ColoringStrategy <: Equatable\<ColoringStrategy>](#extend-coloringstrategy--equatablecoloringstrategy)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Invert

```cangjie
Invert
```

**功能：** 设置前景色为控件背景色的反色。仅支持在foregroundColor中设置该枚举。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum NestedScrollMode

```cangjie
public enum NestedScrollMode
```

**功能：** 可滚动组件往末尾端滚动时的嵌套滚动选项。

**扩展：**

- [extend NestedScrollMode <: Equatable\<NestedScrollMode>](#extend-nestedscrollmode--equatablenestedscrollmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SelfOnly

```cangjie
SelfOnly
```

**功能：** 只自身滚动，不与父组件联动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SelfFirst

```cangjie
SelfFirst
```

**功能：** 自身先滚动，自身滚动到边缘以后父组件滚动。父组件滚动到边缘以后，如果父组件有边缘效果，则父组件触发边缘效果，否则子组件触发边缘效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ParentFirst

```cangjie
ParentFirst
```

**功能：** 父组件先滚动，父组件滚动到边缘以后自身滚动。自身滚动到边缘后，如果有边缘效果，会触发自身的边缘效果，否则触发父组件的边缘效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Parallel

```cangjie
Parallel
```

**功能：** 自身和父组件同时滚动，自身和父组件都到达边缘以后，如果自身有边缘效果，则自身触发边缘效果，否则父组件触发边缘效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ThemeColorMode

```cangjie
public enum ThemeColorMode
```

**功能：** 主题颜色模式。

**扩展：**

- [extend ThemeColorMode <: Equatable\<ThemeColorMode>](#extend-themecolormode--equatablethemecolormode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### System

```cangjie
System
```

**功能：** 跟随系统深浅色模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Light

```cangjie
Light
```

**功能：** 固定使用浅色模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Dark

```cangjie
Dark
```

**功能：** 固定使用深色模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum AdaptiveColor

```cangjie
public enum AdaptiveColor
```

**功能：** 取色模式。

**扩展：**

- [extend AdaptiveColor <: Equatable\<AdaptiveColor>](#extend-adaptivecolor--equatableadaptivecolor)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 不使用取色模糊。使用默认的颜色作为蒙版颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Average

```cangjie
Average
```

**功能：** 使用取色模糊。将取色区域的颜色平均值作为蒙版颜色。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ControlSize

```cangjie
public enum ControlSize
```

**功能：** 控制尺寸大小。

**扩展：**

- [extend ControlSize <: Equatable\<ControlSize>](#extend-controlsize--equatablecontrolsize)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Small

```cangjie
Small
```

**功能：** 小尺寸。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 正常尺寸。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum OptionWidthMode

```cangjie
public enum OptionWidthMode
```

**功能：** 下拉菜单宽度设置。

**扩展：**

- [extend OptionWidthMode <: Equatable\<OptionWidthMode>](#extend-optionwidthmode--equatableoptionwidthmode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FitContent

```cangjie
FitContent
```

**功能：** 设置该值时，下拉菜单宽度按默认2栅格显示。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FitTrigger

```cangjie
FitTrigger
```

**功能：** 设置下拉菜单继承下拉按钮宽度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ArrowPosition

```cangjie
public enum ArrowPosition
```

**功能：** 下拉菜单项的文本与箭头之间的对齐方式。

**扩展：**

- [extend ArrowPosition <: Equatable\<ArrowPosition>](#extend-arrowposition--equatablearrowposition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 文字在前，箭头在后。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 箭头在前，文字在后。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum MenuAlignType

```cangjie
public enum MenuAlignType
```

**功能：** 菜单对齐类型。

**扩展：**

- [extend MenuAlignType <: Equatable\<MenuAlignType>](#extend-menualigntype--equatablemenualigntype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 按照语言方向起始端对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 居中对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 按照语言方向末端对齐。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum WebDarkMode

```cangjie
public enum WebDarkMode
```

**功能：** Web的深色模式，默认关闭。

**扩展：**

- [extend WebDarkMode <: Equatable\<WebDarkMode>](#extend-webdarkmode--equatablewebdarkmode)

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### Off

```cangjie
Off
```

**功能：** Web的深色模式为关闭。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### On

```cangjie
On
```

**功能：** Web的深色模式为开启。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

### Auto

```cangjie
Auto
```

**功能：** Web的深色模式为跟随系统。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

## enum SourceTool

```cangjie
public enum SourceTool
```

**功能：** 事件输入源

**扩展：**

- [extend SourceTool <: Equatable\<SourceTool>](#extend-sourcetool--equatablesourcetool)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Unknown

```cangjie
Unknown
```

**功能：** 未知输入源。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Finger

```cangjie
Finger
```

**功能：** 手指输入。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Pen

```cangjie
Pen
```

**功能：** 手写笔输入。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Mouse

```cangjie
Mouse
```

**功能：** 鼠标输入。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Touchpad

```cangjie
Touchpad
```

**功能：** 触控板输入。触控板单指输入被视为鼠标输入操作。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Joystick

```cangjie
Joystick
```

**功能：** 手柄输入。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum Repetition

```cangjie
public enum Repetition
```

**功能：** 设置图像重复的方式。

**扩展：**

- [extend Repetition <: Equatable\<Repetition>](#extend-repetition--equatablerepetition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Repeat

```cangjie
Repeat
```

**功能：** 沿x轴和y轴重复绘制图像。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RepeatX

```cangjie
RepeatX
```

**功能：** 沿x轴重复绘制图像。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RepeatY

```cangjie
RepeatY
```

**功能：** 沿y轴重复绘制图像。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NoRepeat

```cangjie
NoRepeat
```

**功能：** 不重复绘制图像。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Clamp

```cangjie
Clamp
```

**功能：** 在原始边界外绘制时，超出部分使用边缘的颜色绘制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Mirror

```cangjie
Mirror
```

**功能：** 沿x轴和y轴重复翻转绘制图像。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ScrollSource

```cangjie
public enum ScrollSource
```

**功能：** 滑动操作的来源。

**扩展：**

- [extend ScrollSource <: Equatable\<ScrollSource>](#extend-scrollsource--equatablescrollsource)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Drag

```cangjie
Drag
```

**功能：** 拖拽事件。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Fling

```cangjie
Fling
```

**功能：** 拖拽结束之后的惯性滑动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EdgeEffect

```cangjie
EdgeEffect
```

**功能：** EdgeEffect.Spring的边缘滚动效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### OtherUserInput

```cangjie
OtherUserInput
```

**功能：** 除拖拽外的其他用户输入，如鼠标滚轮、键盘事件等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ScrollBar

```cangjie
ScrollBar
```

**功能：** 滚动条的拖拽事件。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ScrollBarFling

```cangjie
ScrollBarFling
```

**功能：** 滚动条拖拽结束后的带速度的惯性滑动。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Scroller

```cangjie
Scroller
```

**功能：** Scroller的不带动效方法。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ScrollerAnimation

```cangjie
ScrollerAnimation
```

**功能：** Scroller的带动效方法。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ContentType

```cangjie
public enum ContentType
```

**功能：** 自动填充类型。

**扩展：**

- [extend ContentType <: Equatable\<ContentType>](#extend-contenttype--equatablecontenttype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### UserName

```cangjie
UserName
```

**功能：** 【用户名】在已启用情景化自动填充的情况下，支持用户名的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Password

```cangjie
Password
```

**功能：** 【密码】在已启用密码保险箱的情况下，支持密码的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NewPassword

```cangjie
NewPassword
```

**功能：** 【新密码】在已启用密码保险箱的情况下，支持自动生成新密码。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FullStreetAddress

```cangjie
FullStreetAddress
```

**功能：** 【详细地址】在已启用情景化自动填充的情况下，支持详细地址的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### HouseNumber

```cangjie
HouseNumber
```

**功能：** 【门牌号】在已启用情景化自动填充的情况下，支持门牌号的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### DistrictAddress

```cangjie
DistrictAddress
```

**功能：** 【区/县】在已启用情景化自动填充的情况下，支持区/县的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### CityAddress

```cangjie
CityAddress
```

**功能：** 【市】在已启用情景化自动填充的情况下，支持市的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ProvinceAddress

```cangjie
ProvinceAddress
```

**功能：** 【省】在已启用情景化自动填充的情况下，支持省的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### CountryAddress

```cangjie
CountryAddress
```

**功能：** 【国家】在已启用情景化自动填充的情况下，支持国家的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PersonFullName

```cangjie
PersonFullName
```

**功能：** 【姓名】在已启用情景化自动填充的情况下，支持姓名的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PersonLastName

```cangjie
PersonLastName
```

**功能：** 【姓氏】在已启用情景化自动填充的情况下，支持姓氏的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PersonFirstName

```cangjie
PersonFirstName
```

**功能：** 【名字】在已启用情景化自动填充的情况下，支持名字的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**功能：** 【手机号码】在已启用情景化自动填充的情况下，支持手机号码的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PhoneCountryCode

```cangjie
PhoneCountryCode
```

**功能：** 【国家代码】在已启用情景化自动填充的情况下，支持国家代码的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FullPhoneNumber

```cangjie
FullPhoneNumber
```

**功能：** 【包含国家代码的手机号码】在已启用情景化自动填充的情况下，支持包含国家代码的手机号码的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EmailAddress

```cangjie
EmailAddress
```

**功能：** 【邮箱地址】在已启用情景化自动填充的情况下，支持邮箱地址的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BankCardNumber

```cangjie
BankCardNumber
```

**功能：** 【银行卡号】在已启用情景化自动填充的情况下，支持银行卡号的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### IdCardNumber

```cangjie
IdCardNumber
```

**功能：** 【身份证号】在已启用情景化自动填充的情况下，支持身份证号的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Nickname

```cangjie
Nickname
```

**功能：** 【昵称】在已启用情景化自动填充的情况下，支持昵称的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### DetailInfoWithoutStreet

```cangjie
DetailInfoWithoutStreet
```

**功能：** 【无街道地址】在已启用情景化自动填充的情况下，支持无街道地址的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### FormatAddress

```cangjie
FormatAddress
```

**功能：** 【标准地址】在已启用情景化自动填充的情况下，支持标准地址的自动保存和自动填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum MenuPolicy

```cangjie
public enum MenuPolicy
```

**功能：** 菜单弹出的策略。

**扩展：**

- [extend MenuPolicy <: Equatable\<MenuPolicy>](#extend-menupolicy--equatablemenupolicy)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 按照底层默认逻辑决定是否弹出菜单。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Hide

```cangjie
Hide
```

**功能：** 始终不弹出菜单。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Show

```cangjie
Show
```

**功能：** 始终弹出菜单。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextDecorationStyle

```cangjie
public enum TextDecorationStyle
```

**功能：** 设置文本装饰线样式。

**扩展：**

- [extend TextDecorationStyle <: Equatable\<TextDecorationStyle>](#extend-textdecorationstyle--equatabletextdecorationstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Solid

```cangjie
Solid
```

**功能：** 单实线（默认值）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Double

```cangjie
Double
```

**功能：** 双实线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Dotted

```cangjie
Dotted
```

**功能：** 点线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Dashed

```cangjie
Dashed
```

**功能：** 虚线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Wavy

```cangjie
Wavy
```

**功能：** 波浪线。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum LineBreakStrategy

```cangjie
public enum LineBreakStrategy
```

**功能：** 文本的折行规则。

**扩展：**

- [extend LineBreakStrategy <: Equatable\<LineBreakStrategy>](#extend-linebreakstrategy--equatablelinebreakstrategy)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Greedy

```cangjie
Greedy
```

**功能：** 使每一行尽量显示多的字符，直到这一行不能显示更多字符再进行折行。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### HighQuality

```cangjie
HighQuality
```

**功能：** 在BALANCED的基础上，尽可能填满行，在最后一行的权重上比较低，可能会出现最后一行留白比较多。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Balanced

```cangjie
Balanced
```

**功能：** 尽可能保证在不拆词的情况下，使一个段落中每一行的宽度相同。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextContentStyle

```cangjie
public enum TextContentStyle
```

**功能：** 文本框多态样式。

**扩展：**

- [extend TextContentStyle <: Equatable\<TextContentStyle>](#extend-textcontentstyle--equatabletextcontentstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 默认风格，光标宽1.5vp，光标高度与文本选中底板高度和字体大小相关。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Inline

```cangjie
Inline
```

**功能：** 内联输入风格。文本选中底板高度与输入框高度相同。
内联输入是在有明显的编辑态/非编辑态的区分场景下使用，例如：文件列表视图中的重命名。
不支持showError属性。
内联模式下，不支持拖入文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum CheckBoxShape

```cangjie
public enum CheckBoxShape
```

**功能：** 多选框形状类型。

**扩展：**

- [extend CheckBoxShape <: Equatable\<CheckBoxShape>](#extend-checkboxshape--equatablecheckboxshape)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Circle

```cangjie
Circle
```

**功能：** 圆形。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### RoundedSquare

```cangjie
RoundedSquare
```

**功能：** 圆角正方形。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextHeightAdaptivePolicy

```cangjie
public enum TextHeightAdaptivePolicy
```

**功能：** 设置文本高度自适应方式。

**扩展：**

- [extend TextHeightAdaptivePolicy <: Equatable\<TextHeightAdaptivePolicy>](#extend-textheightadaptivepolicy--equatabletextheightadaptivepolicy)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### MaxLinesFirst

```cangjie
MaxLinesFirst
```

**功能：** 设置文本高度自适应方式为以MaxLines优先。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### MinFontSizeFirst

```cangjie
MinFontSizeFirst
```

**功能：** 设置文本高度自适应方式为以缩小字体优先。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### LayoutConstraintFirst

```cangjie
LayoutConstraintFirst
```

**功能：** 设置文本高度自适应方式为以布局约束（高度）优先。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum ArrowPointPosition

```cangjie
public enum ArrowPointPosition
```

**功能：** 箭头指向位置。

**扩展：**

- [extend ArrowPointPosition <: Equatable\<ArrowPointPosition>](#extend-arrowpointposition--equatablearrowpointposition)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Start

```cangjie
Start
```

**功能：** 水平方向：位于父组件最左侧，垂直方向：位于父组件最上侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Center

```cangjie
Center
```

**功能：** 位于父组件居中位置。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### End

```cangjie
End
```

**功能：** 水平方向：位于父组件最右侧，垂直方向：位于父组件最下侧。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TitleHeight

```cangjie
public enum TitleHeight
```

**功能：** 设置标题栏高度。

**扩展：**

- [extend TitleHeight <: Equatable\<TitleHeight>](#extend-titleheight--equatabletitleheight)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### MainOnly

```cangjie
MainOnly
```

**功能：** 只有主标题时标题栏的推荐高度（56vp）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### MainWithSub

```cangjie
MainWithSub
```

**功能：** 同时有主标题和副标题时标题栏的推荐高度（82vp）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum DialogButtonStyle

```cangjie
public enum DialogButtonStyle
```

**功能：** 对话框按钮样式。

**扩展：**

- [extend DialogButtonStyle <: Equatable\<DialogButtonStyle>](#extend-dialogbuttonstyle--equatabledialogbuttonstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 白底蓝字（深色主题：白底=黑底）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Highlight

```cangjie
Highlight
```

**功能：** 蓝底白字。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum LengthMetricsUnit

```cangjie
public enum LengthMetricsUnit
```

**功能：** 长度度量单位枚举。

**扩展：**

- [extend LengthMetricsUnit <: Equatable\<LengthMetricsUnit>](#extend-lengthmetricsunit--equatablelengthmetricsunit)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 长度类型，用于描述以默认的vp像素单位为单位的长度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Px

```cangjie
Px
```

**功能：** 长度类型，用于描述以px像素单位为单位的长度。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum CanvasDirection

```cangjie
public enum CanvasDirection
```

**功能：** 设置绘制文字时使用的文字方向。

**扩展：**

- [extend CanvasDirection <: Equatable\<CanvasDirection>](#extend-canvasdirection--equatablecanvasdirection)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Inherit

```cangjie
Inherit
```

**功能：** 继承canvas组件通用属性已设定的文本方向。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Ltr

```cangjie
Ltr
```

**功能：** 从左往右。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Rtl

```cangjie
Rtl
```

**功能：** 从右往左。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum CanvasFillRule

```cangjie
public enum CanvasFillRule
```

**功能：** 指定要填充对象的规则。

**扩展：**

- [extend CanvasFillRule <: Equatable\<CanvasFillRule>](#extend-canvasfillrule--equatablecanvasfillrule)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### EvenOdd

```cangjie
EvenOdd
```

**功能：** 奇偶规则。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NonZero

```cangjie
NonZero
```

**功能：** 非零规则。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum FinishCallbackType

```cangjie
public enum FinishCallbackType
```

**功能：** 动画结束时的回调类型。

**扩展：**

- [extend FinishCallbackType <: Equatable\<FinishCallbackType>](#extend-finishcallbacktype--equatablefinishcallbacktype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Removed

```cangjie
Removed
```

**功能：** 当整个动画结束并立即删除时，将触发回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Logically

```cangjie
Logically
```

**功能：** 当动画在逻辑上处于下降状态，但可能仍处于其长尾状态时，将触发回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum BlurStyle

```cangjie
public enum BlurStyle
```

**功能：** 前景模糊样式。

**扩展：**

- [extend BlurStyle <: Equatable\<BlurStyle>](#extend-blurstyle--equatableblurstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Thin

```cangjie
Thin
```

**功能：** 薄模糊效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Regular

```cangjie
Regular
```

**功能：** 普通模糊效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Thick

```cangjie
Thick
```

**功能：** 厚模糊效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BackgroundThin

```cangjie
BackgroundThin
```

**功能：** 近距景深模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BackgroundRegular

```cangjie
BackgroundRegular
```

**功能：** 中距景深模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BackgroundThick

```cangjie
BackgroundThick
```

**功能：** 远距景深模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### BackgroundUltraThick

```cangjie
BackgroundUltraThick
```

**功能：** 超远距景深模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### None

```cangjie
None
```

**功能：** 无模糊效果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ComponentUltraThin

```cangjie
ComponentUltraThin
```

**功能：** 组件超薄材质模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ComponentThin

```cangjie
ComponentThin
```

**功能：** 组件轻薄材质模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ComponentRegular

```cangjie
ComponentRegular
```

**功能：** 组件普通材质模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ComponentThick

```cangjie
ComponentThick
```

**功能：** 组件厚材质模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### ComponentUltraThick

```cangjie
ComponentUltraThick
```

**功能：** 组件超厚材质模糊。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum DismissReason

```cangjie
public enum DismissReason
```

**功能：** 弹窗关闭原因。

**扩展：**

- [extend DismissReason <: Equatable\<DismissReason>](#extend-dismissreason--equatabledismissreason)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PressBack

```cangjie
PressBack
```

**功能：** 点击三键back、左滑/右滑、键盘ESC。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### TouchOutside

```cangjie
TouchOutside
```

**功能：** 点击遮罩层时。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### CloseButton

```cangjie
CloseButton
```

**功能：** 点击了关闭按钮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### SlideDown

```cangjie
SlideDown
```

**功能：** 下拉关闭。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextInputStyle

```cangjie
public enum TextInputStyle
```

**功能：** 表示输入风格。

**扩展：**

- [extend TextInputStyle <: Equatable\<TextInputStyle>](#extend-textinputstyle--equatabletextinputstyle)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Default

```cangjie
Default
```

**功能：** 表示默认风格，光标宽1.5.vp，光标高度与文本选中底板高度和字体大小相关。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Inline

```cangjie
Inline
```

**功能：** 表示内联输入风格。文本选中底板高度与输入框高度相同。内联输入适用于需要明显区分编辑状态和非编辑状态的场景，如文件列表视图中的重命名。内联输入不支持`showError`属性，并且在内联模式下不支持拖入文本功能。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum TextAreaType

```cangjie
public enum TextAreaType
```

**功能：** 表示输入框类型。

**扩展：**

- [extend TextAreaType <: Equatable\<TextAreaType>](#extend-textareatype--equatabletextareatype)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Normal

```cangjie
Normal
```

**功能：** 表示基本输入模式。支持输入数字、字母、下划线、空格、特殊字符。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Number

```cangjie
Number
```

**功能：** 表示纯数字输入模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### PhoneNumber

```cangjie
PhoneNumber
```

**功能：** 表示电话号码输入模式。支持输入数字、空格、+ 、-、*、#、(、)，长度不限。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Email

```cangjie
Email
```

**功能：** 表示邮箱地址输入模式。支持数字，字母，下划线、小数点、!、#、$、%、&、'、*、+、-、/、=、?、^、`、{、|、}、~，以及@字符（只能存在一个@字符）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### NumberDecimal

```cangjie
NumberDecimal
```

**功能：** 表示带小数点的数字输入模式。支持数字、小数点（只能存在一个小数点）。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### Url

```cangjie
Url
```

**功能：** 表示带URL的输入模式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## enum EllipsisMode

```cangjie
public enum EllipsisMode
```

**功能：** 省略的位置。

**扩展：**

- [extend EllipsisMode <: Equatable\<EllipsisMode>](#extend-ellipsismode--equatableellipsismode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Start

```cangjie
Start
```

**功能：** 省略行首内容。适用单行文本场景。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Center

```cangjie
Center
```

**功能：** 省略行中内容。适用单行文本场景。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### End

```cangjie
End
```

**功能：** 省略行末内容。适用单行文本和多行文本场景。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### MultilineStart

```cangjie
MultilineStart
```

**功能：** 省略行首内容。适用单行文本和多行文本场景。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### MultilineCenter

```cangjie
MultilineCenter
```

**功能：** 省略行中内容。适用单行文本和多行文本场景。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## enum DynamicRangeMode

```cangjie
public enum DynamicRangeMode
```

**功能：** 描述期望展示的图像动态范围。

**扩展：**

- [extend DynamicRangeMode <: Equatable\<DynamicRangeMode>](#extend-dynamicrangemode--equatabledynamicrangemode)

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### High

```cangjie
High
```

**功能：** 不受限动态范围，最大限度进行图片提亮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Constraint

```cangjie
Constraint
```

**功能：** 受限动态范围，受限进行图片提亮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

### Standard

```cangjie
Standard
```

**功能：** 标准动态范围，不进行图片提亮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

## type VoidCallback

```cangjie
public type VoidCallback = () -> Unit
```

**功能：** [VoidCallback](#type-voidcallback)是() -> Unit类型的别名。

**类型：** () -> Unit

## type Callback\<T, V>

```cangjie
public type Callback<T, V> = (T) -> V
```

**功能：** Callback\<T, V>是(T) -> V类型的别名。

**类型：** (T) -> V

## type CustomBuilder

```cangjie
public type CustomBuilder = () -> Unit
```

**功能：** CustomBuilder是() -> Unit类型的别名。

**类型：** () -> Unit

## type TransitionFinishCallback

```cangjie
public type TransitionFinishCallback = (Bool) -> Unit
```

**功能：** [TransitionFinishCallback](#type-transitionfinishcallback)是(Bool) -> Unit类型的别名。

**类型：** (Bool) -> Unit

## type ItemGeneratorFunc\<T>

```cangjie
public type ItemGeneratorFunc<T> = (T, Int64) -> Unit
```

**功能：** 定义Item生成器函数。

**类型：** (T, Int64) -> Unit

## type KeyGeneratorFunc\<T>

```cangjie
public type KeyGeneratorFunc<T> = (T, Int64) -> String
```

**功能：** 定义键生成器函数。

**类型：** (T, Int64) -> String

## extend AdaptiveColor <: Equatable\<AdaptiveColor>

```cangjie
extend AdaptiveColor <: Equatable<AdaptiveColor>
```

**功能：** 为AdaptiveColor扩展Equatable\<AdaptiveColor>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [AdaptiveColor](#enum-adaptivecolor)

**扩展接口：**

- Equatable\<[AdaptiveColor](#enum-adaptivecolor)>

### operator func ==(AdaptiveColor)

```cangjie
public operator func ==(other: AdaptiveColor): Bool
```

**功能：** 判断两个AdaptiveColor枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AdaptiveColor](#enum-adaptivecolor)|是|-|要比较的另一个AdaptiveColor枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(AdaptiveColor)

```cangjie
public operator func !=(other: AdaptiveColor): Bool
```

**功能：** 判断两个AdaptiveColor枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AdaptiveColor](#enum-adaptivecolor)|是|-|要比较的另一个AdaptiveColor枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Alignment <: Equatable\<Alignment>

```cangjie
extend Alignment <: Equatable<Alignment>
```

**功能：** 为Alignment扩展Equatable\<Alignment>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Alignment](#enum-alignment)

**扩展接口：**

- Equatable\<[Alignment](#enum-alignment)>

### operator func ==(Alignment)

```cangjie
public operator func ==(other: Alignment): Bool
```

**功能：** 判断两个Alignment枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Alignment](#enum-alignment)|是|-|要比较的另一个Alignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Alignment)

```cangjie
public operator func !=(other: Alignment): Bool
```

**功能：** 判断两个Alignment枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Alignment](#enum-alignment)|是|-|要比较的另一个Alignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend AnimationStatus <: Equatable\<AnimationStatus>

```cangjie
extend AnimationStatus <: Equatable<AnimationStatus>
```

**功能：** 为AnimationStatus扩展Equatable\<AnimationStatus>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [AnimationStatus](#enum-animationstatus)

**扩展接口：**

- Equatable\<[AnimationStatus](#enum-animationstatus)>

### operator func ==(AnimationStatus)

```cangjie
public operator func ==(other: AnimationStatus): Bool
```

**功能：** 判断两个AnimationStatus枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AnimationStatus](#enum-animationstatus)|是|-|要比较的另一个AnimationStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(AnimationStatus)

```cangjie
public operator func !=(other: AnimationStatus): Bool
```

**功能：** 判断两个AnimationStatus枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[AnimationStatus](#enum-animationstatus)|是|-|要比较的另一个AnimationStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ArrowPointPosition <: Equatable\<ArrowPointPosition>

```cangjie
extend ArrowPointPosition <: Equatable<ArrowPointPosition>
```

**功能：** 为ArrowPointPosition扩展Equatable\<ArrowPointPosition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ArrowPointPosition](#enum-arrowpointposition)

**扩展接口：**

- Equatable\<[ArrowPointPosition](#enum-arrowpointposition)>

### operator func ==(ArrowPointPosition)

```cangjie
public operator func ==(other: ArrowPointPosition): Bool
```

**功能：** 判断两个ArrowPointPosition枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ArrowPointPosition](#enum-arrowpointposition)|是|-|要比较的另一个ArrowPointPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ArrowPointPosition)

```cangjie
public operator func !=(other: ArrowPointPosition): Bool
```

**功能：** 判断两个ArrowPointPosition枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ArrowPointPosition](#enum-arrowpointposition)|是|-|要比较的另一个ArrowPointPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ArrowPosition <: Equatable\<ArrowPosition>

```cangjie
extend ArrowPosition <: Equatable<ArrowPosition>
```

**功能：** 为ArrowPosition扩展Equatable\<ArrowPosition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ArrowPosition](#enum-arrowposition)

**扩展接口：**

- Equatable\<[ArrowPosition](#enum-arrowposition)>

### operator func ==(ArrowPosition)

```cangjie
public operator func ==(other: ArrowPosition): Bool
```

**功能：** 判断两个ArrowPosition枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ArrowPosition](#enum-arrowposition)|是|-|要比较的另一个ArrowPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ArrowPosition)

```cangjie
public operator func !=(other: ArrowPosition): Bool
```

**功能：** 判断两个ArrowPosition枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ArrowPosition](#enum-arrowposition)|是|-|要比较的另一个ArrowPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Axis <: Equatable\<Axis>

```cangjie
extend Axis <: Equatable<Axis>
```

**功能：** 为Axis扩展Equatable\<Axis>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Axis](#enum-axis)

**扩展接口：**

- Equatable\<[Axis](#enum-axis)>

### operator func ==(Axis)

```cangjie
public operator func ==(other: Axis): Bool
```

**功能：** 判断两个Axis枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Axis](#enum-axis)|是|-|要比较的另一个Axis枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Axis)

```cangjie
public operator func !=(other: Axis): Bool
```

**功能：** 判断两个Axis枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Axis](#enum-axis)|是|-|要比较的另一个Axis枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BarMode <: Equatable\<BarMode>

```cangjie
extend BarMode <: Equatable<BarMode>
```

**功能：** 为BarMode扩展Equatable\<BarMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BarMode](#enum-barmode)

**扩展接口：**

- Equatable\<[BarMode](#enum-barmode)>

### operator func ==(BarMode)

```cangjie
public operator func ==(other: BarMode): Bool
```

**功能：** 判断两个BarMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarMode](#enum-barmode)|是|-|要比较的另一个BarMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BarMode)

```cangjie
public operator func !=(other: BarMode): Bool
```

**功能：** 判断两个BarMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarMode](#enum-barmode)|是|-|要比较的另一个BarMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BarPosition <: Equatable\<BarPosition>

```cangjie
extend BarPosition <: Equatable<BarPosition>
```

**功能：** 为BarPosition扩展Equatable\<BarPosition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BarPosition](#enum-barposition)

**扩展接口：**

- Equatable\<[BarPosition](#enum-barposition)>

### operator func ==(BarPosition)

```cangjie
public operator func ==(other: BarPosition): Bool
```

**功能：** 判断两个BarPosition枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarPosition](#enum-barposition)|是|-|要比较的另一个BarPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BarPosition)

```cangjie
public operator func !=(other: BarPosition): Bool
```

**功能：** 判断两个BarPosition枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarPosition](#enum-barposition)|是|-|要比较的另一个BarPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BarrierDirection <: Equatable\<BarrierDirection>

```cangjie
extend BarrierDirection <: Equatable<BarrierDirection>
```

**功能：** 为BarrierDirection扩展Equatable\<BarrierDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BarrierDirection](#enum-barrierdirection)

**扩展接口：**

- Equatable\<[BarrierDirection](#enum-barrierdirection)>

### operator func ==(BarrierDirection)

```cangjie
public operator func ==(other: BarrierDirection): Bool
```

**功能：** 判断两个BarrierDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarrierDirection](#enum-barrierdirection)|是|-|要比较的另一个BarrierDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BarrierDirection)

```cangjie
public operator func !=(other: BarrierDirection): Bool
```

**功能：** 判断两个BarrierDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarrierDirection](#enum-barrierdirection)|是|-|要比较的另一个BarrierDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BarState <: Equatable\<BarState>

```cangjie
extend BarState <: Equatable<BarState>
```

**功能：** 为BarState扩展Equatable\<BarState>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BarState](#enum-barstate)

**扩展接口：**

- Equatable\<[BarState](#enum-barstate)>

### operator func ==(BarState)

```cangjie
public operator func ==(other: BarState): Bool
```

**功能：** 判断两个BarState枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarState](#enum-barstate)|是|-|要比较的另一个BarState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BarState)

```cangjie
public operator func !=(other: BarState): Bool
```

**功能：** 判断两个BarState枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BarState](#enum-barstate)|是|-|要比较的另一个BarState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BlurStyle <: Equatable\<BlurStyle>

```cangjie
extend BlurStyle <: Equatable<BlurStyle>
```

**功能：** 为BlurStyle扩展Equatable\<BlurStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BlurStyle](#enum-blurstyle)

**扩展接口：**

- Equatable\<[BlurStyle](#enum-blurstyle)>

### operator func ==(BlurStyle)

```cangjie
public operator func ==(other: BlurStyle): Bool
```

**功能：** 判断两个BlurStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BlurStyle](#enum-blurstyle)|是|-|要比较的另一个BlurStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BlurStyle)

```cangjie
public operator func !=(other: BlurStyle): Bool
```

**功能：** 判断两个BlurStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BlurStyle](#enum-blurstyle)|是|-|要比较的另一个BlurStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend BorderStyle <: Equatable\<BorderStyle>

```cangjie
extend BorderStyle <: Equatable<BorderStyle>
```

**功能：** 为BorderStyle扩展Equatable\<BorderStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [BorderStyle](#enum-borderstyle)

**扩展接口：**

- Equatable\<[BorderStyle](#enum-borderstyle)>

### operator func ==(BorderStyle)

```cangjie
public operator func ==(other: BorderStyle): Bool
```

**功能：** 判断两个BorderStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BorderStyle](#enum-borderstyle)|是|-|要比较的另一个BorderStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(BorderStyle)

```cangjie
public operator func !=(other: BorderStyle): Bool
```

**功能：** 判断两个BorderStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[BorderStyle](#enum-borderstyle)|是|-|要比较的另一个BorderStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend CanvasDirection <: Equatable\<CanvasDirection>

```cangjie
extend CanvasDirection <: Equatable<CanvasDirection>
```

**功能：** 为CanvasDirection扩展Equatable\<CanvasDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [CanvasDirection](#enum-canvasdirection)

**扩展接口：**

- Equatable\<[CanvasDirection](#enum-canvasdirection)>

### operator func ==(CanvasDirection)

```cangjie
public operator func ==(other: CanvasDirection): Bool
```

**功能：** 判断两个CanvasDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CanvasDirection](#enum-canvasdirection)|是|-|要比较的另一个CanvasDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(CanvasDirection)

```cangjie
public operator func !=(other: CanvasDirection): Bool
```

**功能：** 判断两个CanvasDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CanvasDirection](#enum-canvasdirection)|是|-|要比较的另一个CanvasDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend CanvasFillRule <: Equatable\<CanvasFillRule>

```cangjie
extend CanvasFillRule <: Equatable<CanvasFillRule>
```

**功能：** 为CanvasFillRule扩展Equatable\<CanvasFillRule>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [CanvasFillRule](#enum-canvasfillrule)

**扩展接口：**

- Equatable\<[CanvasFillRule](#enum-canvasfillrule)>

### operator func ==(CanvasFillRule)

```cangjie
public operator func ==(other: CanvasFillRule): Bool
```

**功能：** 判断两个CanvasFillRule枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CanvasFillRule](#enum-canvasfillrule)|是|-|要比较的另一个CanvasFillRule枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(CanvasFillRule)

```cangjie
public operator func !=(other: CanvasFillRule): Bool
```

**功能：** 判断两个CanvasFillRule枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CanvasFillRule](#enum-canvasfillrule)|是|-|要比较的另一个CanvasFillRule枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend CheckBoxShape <: Equatable\<CheckBoxShape>

```cangjie
extend CheckBoxShape <: Equatable<CheckBoxShape>
```

**功能：** 为CheckBoxShape扩展Equatable\<CheckBoxShape>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [CheckBoxShape](#enum-checkboxshape)

**扩展接口：**

- Equatable\<[CheckBoxShape](#enum-checkboxshape)>

### operator func ==(CheckBoxShape)

```cangjie
public operator func ==(other: CheckBoxShape): Bool
```

**功能：** 判断两个CheckBoxShape枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CheckBoxShape](#enum-checkboxshape)|是|-|要比较的另一个CheckBoxShape枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(CheckBoxShape)

```cangjie
public operator func !=(other: CheckBoxShape): Bool
```

**功能：** 判断两个CheckBoxShape枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CheckBoxShape](#enum-checkboxshape)|是|-|要比较的另一个CheckBoxShape枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ColoringStrategy <: Equatable\<ColoringStrategy>

```cangjie
extend ColoringStrategy <: Equatable<ColoringStrategy>
```

**功能：** 为ColoringStrategy扩展Equatable\<ColoringStrategy>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ColoringStrategy](#enum-coloringstrategy)

**扩展接口：**

- Equatable\<[ColoringStrategy](#enum-coloringstrategy)>

### operator func ==(ColoringStrategy)

```cangjie
public operator func ==(other: ColoringStrategy): Bool
```

**功能：** 判断两个ColoringStrategy枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ColoringStrategy](#enum-coloringstrategy)|是|-|要比较的另一个ColoringStrategy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ColoringStrategy)

```cangjie
public operator func !=(other: ColoringStrategy): Bool
```

**功能：** 判断两个ColoringStrategy枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ColoringStrategy](#enum-coloringstrategy)|是|-|要比较的另一个ColoringStrategy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ContentType <: Equatable\<ContentType>

```cangjie
extend ContentType <: Equatable<ContentType>
```

**功能：** 为ContentType扩展Equatable\<ContentType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ContentType](#enum-contenttype)

**扩展接口：**

- Equatable\<[ContentType](#enum-contenttype)>

### operator func ==(ContentType)

```cangjie
public operator func ==(other: ContentType): Bool
```

**功能：** 判断两个ContentType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ContentType](#enum-contenttype)|是|-|要比较的另一个ContentType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ContentType)

```cangjie
public operator func !=(other: ContentType): Bool
```

**功能：** 判断两个ContentType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ContentType](#enum-contenttype)|是|-|要比较的另一个ContentType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ControlSize <: Equatable\<ControlSize>

```cangjie
extend ControlSize <: Equatable<ControlSize>
```

**功能：** 为ControlSize扩展Equatable\<ControlSize>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ControlSize](#enum-controlsize)

**扩展接口：**

- Equatable\<[ControlSize](#enum-controlsize)>

### operator func ==(ControlSize)

```cangjie
public operator func ==(other: ControlSize): Bool
```

**功能：** 判断两个ControlSize枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ControlSize](#enum-controlsize)|是|-|要比较的另一个ControlSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ControlSize)

```cangjie
public operator func !=(other: ControlSize): Bool
```

**功能：** 判断两个ControlSize枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ControlSize](#enum-controlsize)|是|-|要比较的另一个ControlSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend CopyOptions <: Equatable\<CopyOptions>

```cangjie
extend CopyOptions <: Equatable<CopyOptions>
```

**功能：** 为CopyOptions扩展Equatable\<CopyOptions>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [CopyOptions](#enum-copyoptions)

**扩展接口：**

- Equatable\<[CopyOptions](#enum-copyoptions)>

### operator func ==(CopyOptions)

```cangjie
public operator func ==(other: CopyOptions): Bool
```

**功能：** 判断两个CopyOptions枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CopyOptions](#enum-copyoptions)|是|-|要比较的另一个CopyOptions枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(CopyOptions)

```cangjie
public operator func !=(other: CopyOptions): Bool
```

**功能：** 判断两个CopyOptions枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[CopyOptions](#enum-copyoptions)|是|-|要比较的另一个CopyOptions枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Curve <: Equatable\<Curve>

```cangjie
extend Curve <: Equatable<Curve>
```

**功能：** 为Curve扩展Equatable\<Curve>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Curve](#enum-curve)

**扩展接口：**

- Equatable\<[Curve](#enum-curve)>

### operator func ==(Curve)

```cangjie
public operator func ==(other: Curve): Bool
```

**功能：** 判断两个Curve枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Curve](#enum-curve)|是|-|要比较的另一个Curve枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Curve)

```cangjie
public operator func !=(other: Curve): Bool
```

**功能：** 判断两个Curve枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Curve](#enum-curve)|是|-|要比较的另一个Curve枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend DataPanelType <: Equatable\<DataPanelType>

```cangjie
extend DataPanelType <: Equatable<DataPanelType>
```

**功能：** 为DataPanelType扩展Equatable\<DataPanelType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [DataPanelType](#enum-datapaneltype)

**扩展接口：**

- Equatable\<[DataPanelType](#enum-datapaneltype)>

### operator func ==(DataPanelType)

```cangjie
public operator func ==(other: DataPanelType): Bool
```

**功能：** 判断两个DataPanelType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DataPanelType](#enum-datapaneltype)|是|-|要比较的另一个DataPanelType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(DataPanelType)

```cangjie
public operator func !=(other: DataPanelType): Bool
```

**功能：** 判断两个DataPanelType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DataPanelType](#enum-datapaneltype)|是|-|要比较的另一个DataPanelType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend DialogAlignment <: Equatable\<DialogAlignment>

```cangjie
extend DialogAlignment <: Equatable<DialogAlignment>
```

**功能：** 为DialogAlignment扩展Equatable\<DialogAlignment>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [DialogAlignment](#enum-dialogalignment)

**扩展接口：**

- Equatable\<[DialogAlignment](#enum-dialogalignment)>

### operator func ==(DialogAlignment)

```cangjie
public operator func ==(other: DialogAlignment): Bool
```

**功能：** 判断两个DialogAlignment枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DialogAlignment](#enum-dialogalignment)|是|-|要比较的另一个DialogAlignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(DialogAlignment)

```cangjie
public operator func !=(other: DialogAlignment): Bool
```

**功能：** 判断两个DialogAlignment枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DialogAlignment](#enum-dialogalignment)|是|-|要比较的另一个DialogAlignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend DialogButtonStyle <: Equatable\<DialogButtonStyle>

```cangjie
extend DialogButtonStyle <: Equatable<DialogButtonStyle>
```

**功能：** 为DialogButtonStyle扩展Equatable\<DialogButtonStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [DialogButtonStyle](#enum-dialogbuttonstyle)

**扩展接口：**

- Equatable\<[DialogButtonStyle](#enum-dialogbuttonstyle)>

### operator func ==(DialogButtonStyle)

```cangjie
public operator func ==(other: DialogButtonStyle): Bool
```

**功能：** 判断两个DialogButtonStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DialogButtonStyle](#enum-dialogbuttonstyle)|是|-|要比较的另一个DialogButtonStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(DialogButtonStyle)

```cangjie
public operator func !=(other: DialogButtonStyle): Bool
```

**功能：** 判断两个DialogButtonStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DialogButtonStyle](#enum-dialogbuttonstyle)|是|-|要比较的另一个DialogButtonStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Direction <: Equatable\<Direction>

```cangjie
extend Direction <: Equatable<Direction>
```

**功能：** 为Direction扩展Equatable\<Direction>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Direction](#enum-direction)

**扩展接口：**

- Equatable\<[Direction](#enum-direction)>

### operator func ==(Direction)

```cangjie
public operator func ==(other: Direction): Bool
```

**功能：** 判断两个Direction枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Direction](#enum-direction)|是|-|要比较的另一个Direction枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Direction)

```cangjie
public operator func !=(other: Direction): Bool
```

**功能：** 判断两个Direction枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Direction](#enum-direction)|是|-|要比较的另一个Direction枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend DismissReason <: Equatable\<DismissReason>

```cangjie
extend DismissReason <: Equatable<DismissReason>
```

**功能：** 为DismissReason扩展Equatable\<DismissReason>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [DismissReason](#enum-dismissreason)

**扩展接口：**

- Equatable\<[DismissReason](#enum-dismissreason)>

### operator func ==(DismissReason)

```cangjie
public operator func ==(other: DismissReason): Bool
```

**功能：** 判断两个DismissReason枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DismissReason](#enum-dismissreason)|是|-|要比较的另一个DismissReason枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(DismissReason)

```cangjie
public operator func !=(other: DismissReason): Bool
```

**功能：** 判断两个DismissReason枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[DismissReason](#enum-dismissreason)|是|-|要比较的另一个DismissReason枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend DynamicRangeMode <: Equatable\<DynamicRangeMode>

```cangjie
extend DynamicRangeMode <: Equatable<DynamicRangeMode>
```

**功能：** 为DynamicRangeMode扩展Equatable\<DynamicRangeMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [DynamicRangeMode](#enum-dynamicrangemode)

**扩展接口：**

- Equatable\<[DynamicRangeMode](#enum-dynamicrangemode)>

### operator func ==(DynamicRangeMode)

```cangjie
public operator func ==(other: DynamicRangeMode): Bool
```

**功能：** 比较两个DynamicRangeMode是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| other | [DynamicRangeMode](#enum-dynamicrangemode) | 是 | 用于比较的 DynamicRangeMode。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 两个 DynamicRangeMode 相等返回 true，否则返回 false。 |

### operator func !=(DynamicRangeMode)

```cangjie
public operator func !=(other: DynamicRangeMode): Bool
```

**功能：** 比较两个DynamicRangeMode是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| other | [DynamicRangeMode](#enum-dynamicrangemode) | 是 | 用于比较的 DynamicRangeMode。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 两个 DynamicRangeMode 不相等返回 true，否则返回 false。 |

## extend Edge <: Equatable\<Edge>

```cangjie
extend Edge <: Equatable<Edge>
```

**功能：** 为Edge扩展Equatable\<Edge>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Edge](#enum-edge)

**扩展接口：**

- Equatable\<[Edge](#enum-edge)>

### operator func ==(Edge)

```cangjie
public operator func ==(other: Edge): Bool
```

**功能：** 判断两个Edge枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Edge](#enum-edge)|是|-|要比较的另一个Edge枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Edge)

```cangjie
public operator func !=(other: Edge): Bool
```

**功能：** 判断两个Edge枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Edge](#enum-edge)|是|-|要比较的另一个Edge枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend EdgeEffect <: Equatable\<EdgeEffect>

```cangjie
extend EdgeEffect <: Equatable<EdgeEffect>
```

**功能：** 为EdgeEffect扩展Equatable\<EdgeEffect>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [EdgeEffect](#enum-edgeeffect)

**扩展接口：**

- Equatable\<[EdgeEffect](#enum-edgeeffect)>

### operator func ==(EdgeEffect)

```cangjie
public operator func ==(other: EdgeEffect): Bool
```

**功能：** 判断两个EdgeEffect枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[EdgeEffect](#enum-edgeeffect)|是|-|要比较的另一个EdgeEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(EdgeEffect)

```cangjie
public operator func !=(other: EdgeEffect): Bool
```

**功能：** 判断两个EdgeEffect枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[EdgeEffect](#enum-edgeeffect)|是|-|要比较的另一个EdgeEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend EllipsisMode <: Equatable\<EllipsisMode>

```cangjie
extend EllipsisMode <: Equatable<EllipsisMode>
```

**功能：** 为EllipsisMode扩展Equatable\<EllipsisMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [EllipsisMode](#enum-ellipsismode)

**扩展接口：**

- Equatable\<[EllipsisMode](#enum-ellipsismode)>

### operator func ==(EllipsisMode)

```cangjie
public operator func ==(other: EllipsisMode): Bool
```

**功能：** 比较两个EllipsisMode是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| other | [EllipsisMode](#enum-ellipsismode) | 是 | 用于比较的 EllipsisMode。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 两个 EllipsisMode 相等返回 true，否则返回 false。 |

### operator func !=(EllipsisMode)

```cangjie
public operator func !=(other: EllipsisMode): Bool
```

**功能：** 比较两个EllipsisMode是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| other | [EllipsisMode](#enum-ellipsismode) | 是 | 用于比较的 EllipsisMode。 |

**返回值：**

| 类型 | 说明 |
| :--- | :--- |
| Bool | 两个 EllipsisMode 不相等返回 true，否则返回 false。 |

## extend EnterKeyType <: Equatable\<EnterKeyType>

```cangjie
extend EnterKeyType <: Equatable<EnterKeyType>
```

**功能：** 为EnterKeyType扩展Equatable\<EnterKeyType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [EnterKeyType](#enum-enterkeytype)

**扩展接口：**

- Equatable\<[EnterKeyType](#enum-enterkeytype)>

### operator func ==(EnterKeyType)

```cangjie
public operator func ==(other: EnterKeyType): Bool
```

**功能：** 判断两个EnterKeyType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[EnterKeyType](#enum-enterkeytype)|是|-|要比较的另一个EnterKeyType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(EnterKeyType)

```cangjie
public operator func !=(other: EnterKeyType): Bool
```

**功能：** 判断两个EnterKeyType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[EnterKeyType](#enum-enterkeytype)|是|-|要比较的另一个EnterKeyType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FillMode <: Equatable\<FillMode>

```cangjie
extend FillMode <: Equatable<FillMode>
```

**功能：** 为FillMode扩展Equatable\<FillMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FillMode](#enum-fillmode)

**扩展接口：**

- Equatable\<[FillMode](#enum-fillmode)>

### operator func ==(FillMode)

```cangjie
public operator func ==(other: FillMode): Bool
```

**功能：** 判断两个FillMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FillMode](#enum-fillmode)|是|-|要比较的另一个FillMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FillMode)

```cangjie
public operator func !=(other: FillMode): Bool
```

**功能：** 判断两个FillMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FillMode](#enum-fillmode)|是|-|要比较的另一个FillMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FinishCallbackType <: Equatable\<FinishCallbackType>

```cangjie
extend FinishCallbackType <: Equatable<FinishCallbackType>
```

**功能：** 为FinishCallbackType扩展Equatable\<FinishCallbackType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FinishCallbackType](#enum-finishcallbacktype)

**扩展接口：**

- Equatable\<[FinishCallbackType](#enum-finishcallbacktype)>

### operator func ==(FinishCallbackType)

```cangjie
public operator func ==(other: FinishCallbackType): Bool
```

**功能：** 判断两个FinishCallbackType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FinishCallbackType](#enum-finishcallbacktype)|是|-|要比较的另一个FinishCallbackType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FinishCallbackType)

```cangjie
public operator func !=(other: FinishCallbackType): Bool
```

**功能：** 判断两个FinishCallbackType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FinishCallbackType](#enum-finishcallbacktype)|是|-|要比较的另一个FinishCallbackType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FlexAlign <: Equatable\<FlexAlign>

```cangjie
extend FlexAlign <: Equatable<FlexAlign>
```

**功能：** 为FlexAlign扩展Equatable\<FlexAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FlexAlign](#enum-flexalign)

**扩展接口：**

- Equatable\<[FlexAlign](#enum-flexalign)>

### operator func ==(FlexAlign)

```cangjie
public operator func ==(other: FlexAlign): Bool
```

**功能：** 判断两个FlexAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexAlign](#enum-flexalign)|是|-|要比较的另一个FlexAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FlexAlign)

```cangjie
public operator func !=(other: FlexAlign): Bool
```

**功能：** 判断两个FlexAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexAlign](#enum-flexalign)|是|-|要比较的另一个FlexAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FlexDirection <: Equatable\<FlexDirection>

```cangjie
extend FlexDirection <: Equatable<FlexDirection>
```

**功能：** 为FlexDirection扩展Equatable\<FlexDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FlexDirection](#enum-flexdirection)

**扩展接口：**

- Equatable\<[FlexDirection](#enum-flexdirection)>

### operator func ==(FlexDirection)

```cangjie
public operator func ==(other: FlexDirection): Bool
```

**功能：** 判断两个FlexDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexDirection](#enum-flexdirection)|是|-|要比较的另一个FlexDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FlexDirection)

```cangjie
public operator func !=(other: FlexDirection): Bool
```

**功能：** 判断两个FlexDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexDirection](#enum-flexdirection)|是|-|要比较的另一个FlexDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FlexWrap <: Equatable\<FlexWrap>

```cangjie
extend FlexWrap <: Equatable<FlexWrap>
```

**功能：** 为FlexWrap扩展Equatable\<FlexWrap>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FlexWrap](#enum-flexwrap)

**扩展接口：**

- Equatable\<[FlexWrap](#enum-flexwrap)>

### operator func ==(FlexWrap)

```cangjie
public operator func ==(other: FlexWrap): Bool
```

**功能：** 判断两个FlexWrap枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexWrap](#enum-flexwrap)|是|-|要比较的另一个FlexWrap枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FlexWrap)

```cangjie
public operator func !=(other: FlexWrap): Bool
```

**功能：** 判断两个FlexWrap枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FlexWrap](#enum-flexwrap)|是|-|要比较的另一个FlexWrap枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Float64 <: LengthProp & Length

```cangjie
extend Float64 <: LengthProp & Length
```

**功能：** 为Float64扩展LengthProp、Length接口。

**被扩展类型：**

- Float64

**扩展接口：**

- [LengthProp](#interface-lengthprop)
- [Length](#interface-length)

### prop px

```cangjie
public prop px: Length
```

**功能：** 以px为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop vp

```cangjie
public prop vp: Length
```

**功能：** 以vp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop fp

```cangjie
public prop fp: Length
```

**功能：** 以fp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop percent

```cangjie
public prop percent: Length
```

**功能：** 以百分比为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop lpx

```cangjie
public prop lpx: Length
```

**功能：** 以lpx为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop value

```cangjie
public prop value: Float64
```

**功能：** 长度属性的值。

**类型：** Float64

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**功能：** 长度属性的单位。

**类型：** [LengthUnit](#enum-lengthunit)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## extend FontStyle <: Equatable\<FontStyle>

```cangjie
extend FontStyle <: Equatable<FontStyle>
```

**功能：** 为FontStyle扩展Equatable\<FontStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FontStyle](#enum-fontstyle)

**扩展接口：**

- Equatable\<[FontStyle](#enum-fontstyle)>

### operator func ==(FontStyle)

```cangjie
public operator func ==(other: FontStyle): Bool
```

**功能：** 判断两个FontStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FontStyle](#enum-fontstyle)|是|-|要比较的另一个FontStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FontStyle)

```cangjie
public operator func !=(other: FontStyle): Bool
```

**功能：** 判断两个FontStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FontStyle](#enum-fontstyle)|是|-|要比较的另一个FontStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FontWeight <: Equatable\<FontWeight>

```cangjie
extend FontWeight <: Equatable<FontWeight>
```

**功能：** 为FontWeight扩展Equatable\<FontWeight>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FontWeight](#enum-fontweight)

**扩展接口：**

- Equatable\<[FontWeight](#enum-fontweight)>

### operator func ==(FontWeight)

```cangjie
public operator func ==(other: FontWeight): Bool
```

**功能：** 判断两个FontWeight枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FontWeight](#enum-fontweight)|是|-|要比较的另一个FontWeight枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FontWeight)

```cangjie
public operator func !=(other: FontWeight): Bool
```

**功能：** 判断两个FontWeight枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FontWeight](#enum-fontweight)|是|-|要比较的另一个FontWeight枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend FunctionKey <: CombinationKeyType

```cangjie
extend FunctionKey <: CombinationKeyType
```

**功能：** 为FunctionKey扩展CombinationKeyType接口。

**被扩展类型：**

- [FunctionKey](#enum-functionkey)

**扩展接口：**

- CombinationKeyType

## extend FunctionKey <: Equatable\<FunctionKey>

```cangjie
extend FunctionKey <: Equatable<FunctionKey>
```

**功能：** 为FunctionKey扩展Equatable\<FunctionKey>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [FunctionKey](#enum-functionkey)

**扩展接口：**

- Equatable\<[FunctionKey](#enum-functionkey)>

### operator func ==(FunctionKey)

```cangjie
public operator func ==(other: FunctionKey): Bool
```

**功能：** 判断两个FunctionKey枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FunctionKey](#enum-functionkey)|是|-|要比较的另一个FunctionKey枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(FunctionKey)

```cangjie
public operator func !=(other: FunctionKey): Bool
```

**功能：** 判断两个FunctionKey枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[FunctionKey](#enum-functionkey)|是|-|要比较的另一个FunctionKey枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend GestureMask <: Equatable\<GestureMask>

```cangjie
extend GestureMask <: Equatable<GestureMask>
```

**功能：** 为GestureMask扩展Equatable\<GestureMask>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [GestureMask](#enum-gesturemask)

**扩展接口：**

- Equatable\<[GestureMask](#enum-gesturemask)>

### operator func ==(GestureMask)

```cangjie
public operator func ==(other: GestureMask): Bool
```

**功能：** 判断两个GestureMask枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GestureMask](#enum-gesturemask)|是|-|要比较的另一个GestureMask枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(GestureMask)

```cangjie
public operator func !=(other: GestureMask): Bool
```

**功能：** 判断两个GestureMask枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GestureMask](#enum-gesturemask)|是|-|要比较的另一个GestureMask枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend GestureMode <: Equatable\<GestureMode>

```cangjie
extend GestureMode <: Equatable<GestureMode>
```

**功能：** 为GestureMode扩展Equatable\<GestureMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [GestureMode](#enum-gesturemode)

**扩展接口：**

- Equatable\<[GestureMode](#enum-gesturemode)>

### operator func ==(GestureMode)

```cangjie
public operator func ==(other: GestureMode): Bool
```

**功能：** 判断两个GestureMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GestureMode](#enum-gesturemode)|是|-|要比较的另一个GestureMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(GestureMode)

```cangjie
public operator func !=(other: GestureMode): Bool
```

**功能：** 判断两个GestureMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GestureMode](#enum-gesturemode)|是|-|要比较的另一个GestureMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend GradientDirection <: Equatable\<GradientDirection>

```cangjie
extend GradientDirection <: Equatable<GradientDirection>
```

**功能：** 为GradientDirection扩展Equatable\<GradientDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [GradientDirection](#enum-gradientdirection)

**扩展接口：**

- Equatable\<[GradientDirection](#enum-gradientdirection)>

### operator func ==(GradientDirection)

```cangjie
public operator func ==(other: GradientDirection): Bool
```

**功能：** 判断两个GradientDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GradientDirection](#enum-gradientdirection)|是|-|要比较的另一个GradientDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(GradientDirection)

```cangjie
public operator func !=(other: GradientDirection): Bool
```

**功能：** 判断两个GradientDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[GradientDirection](#enum-gradientdirection)|是|-|要比较的另一个GradientDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend HitTestMode <: Equatable\<HitTestMode>

```cangjie
extend HitTestMode <: Equatable<HitTestMode>
```

**功能：** 为HitTestMode扩展Equatable\<HitTestMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [HitTestMode](#enum-hittestmode)

**扩展接口：**

- Equatable\<[HitTestMode](#enum-hittestmode)>

### operator func ==(HitTestMode)

```cangjie
public operator func ==(other: HitTestMode): Bool
```

**功能：** 判断两个HitTestMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HitTestMode](#enum-hittestmode)|是|-|要比较的另一个HitTestMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(HitTestMode)

```cangjie
public operator func !=(other: HitTestMode): Bool
```

**功能：** 判断两个HitTestMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HitTestMode](#enum-hittestmode)|是|-|要比较的另一个HitTestMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend HorizontalAlign <: Equatable\<HorizontalAlign>

```cangjie
extend HorizontalAlign <: Equatable<HorizontalAlign>
```

**功能：** 为HorizontalAlign扩展Equatable\<HorizontalAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [HorizontalAlign](#enum-horizontalalign)

**扩展接口：**

- Equatable\<[HorizontalAlign](#enum-horizontalalign)>

### operator func ==(HorizontalAlign)

```cangjie
public operator func ==(other: HorizontalAlign): Bool
```

**功能：** 判断两个HorizontalAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HorizontalAlign](#enum-horizontalalign)|是|-|要比较的另一个HorizontalAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(HorizontalAlign)

```cangjie
public operator func !=(other: HorizontalAlign): Bool
```

**功能：** 判断两个HorizontalAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HorizontalAlign](#enum-horizontalalign)|是|-|要比较的另一个HorizontalAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend HoverEffect <: Equatable\<HoverEffect>

```cangjie
extend HoverEffect <: Equatable<HoverEffect>
```

**功能：** 为HoverEffect扩展Equatable\<HoverEffect>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [HoverEffect](#enum-hovereffect)

**扩展接口：**

- Equatable\<[HoverEffect](#enum-hovereffect)>

### operator func ==(HoverEffect)

```cangjie
public operator func ==(other: HoverEffect): Bool
```

**功能：** 判断两个HoverEffect枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HoverEffect](#enum-hovereffect)|是|-|要比较的另一个HoverEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(HoverEffect)

```cangjie
public operator func !=(other: HoverEffect): Bool
```

**功能：** 判断两个HoverEffect枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[HoverEffect](#enum-hovereffect)|是|-|要比较的另一个HoverEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageFit <: Equatable\<ImageFit>

```cangjie
extend ImageFit <: Equatable<ImageFit>
```

**功能：** 为ImageFit扩展Equatable\<ImageFit>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageFit](#enum-imagefit)

**扩展接口：**

- Equatable\<[ImageFit](#enum-imagefit)>

### operator func ==(ImageFit)

```cangjie
public operator func ==(other: ImageFit): Bool
```

**功能：** 判断两个ImageFit枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageFit](#enum-imagefit)|是|-|要比较的另一个ImageFit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageFit)

```cangjie
public operator func !=(other: ImageFit): Bool
```

**功能：** 判断两个ImageFit枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageFit](#enum-imagefit)|是|-|要比较的另一个ImageFit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageInterpolation <: Equatable\<ImageInterpolation>

```cangjie
extend ImageInterpolation <: Equatable<ImageInterpolation>
```

**功能：** 为ImageInterpolation扩展Equatable\<ImageInterpolation>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageInterpolation](#enum-imageinterpolation)

**扩展接口：**

- Equatable\<[ImageInterpolation](#enum-imageinterpolation)>

### operator func ==(ImageInterpolation)

```cangjie
public operator func ==(other: ImageInterpolation): Bool
```

**功能：** 判断两个ImageInterpolation枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageInterpolation](#enum-imageinterpolation)|是|-|要比较的另一个ImageInterpolation枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageInterpolation)

```cangjie
public operator func !=(other: ImageInterpolation): Bool
```

**功能：** 判断两个ImageInterpolation枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageInterpolation](#enum-imageinterpolation)|是|-|要比较的另一个ImageInterpolation枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageRenderMode <: Equatable\<ImageRenderMode>

```cangjie
extend ImageRenderMode <: Equatable<ImageRenderMode>
```

**功能：** 为ImageRenderMode扩展Equatable\<ImageRenderMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageRenderMode](#enum-imagerendermode)

**扩展接口：**

- Equatable\<[ImageRenderMode](#enum-imagerendermode)>

### operator func ==(ImageRenderMode)

```cangjie
public operator func ==(other: ImageRenderMode): Bool
```

**功能：** 判断两个ImageRenderMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageRenderMode](#enum-imagerendermode)|是|-|要比较的另一个ImageRenderMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageRenderMode)

```cangjie
public operator func !=(other: ImageRenderMode): Bool
```

**功能：** 判断两个ImageRenderMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageRenderMode](#enum-imagerendermode)|是|-|要比较的另一个ImageRenderMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageRepeat <: Equatable\<ImageRepeat>

```cangjie
extend ImageRepeat <: Equatable<ImageRepeat>
```

**功能：** 为ImageRepeat扩展Equatable\<ImageRepeat>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageRepeat](#enum-imagerepeat)

**扩展接口：**

- Equatable\<[ImageRepeat](#enum-imagerepeat)>

### operator func ==(ImageRepeat)

```cangjie
public operator func ==(other: ImageRepeat): Bool
```

**功能：** 判断两个ImageRepeat枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageRepeat](#enum-imagerepeat)|是|-|要比较的另一个ImageRepeat枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageRepeat)

```cangjie
public operator func !=(other: ImageRepeat): Bool
```

**功能：** 判断两个ImageRepeat枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageRepeat](#enum-imagerepeat)|是|-|要比较的另一个ImageRepeat枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageSize <: Equatable\<ImageSize>

```cangjie
extend ImageSize <: Equatable<ImageSize>
```

**功能：** 为ImageSize扩展Equatable\<ImageSize>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageSize](#enum-imagesize)

**扩展接口：**

- Equatable\<[ImageSize](#enum-imagesize)>

### operator func ==(ImageSize)

```cangjie
public operator func ==(other: ImageSize): Bool
```

**功能：** 判断两个ImageSize枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSize](#enum-imagesize)|是|-|要比较的另一个ImageSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageSize)

```cangjie
public operator func !=(other: ImageSize): Bool
```

**功能：** 判断两个ImageSize枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSize](#enum-imagesize)|是|-|要比较的另一个ImageSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageSmoothingQuality <: Equatable\<ImageSmoothingQuality>

```cangjie
extend ImageSmoothingQuality <: Equatable<ImageSmoothingQuality>
```

**功能：** 为ImageSmoothingQuality扩展Equatable\<ImageSmoothingQuality>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageSmoothingQuality](#enum-imagesmoothingquality)

**扩展接口：**

- Equatable\<[ImageSmoothingQuality](#enum-imagesmoothingquality)>

### operator func ==(ImageSmoothingQuality)

```cangjie
public operator func ==(other: ImageSmoothingQuality): Bool
```

**功能：** 判断两个ImageSmoothingQuality枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSmoothingQuality](#enum-imagesmoothingquality)|是|-|要比较的另一个ImageSmoothingQuality枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageSmoothingQuality)

```cangjie
public operator func !=(other: ImageSmoothingQuality): Bool
```

**功能：** 判断两个ImageSmoothingQuality枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSmoothingQuality](#enum-imagesmoothingquality)|是|-|要比较的另一个ImageSmoothingQuality枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ImageSpanAlignment <: Equatable\<ImageSpanAlignment>

```cangjie
extend ImageSpanAlignment <: Equatable<ImageSpanAlignment>
```

**功能：** 为ImageSpanAlignment扩展Equatable\<ImageSpanAlignment>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ImageSpanAlignment](#enum-imagespanalignment)

**扩展接口：**

- Equatable\<[ImageSpanAlignment](#enum-imagespanalignment)>

### operator func ==(ImageSpanAlignment)

```cangjie
public operator func ==(other: ImageSpanAlignment): Bool
```

**功能：** 判断两个ImageSpanAlignment枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSpanAlignment](#enum-imagespanalignment)|是|-|要比较的另一个ImageSpanAlignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ImageSpanAlignment)

```cangjie
public operator func !=(other: ImageSpanAlignment): Bool
```

**功能：** 判断两个ImageSpanAlignment枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ImageSpanAlignment](#enum-imagespanalignment)|是|-|要比较的另一个ImageSpanAlignment枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend IndexerAlign <: Equatable\<IndexerAlign>

```cangjie
extend IndexerAlign <: Equatable<IndexerAlign>
```

**功能：** 为IndexerAlign扩展Equatable\<IndexerAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [IndexerAlign](#enum-indexeralign)

**扩展接口：**

- Equatable\<[IndexerAlign](#enum-indexeralign)>

### operator func ==(IndexerAlign)

```cangjie
public operator func ==(other: IndexerAlign): Bool
```

**功能：** 判断两个IndexerAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[IndexerAlign](#enum-indexeralign)|是|-|要比较的另一个IndexerAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(IndexerAlign)

```cangjie
public operator func !=(other: IndexerAlign): Bool
```

**功能：** 判断两个IndexerAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[IndexerAlign](#enum-indexeralign)|是|-|要比较的另一个IndexerAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend InputType <: Equatable\<InputType>

```cangjie
extend InputType <: Equatable<InputType>
```

**功能：** 为InputType扩展Equatable\<InputType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [InputType](#enum-inputtype)

**扩展接口：**

- Equatable\<[InputType](#enum-inputtype)>

### operator func ==(InputType)

```cangjie
public operator func ==(other: InputType): Bool
```

**功能：** 判断两个InputType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[InputType](#enum-inputtype)|是|-|要比较的另一个InputType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(InputType)

```cangjie
public operator func !=(other: InputType): Bool
```

**功能：** 判断两个InputType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[InputType](#enum-inputtype)|是|-|要比较的另一个InputType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Int64 <: LengthProp & Length

```cangjie
extend Int64 <: LengthProp & Length
```

**功能：** 为Int64扩展LengthProp、Length接口。

**被扩展类型：**

- Int64

**扩展接口：**

- [LengthProp](#interface-lengthprop)
- [Length](#interface-length)

### prop px

```cangjie
public prop px: Length
```

**功能：** 以px为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop vp

```cangjie
public prop vp: Length
```

**功能：** 以vp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop fp

```cangjie
public prop fp: Length
```

**功能：** 以fp为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop percent

```cangjie
public prop percent: Length
```

**功能：** 以百分比为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop lpx

```cangjie
public prop lpx: Length
```

**功能：** 以lpx为单位的长度属性。

**类型：** [Length](#interface-length)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop value

```cangjie
public prop value: Float64
```

**功能：** 长度属性的值。

**类型：** Float64

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

### prop unitType

```cangjie
public prop unitType: LengthUnit
```

**功能：** 长度属性的单位。

**类型：** [LengthUnit](#enum-lengthunit)

**读写能力：** 只读

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

## extend Int64 <: ResourceColor

```cangjie
extend Int64 <: ResourceColor
```

**功能：** 为Int64扩展ResourceColor接口，实现转为UInt32颜色取值功能。

**被扩展类型：**

- Int64

**扩展接口：**

- [ResourceColor](#interface-resourcecolor)

### func toUInt32()

```cangjie
public func toUInt32(): UInt32
```

**功能：** 转为UInt32颜色取值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|UInt32|ResourceColor的UInt32值。|

## extend InteractionHand <: Equatable\<InteractionHand>

```cangjie
extend InteractionHand <: Equatable<InteractionHand>
```

**功能：** 为InteractionHand扩展Equatable\<InteractionHand>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [InteractionHand](#enum-interactionhand)

**扩展接口：**

- Equatable\<[InteractionHand](#enum-interactionhand)>

### operator func ==(InteractionHand)

```cangjie
public operator func ==(other: InteractionHand): Bool
```

**功能：** 判断两个InteractionHand枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[InteractionHand](#enum-interactionhand)|是|-|要比较的另一个InteractionHand枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(InteractionHand)

```cangjie
public operator func !=(other: InteractionHand): Bool
```

**功能：** 判断两个InteractionHand枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[InteractionHand](#enum-interactionhand)|是|-|要比较的另一个InteractionHand枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ItemAlign <: Equatable\<ItemAlign>

```cangjie
extend ItemAlign <: Equatable<ItemAlign>
```

**功能：** 为ItemAlign扩展Equatable\<ItemAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ItemAlign](#enum-itemalign)

**扩展接口：**

- Equatable\<[ItemAlign](#enum-itemalign)>

### operator func ==(ItemAlign)

```cangjie
public operator func ==(other: ItemAlign): Bool
```

**功能：** 判断两个ItemAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ItemAlign](#enum-itemalign)|是|-|要比较的另一个ItemAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ItemAlign)

```cangjie
public operator func !=(other: ItemAlign): Bool
```

**功能：** 判断两个ItemAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ItemAlign](#enum-itemalign)|是|-|要比较的另一个ItemAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ItemState <: Equatable\<ItemState>

```cangjie
extend ItemState <: Equatable<ItemState>
```

**功能：** 为ItemState扩展Equatable\<ItemState>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ItemState](#enum-itemstate)

**扩展接口：**

- Equatable\<[ItemState](#enum-itemstate)>

### operator func ==(ItemState)

```cangjie
public operator func ==(other: ItemState): Bool
```

**功能：** 判断两个ItemState枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ItemState](#enum-itemstate)|是|-|要比较的另一个ItemState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ItemState)

```cangjie
public operator func !=(other: ItemState): Bool
```

**功能：** 判断两个ItemState枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ItemState](#enum-itemstate)|是|-|要比较的另一个ItemState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend KeySource <: Equatable\<KeySource>

```cangjie
extend KeySource <: Equatable<KeySource>
```

**功能：** 为KeySource扩展Equatable\<KeySource>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [KeySource](#enum-keysource)

**扩展接口：**

- Equatable\<[KeySource](#enum-keysource)>

### operator func ==(KeySource)

```cangjie
public operator func ==(other: KeySource): Bool
```

**功能：** 判断两个KeySource枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[KeySource](#enum-keysource)|是|-|要比较的另一个KeySource枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(KeySource)

```cangjie
public operator func !=(other: KeySource): Bool
```

**功能：** 判断两个KeySource枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[KeySource](#enum-keysource)|是|-|要比较的另一个KeySource枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend KeyType <: Equatable\<KeyType>

```cangjie
extend KeyType <: Equatable<KeyType>
```

**功能：** 为KeyType扩展Equatable\<KeyType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [KeyType](#enum-keytype)

**扩展接口：**

- Equatable\<[KeyType](#enum-keytype)>

### operator func ==(KeyType)

```cangjie
public operator func ==(other: KeyType): Bool
```

**功能：** 判断两个KeyType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[KeyType](#enum-keytype)|是|-|要比较的另一个KeyType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(KeyType)

```cangjie
public operator func !=(other: KeyType): Bool
```

**功能：** 判断两个KeyType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[KeyType](#enum-keytype)|是|-|要比较的另一个KeyType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend LengthMetricsUnit <: Equatable\<LengthMetricsUnit>

```cangjie
extend LengthMetricsUnit <: Equatable<LengthMetricsUnit>
```

**功能：** 为LengthMetricsUnit扩展Equatable\<LengthMetricsUnit>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [LengthMetricsUnit](#enum-lengthmetricsunit)

**扩展接口：**

- Equatable\<[LengthMetricsUnit](#enum-lengthmetricsunit)>

### operator func ==(LengthMetricsUnit)

```cangjie
public operator func ==(other: LengthMetricsUnit): Bool
```

**功能：** 判断两个LengthMetricsUnit枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LengthMetricsUnit](#enum-lengthmetricsunit)|是|-|要比较的另一个LengthMetricsUnit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(LengthMetricsUnit)

```cangjie
public operator func !=(other: LengthMetricsUnit): Bool
```

**功能：** 判断两个LengthMetricsUnit枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LengthMetricsUnit](#enum-lengthmetricsunit)|是|-|要比较的另一个LengthMetricsUnit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend LengthUnit <: Equatable\<LengthUnit>

```cangjie
extend LengthUnit <: Equatable<LengthUnit>
```

**功能：** 为LengthUnit扩展Equatable\<LengthUnit>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [LengthUnit](#enum-lengthunit)

**扩展接口：**

- Equatable\<[LengthUnit](#enum-lengthunit)>

### operator func !=(LengthUnit)

```cangjie
public operator func !=(other: LengthUnit): Bool
```

**功能：** 不等比较运算符。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LengthUnit](#enum-lengthunit)|是|-|要比较的另一个LengthUnit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|比较结果，不相等时返回true。|

### operator func ==(LengthUnit)

```cangjie
public operator func ==(other: LengthUnit): Bool
```

**功能：** 相等比较运算符。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LengthUnit](#enum-lengthunit)|是|-|要比较的另一个LengthUnit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|比较结果，相等时返回true。|

## extend LineBreakStrategy <: Equatable\<LineBreakStrategy>

```cangjie
extend LineBreakStrategy <: Equatable<LineBreakStrategy>
```

**功能：** 为LineBreakStrategy扩展Equatable\<LineBreakStrategy>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [LineBreakStrategy](#enum-linebreakstrategy)

**扩展接口：**

- Equatable\<[LineBreakStrategy](#enum-linebreakstrategy)>

### operator func ==(LineBreakStrategy)

```cangjie
public operator func ==(other: LineBreakStrategy): Bool
```

**功能：** 判断两个LineBreakStrategy枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineBreakStrategy](#enum-linebreakstrategy)|是|-|要比较的另一个LineBreakStrategy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(LineBreakStrategy)

```cangjie
public operator func !=(other: LineBreakStrategy): Bool
```

**功能：** 判断两个LineBreakStrategy枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineBreakStrategy](#enum-linebreakstrategy)|是|-|要比较的另一个LineBreakStrategy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend LineCapStyle <: Equatable\<LineCapStyle>

```cangjie
extend LineCapStyle <: Equatable<LineCapStyle>
```

**功能：** 为LineCapStyle扩展Equatable\<LineCapStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [LineCapStyle](#enum-linecapstyle)

**扩展接口：**

- Equatable\<[LineCapStyle](#enum-linecapstyle)>

### operator func ==(LineCapStyle)

```cangjie
public operator func ==(other: LineCapStyle): Bool
```

**功能：** 判断两个LineCapStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineCapStyle](#enum-linecapstyle)|是|-|要比较的另一个LineCapStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(LineCapStyle)

```cangjie
public operator func !=(other: LineCapStyle): Bool
```

**功能：** 判断两个LineCapStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineCapStyle](#enum-linecapstyle)|是|-|要比较的另一个LineCapStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend LineJoinStyle <: Equatable\<LineJoinStyle>

```cangjie
extend LineJoinStyle <: Equatable<LineJoinStyle>
```

**功能：** 为LineJoinStyle扩展Equatable\<LineJoinStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [LineJoinStyle](#enum-linejoinstyle)

**扩展接口：**

- Equatable\<[LineJoinStyle](#enum-linejoinstyle)>

### operator func ==(LineJoinStyle)

```cangjie
public operator func ==(other: LineJoinStyle): Bool
```

**功能：** 判断两个LineJoinStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineJoinStyle](#enum-linejoinstyle)|是|-|要比较的另一个LineJoinStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(LineJoinStyle)

```cangjie
public operator func !=(other: LineJoinStyle): Bool
```

**功能：** 判断两个LineJoinStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[LineJoinStyle](#enum-linejoinstyle)|是|-|要比较的另一个LineJoinStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ListItemAlign <: Equatable\<ListItemAlign>

```cangjie
extend ListItemAlign <: Equatable<ListItemAlign>
```

**功能：** 为ListItemAlign扩展Equatable\<ListItemAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ListItemAlign](#enum-listitemalign)

**扩展接口：**

- Equatable\<[ListItemAlign](#enum-listitemalign)>

### operator func ==(ListItemAlign)

```cangjie
public operator func ==(other: ListItemAlign): Bool
```

**功能：** 判断两个ListItemAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ListItemAlign](#enum-listitemalign)|是|-|要比较的另一个ListItemAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ListItemAlign)

```cangjie
public operator func !=(other: ListItemAlign): Bool
```

**功能：** 判断两个ListItemAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ListItemAlign](#enum-listitemalign)|是|-|要比较的另一个ListItemAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend MenuAlignType <: Equatable\<MenuAlignType>

```cangjie
extend MenuAlignType <: Equatable<MenuAlignType>
```

**功能：** 为MenuAlignType扩展Equatable\<MenuAlignType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [MenuAlignType](#enum-menualigntype)

**扩展接口：**

- Equatable\<[MenuAlignType](#enum-menualigntype)>

### operator func ==(MenuAlignType)

```cangjie
public operator func ==(other: MenuAlignType): Bool
```

**功能：** 判断两个MenuAlignType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MenuAlignType](#enum-menualigntype)|是|-|要比较的另一个MenuAlignType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(MenuAlignType)

```cangjie
public operator func !=(other: MenuAlignType): Bool
```

**功能：** 判断两个MenuAlignType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MenuAlignType](#enum-menualigntype)|是|-|要比较的另一个MenuAlignType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend MenuPolicy <: Equatable\<MenuPolicy>

```cangjie
extend MenuPolicy <: Equatable<MenuPolicy>
```

**功能：** 为MenuPolicy扩展Equatable\<MenuPolicy>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [MenuPolicy](#enum-menupolicy)

**扩展接口：**

- Equatable\<[MenuPolicy](#enum-menupolicy)>

### operator func ==(MenuPolicy)

```cangjie
public operator func ==(other: MenuPolicy): Bool
```

**功能：** 判断两个MenuPolicy枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MenuPolicy](#enum-menupolicy)|是|-|要比较的另一个MenuPolicy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(MenuPolicy)

```cangjie
public operator func !=(other: MenuPolicy): Bool
```

**功能：** 判断两个MenuPolicy枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MenuPolicy](#enum-menupolicy)|是|-|要比较的另一个MenuPolicy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend MixedMode <: Equatable\<MixedMode>

```cangjie
extend MixedMode <: Equatable<MixedMode>
```

**功能：** 为MixedMode扩展Equatable\<MixedMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [MixedMode](#enum-mixedmode)

**扩展接口：**

- Equatable\<[MixedMode](#enum-mixedmode)>

### operator func ==(MixedMode)

```cangjie
public operator func ==(other: MixedMode): Bool
```

**功能：** 判断两个MixedMode枚举是否相等。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MixedMode](#enum-mixedmode)|是|-|要比较的另一个MixedMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(MixedMode)

```cangjie
public operator func !=(other: MixedMode): Bool
```

**功能：** 判断两个MixedMode枚举是否不相等。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MixedMode](#enum-mixedmode)|是|-|要比较的另一个MixedMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ModalTransition <: Equatable\<ModalTransition>

```cangjie
extend ModalTransition <: Equatable<ModalTransition>
```

**功能：** 为ModalTransition扩展Equatable\<ModalTransition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ModalTransition](#enum-modaltransition)

**扩展接口：**

- Equatable\<[ModalTransition](#enum-modaltransition)>

### operator func ==(ModalTransition)

```cangjie
public operator func ==(other: ModalTransition): Bool
```

**功能：** 判断两个枚举值是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ModalTransition](#enum-modaltransition)|是|-|要比较的另一个ModalTransition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ModalTransition)

```cangjie
public operator func !=(other: ModalTransition): Bool
```

**功能：** 判断两个枚举值是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ModalTransition](#enum-modaltransition)|是|-|要比较的另一个ModalTransition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ModifierKey <: Equatable\<ModifierKey>

```cangjie
extend ModifierKey <: Equatable<ModifierKey>
```

**功能：** 为ModifierKey扩展Equatable\<ModifierKey>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ModifierKey](#enum-modifierkey)

**扩展接口：**

- Equatable\<[ModifierKey](#enum-modifierkey)>

### operator func ==(ModifierKey)

```cangjie
public operator func ==(other: ModifierKey): Bool
```

**功能：** 判断两个ModifierKey枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ModifierKey](#enum-modifierkey)|是|-|要比较的另一个ModifierKey枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ModifierKey)

```cangjie
public operator func !=(other: ModifierKey): Bool
```

**功能：** 判断两个ModifierKey枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ModifierKey](#enum-modifierkey)|是|-|要比较的另一个ModifierKey枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend MouseAction <: Equatable\<MouseAction>

```cangjie
extend MouseAction <: Equatable<MouseAction>
```

**功能：** 为MouseAction扩展Equatable\<MouseAction>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [MouseAction](#enum-mouseaction)

**扩展接口：**

- Equatable\<[MouseAction](#enum-mouseaction)>

### operator func ==(MouseAction)

```cangjie
public operator func ==(other: MouseAction): Bool
```

**功能：** 判断两个MouseAction枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MouseAction](#enum-mouseaction)|是|-|要比较的另一个MouseAction枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(MouseAction)

```cangjie
public operator func !=(other: MouseAction): Bool
```

**功能：** 判断两个MouseAction枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MouseAction](#enum-mouseaction)|是|-|要比较的另一个MouseAction枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend MouseButton <: Equatable\<MouseButton>

```cangjie
extend MouseButton <: Equatable<MouseButton>
```

**功能：** 为MouseButton扩展Equatable\<MouseButton>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [MouseButton](#enum-mousebutton)

**扩展接口：**

- Equatable\<[MouseButton](#enum-mousebutton)>

### operator func ==(MouseButton)

```cangjie
public operator func ==(other: MouseButton): Bool
```

**功能：** 判断两个MouseButton枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MouseButton](#enum-mousebutton)|是|-|要比较的另一个MouseButton枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(MouseButton)

```cangjie
public operator func !=(other: MouseButton): Bool
```

**功能：** 判断两个MouseButton枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[MouseButton](#enum-mousebutton)|是|-|要比较的另一个MouseButton枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend NavigationType <: Equatable\<NavigationType>

```cangjie
extend NavigationType <: Equatable<NavigationType>
```

**功能：** 为NavigationType扩展Equatable\<NavigationType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [NavigationType](#enum-navigationtype)

**扩展接口：**

- Equatable\<[NavigationType](#enum-navigationtype)>

### operator func ==(NavigationType)

```cangjie
public operator func ==(other: NavigationType): Bool
```

**功能：** 判断两个NavigationType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[NavigationType](#enum-navigationtype)|是|-|要比较的另一个NavigationType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(NavigationType)

```cangjie
public operator func !=(other: NavigationType): Bool
```

**功能：** 判断两个NavigationType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[NavigationType](#enum-navigationtype)|是|-|要比较的另一个NavigationType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend NestedScrollMode <: Equatable\<NestedScrollMode>

```cangjie
extend NestedScrollMode <: Equatable<NestedScrollMode>
```

**功能：** 为NestedScrollMode扩展Equatable\<NestedScrollMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [NestedScrollMode](#enum-nestedscrollmode)

**扩展接口：**

- Equatable\<[NestedScrollMode](#enum-nestedscrollmode)>

### operator func ==(NestedScrollMode)

```cangjie
public operator func ==(other: NestedScrollMode): Bool
```

**功能：** 判断两个NestedScrollMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[NestedScrollMode](#enum-nestedscrollmode)|是|-|要比较的另一个NestedScrollMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(NestedScrollMode)

```cangjie
public operator func !=(other: NestedScrollMode): Bool
```

**功能：** 判断两个NestedScrollMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[NestedScrollMode](#enum-nestedscrollmode)|是|-|要比较的另一个NestedScrollMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend OptionWidthMode <: Equatable\<OptionWidthMode>

```cangjie
extend OptionWidthMode <: Equatable<OptionWidthMode>
```

**功能：** 为OptionWidthMode扩展Equatable\<OptionWidthMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [OptionWidthMode](#enum-optionwidthmode)

**扩展接口：**

- Equatable\<[OptionWidthMode](#enum-optionwidthmode)>

### operator func ==(OptionWidthMode)

```cangjie
public operator func ==(other: OptionWidthMode): Bool
```

**功能：** 判断两个OptionWidthMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[OptionWidthMode](#enum-optionwidthmode)|是|-|要比较的另一个OptionWidthMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(OptionWidthMode)

```cangjie
public operator func !=(other: OptionWidthMode): Bool
```

**功能：** 判断两个OptionWidthMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[OptionWidthMode](#enum-optionwidthmode)|是|-|要比较的另一个OptionWidthMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend PanDirection <: Equatable\<PanDirection>

```cangjie
extend PanDirection <: Equatable<PanDirection>
```

**功能：** 为PanDirection扩展Equatable\<PanDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [PanDirection](#enum-pandirection)

**扩展接口：**

- Equatable\<[PanDirection](#enum-pandirection)>

### operator func ==(PanDirection)

```cangjie
public operator func ==(other: PanDirection): Bool
```

**功能：** 判断两个PanDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PanDirection](#enum-pandirection)|是|-|要比较的另一个PanDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(PanDirection)

```cangjie
public operator func !=(other: PanDirection): Bool
```

**功能：** 判断两个PanDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PanDirection](#enum-pandirection)|是|-|要比较的另一个PanDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Placement <: Equatable\<Placement>

```cangjie
extend Placement <: Equatable<Placement>
```

**功能：** 为Placement扩展Equatable\<Placement>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Placement](#enum-placement)

**扩展接口：**

- Equatable\<[Placement](#enum-placement)>

### operator func ==(Placement)

```cangjie
public operator func ==(other: Placement): Bool
```

**功能：** 判断两个Placement枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Placement](#enum-placement)|是|-|要比较的另一个Placement枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Placement)

```cangjie
public operator func !=(other: Placement): Bool
```

**功能：** 判断两个Placement枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Placement](#enum-placement)|是|-|要比较的另一个Placement枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend PlaybackSpeed <: Equatable\<PlaybackSpeed>

```cangjie
extend PlaybackSpeed <: Equatable<PlaybackSpeed>
```

**功能：** 为PlaybackSpeed扩展Equatable\<PlaybackSpeed>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [PlaybackSpeed](#enum-playbackspeed)

**扩展接口：**

- Equatable\<[PlaybackSpeed](#enum-playbackspeed)>

### operator func ==(PlaybackSpeed)

```cangjie
public operator func ==(other: PlaybackSpeed): Bool
```

**功能：** 判断两个PlaybackSpeed枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlaybackSpeed](#enum-playbackspeed)|是|-|要比较的另一个PlaybackSpeed枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(PlaybackSpeed)

```cangjie
public operator func !=(other: PlaybackSpeed): Bool
```

**功能：** 判断两个PlaybackSpeed枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlaybackSpeed](#enum-playbackspeed)|是|-|要比较的另一个PlaybackSpeed枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend PlayMode <: Equatable\<PlayMode>

```cangjie
extend PlayMode <: Equatable<PlayMode>
```

**功能：** 为PlayMode扩展Equatable\<PlayMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [PlayMode](#enum-playmode)

**扩展接口：**

- Equatable\<[PlayMode](#enum-playmode)>

### operator func ==(PlayMode)

```cangjie
public operator func ==(other: PlayMode): Bool
```

**功能：** 判断两个PlayMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlayMode](#enum-playmode)|是|-|要比较的另一个PlayMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(PlayMode)

```cangjie
public operator func !=(other: PlayMode): Bool
```

**功能：** 判断两个PlayMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[PlayMode](#enum-playmode)|是|-|要比较的另一个PlayMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ProgressType <: Equatable\<ProgressType>

```cangjie
extend ProgressType <: Equatable<ProgressType>
```

**功能：** 为ProgressType扩展Equatable\<ProgressType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ProgressType](#enum-progresstype)

**扩展接口：**

- Equatable\<[ProgressType](#enum-progresstype)>

### operator func ==(ProgressType)

```cangjie
public operator func ==(other: ProgressType): Bool
```

**功能：** 判断两个ProgressType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ProgressType](#enum-progresstype)|是|-|要比较的另一个ProgressType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ProgressType)

```cangjie
public operator func !=(other: ProgressType): Bool
```

**功能：** 判断两个ProgressType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ProgressType](#enum-progresstype)|是|-|要比较的另一个ProgressType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend RefreshStatus <: Equatable\<RefreshStatus>

```cangjie
extend RefreshStatus <: Equatable<RefreshStatus>
```

**功能：** 为RefreshStatus扩展Equatable\<RefreshStatus>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [RefreshStatus](#enum-refreshstatus)

**扩展接口：**

- Equatable\<[RefreshStatus](#enum-refreshstatus)>

### operator func ==(RefreshStatus)

```cangjie
public operator func ==(other: RefreshStatus): Bool
```

**功能：** 判断两个RefreshStatus枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RefreshStatus](#enum-refreshstatus)|是|-|要比较的另一个RefreshStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(RefreshStatus)

```cangjie
public operator func !=(other: RefreshStatus): Bool
```

**功能：** 判断两个RefreshStatus枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RefreshStatus](#enum-refreshstatus)|是|-|要比较的另一个RefreshStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend RenderFit <: Equatable\<RenderFit>

```cangjie
extend RenderFit <: Equatable<RenderFit>
```

**功能：** 为RenderFit扩展Equatable\<RenderFit>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [RenderFit](#enum-renderfit)

**扩展接口：**

- Equatable\<[RenderFit](#enum-renderfit)>

### operator func ==(RenderFit)

```cangjie
public operator func ==(other: RenderFit): Bool
```

**功能：** 判断两个RenderFit枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RenderFit](#enum-renderfit)|是|-|要比较的另一个RenderFit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(RenderFit)

```cangjie
public operator func !=(other: RenderFit): Bool
```

**功能：** 判断两个RenderFit枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RenderFit](#enum-renderfit)|是|-|要比较的另一个RenderFit枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Repetition <: Equatable\<Repetition>

```cangjie
extend Repetition <: Equatable<Repetition>
```

**功能：** 为Repetition扩展Equatable\<Repetition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Repetition](#enum-repetition)

**扩展接口：**

- Equatable\<[Repetition](#enum-repetition)>

### operator func ==(Repetition)

```cangjie
public operator func ==(other: Repetition): Bool
```

**功能：** 判断两个Repetition枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Repetition](#enum-repetition)|是|-|要比较的另一个Repetition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Repetition)

```cangjie
public operator func !=(other: Repetition): Bool
```

**功能：** 判断两个Repetition枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Repetition](#enum-repetition)|是|-|要比较的另一个Repetition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ResponseType <: Equatable\<ResponseType>

```cangjie
extend ResponseType <: Equatable<ResponseType>
```

**功能：** 为ResponseType扩展Equatable\<ResponseType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ResponseType](#enum-responsetype)

**扩展接口：**

- Equatable\<[ResponseType](#enum-responsetype)>

### operator func ==(ResponseType)

```cangjie
public operator func ==(other: ResponseType): Bool
```

**功能：** 判断两个ResponseType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ResponseType](#enum-responsetype)|是|-|要比较的另一个ResponseType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ResponseType)

```cangjie
public operator func !=(other: ResponseType): Bool
```

**功能：** 判断两个ResponseType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ResponseType](#enum-responsetype)|是|-|要比较的另一个ResponseType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend RichEditorDeleteDirection <: Equatable\<RichEditorDeleteDirection>

```cangjie
extend RichEditorDeleteDirection <: Equatable<RichEditorDeleteDirection>
```

**功能：** 为RichEditorDeleteDirection扩展Equatable\<RichEditorDeleteDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [RichEditorDeleteDirection](#enum-richeditordeletedirection)

**扩展接口：**

- Equatable\<[RichEditorDeleteDirection](#enum-richeditordeletedirection)>

### operator func ==(RichEditorDeleteDirection)

```cangjie
public operator func ==(other: RichEditorDeleteDirection): Bool
```

**功能：** 判断两个RichEditorDeleteDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RichEditorDeleteDirection](#enum-richeditordeletedirection)|是|-|要比较的另一个RichEditorDeleteDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(RichEditorDeleteDirection)

```cangjie
public operator func !=(other: RichEditorDeleteDirection): Bool
```

**功能：** 判断两个RichEditorDeleteDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RichEditorDeleteDirection](#enum-richeditordeletedirection)|是|-|要比较的另一个RichEditorDeleteDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend RichEditorSpanType <: Equatable\<RichEditorSpanType>

```cangjie
extend RichEditorSpanType <: Equatable<RichEditorSpanType>
```

**功能：** 为RichEditorSpanType扩展Equatable\<RichEditorSpanType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [RichEditorSpanType](#enum-richeditorspantype)

**扩展接口：**

- Equatable\<[RichEditorSpanType](#enum-richeditorspantype)>

### operator func ==(RichEditorSpanType)

```cangjie
public operator func ==(other: RichEditorSpanType): Bool
```

**功能：** 判断两个RichEditorSpanType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RichEditorSpanType](#enum-richeditorspantype)|是|-|要比较的另一个RichEditorSpanType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(RichEditorSpanType)

```cangjie
public operator func !=(other: RichEditorSpanType): Bool
```

**功能：** 判断两个RichEditorSpanType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[RichEditorSpanType](#enum-richeditorspantype)|是|-|要比较的另一个RichEditorSpanType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SafeAreaEdge <: Equatable\<SafeAreaEdge>

```cangjie
extend SafeAreaEdge <: Equatable<SafeAreaEdge>
```

**功能：** 为SafeAreaEdge扩展Equatable\<SafeAreaEdge>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SafeAreaEdge](#enum-safeareaedge)

**扩展接口：**

- Equatable\<[SafeAreaEdge](#enum-safeareaedge)>

### operator func ==(SafeAreaEdge)

```cangjie
public operator func ==(other: SafeAreaEdge): Bool
```

**功能：** 判断两个SafeAreaEdge枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SafeAreaEdge](#enum-safeareaedge)|是|-|要比较的另一个SafeAreaEdge枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SafeAreaEdge)

```cangjie
public operator func !=(other: SafeAreaEdge): Bool
```

**功能：** 判断两个SafeAreaEdge枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SafeAreaEdge](#enum-safeareaedge)|是|-|要比较的另一个SafeAreaEdge枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SafeAreaType <: Equatable\<SafeAreaType>

```cangjie
extend SafeAreaType <: Equatable<SafeAreaType>
```

**功能：** 为SafeAreaType扩展Equatable\<SafeAreaType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SafeAreaType](#enum-safeareatype)

**扩展接口：**

- Equatable\<[SafeAreaType](#enum-safeareatype)>

### operator func ==(SafeAreaType)

```cangjie
public operator func ==(other: SafeAreaType): Bool
```

**功能：** 判断两个SafeAreaType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SafeAreaType](#enum-safeareatype)|是|-|要比较的另一个SafeAreaType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SafeAreaType)

```cangjie
public operator func !=(other: SafeAreaType): Bool
```

**功能：** 判断两个SafeAreaType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SafeAreaType](#enum-safeareatype)|是|-|要比较的另一个SafeAreaType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ScrollBarDirection <: Equatable\<ScrollBarDirection>

```cangjie
extend ScrollBarDirection <: Equatable<ScrollBarDirection>
```

**功能：** 为ScrollBarDirection扩展Equatable\<ScrollBarDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ScrollBarDirection](#enum-scrollbardirection)

**扩展接口：**

- Equatable\<[ScrollBarDirection](#enum-scrollbardirection)>

### operator func ==(ScrollBarDirection)

```cangjie
public operator func ==(other: ScrollBarDirection): Bool
```

**功能：** 判断两个ScrollBarDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollBarDirection](#enum-scrollbardirection)|是|-|要比较的另一个ScrollBarDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ScrollBarDirection)

```cangjie
public operator func !=(other: ScrollBarDirection): Bool
```

**功能：** 判断两个ScrollBarDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollBarDirection](#enum-scrollbardirection)|是|-|要比较的另一个ScrollBarDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ScrollDirection <: Equatable\<ScrollDirection>

```cangjie
extend ScrollDirection <: Equatable<ScrollDirection>
```

**功能：** 为ScrollDirection扩展Equatable\<ScrollDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ScrollDirection](#enum-scrolldirection)

**扩展接口：**

- Equatable\<[ScrollDirection](#enum-scrolldirection)>

### operator func ==(ScrollDirection)

```cangjie
public operator func ==(other: ScrollDirection): Bool
```

**功能：** 判断两个ScrollDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollDirection](#enum-scrolldirection)|是|-|要比较的另一个ScrollDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ScrollDirection)

```cangjie
public operator func !=(other: ScrollDirection): Bool
```

**功能：** 判断两个ScrollDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollDirection](#enum-scrolldirection)|是|-|要比较的另一个ScrollDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ScrollSizeMode <: Equatable\<ScrollSizeMode>

```cangjie
extend ScrollSizeMode <: Equatable<ScrollSizeMode>
```

**功能：** 为ScrollSizeMode扩展Equatable\<ScrollSizeMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ScrollSizeMode](#enum-scrollsizemode)

**扩展接口：**

- Equatable\<[ScrollSizeMode](#enum-scrollsizemode)>

### operator func ==(ScrollSizeMode)

```cangjie
public operator func ==(other: ScrollSizeMode): Bool
```

**功能：** 判断两个ScrollSizeMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollSizeMode](#enum-scrollsizemode)|是|-|要比较的另一个ScrollSizeMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ScrollSizeMode)

```cangjie
public operator func !=(other: ScrollSizeMode): Bool
```

**功能：** 判断两个ScrollSizeMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollSizeMode](#enum-scrollsizemode)|是|-|要比较的另一个ScrollSizeMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ScrollSource <: Equatable\<ScrollSource>

```cangjie
extend ScrollSource <: Equatable<ScrollSource>
```

**功能：** 为ScrollSource扩展Equatable\<ScrollSource>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ScrollSource](#enum-scrollsource)

**扩展接口：**

- Equatable\<[ScrollSource](#enum-scrollsource)>

### operator func ==(ScrollSource)

```cangjie
public operator func ==(other: ScrollSource): Bool
```

**功能：** 判断两个ScrollSource枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollSource](#enum-scrollsource)|是|-|要比较的另一个ScrollSource枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ScrollSource)

```cangjie
public operator func !=(other: ScrollSource): Bool
```

**功能：** 判断两个ScrollSource枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollSource](#enum-scrollsource)|是|-|要比较的另一个ScrollSource枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ScrollState <: Equatable\<ScrollState>

```cangjie
extend ScrollState <: Equatable<ScrollState>
```

**功能：** 为ScrollState扩展Equatable\<ScrollState>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ScrollState](#enum-scrollstate)

**扩展接口：**

- Equatable\<[ScrollState](#enum-scrollstate)>

### operator func ==(ScrollState)

```cangjie
public operator func ==(other: ScrollState): Bool
```

**功能：** 判断两个ScrollState枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollState](#enum-scrollstate)|是|-|要比较的另一个ScrollState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ScrollState)

```cangjie
public operator func !=(other: ScrollState): Bool
```

**功能：** 判断两个ScrollState枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ScrollState](#enum-scrollstate)|是|-|要比较的另一个ScrollState枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SeekMode <: Equatable\<SeekMode>

```cangjie
extend SeekMode <: Equatable<SeekMode>
```

**功能：** 为SeekMode扩展Equatable\<SeekMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SeekMode](#enum-seekmode)

**扩展接口：**

- Equatable\<[SeekMode](#enum-seekmode)>

### operator func ==(SeekMode)

```cangjie
public operator func ==(other: SeekMode): Bool
```

**功能：** 判断两个SeekMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|是|-|要比较的另一个SeekMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SeekMode)

```cangjie
public operator func !=(other: SeekMode): Bool
```

**功能：** 判断两个SeekMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SeekMode](#enum-seekmode)|是|-|要比较的另一个SeekMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SelectStatus <: Equatable\<SelectStatus>

```cangjie
extend SelectStatus <: Equatable<SelectStatus>
```

**功能：** 为SelectStatus扩展Equatable\<SelectStatus>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SelectStatus](#enum-selectstatus)

**扩展接口：**

- Equatable\<[SelectStatus](#enum-selectstatus)>

### operator func ==(SelectStatus)

```cangjie
public operator func ==(other: SelectStatus): Bool
```

**功能：** 判断两个SelectStatus枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SelectStatus](#enum-selectstatus)|是|-|要比较的另一个SelectStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SelectStatus)

```cangjie
public operator func !=(other: SelectStatus): Bool
```

**功能：** 判断两个SelectStatus枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SelectStatus](#enum-selectstatus)|是|-|要比较的另一个SelectStatus枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ShadowStyle <: Equatable\<ShadowStyle>

```cangjie
extend ShadowStyle <: Equatable<ShadowStyle>
```

**功能：** 为ShadowStyle扩展Equatable\<ShadowStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ShadowStyle](#enum-shadowstyle)

**扩展接口：**

- Equatable\<[ShadowStyle](#enum-shadowstyle)>

### operator func ==(ShadowStyle)

```cangjie
public operator func ==(other: ShadowStyle): Bool
```

**功能：** 判断两个ShadowStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ShadowStyle](#enum-shadowstyle)|是|-|要比较的另一个ShadowStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ShadowStyle)

```cangjie
public operator func !=(other: ShadowStyle): Bool
```

**功能：** 判断两个ShadowStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ShadowStyle](#enum-shadowstyle)|是|-|要比较的另一个ShadowStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ShadowType <: Equatable\<ShadowType>

```cangjie
extend ShadowType <: Equatable<ShadowType>
```

**功能：** 为ShadowType扩展Equatable\<ShadowType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ShadowType](#enum-shadowtype)

**扩展接口：**

- Equatable\<[ShadowType](#enum-shadowtype)>

### operator func ==(ShadowType)

```cangjie
public operator func ==(other: ShadowType): Bool
```

**功能：** 判断两个ShadowType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ShadowType](#enum-shadowtype)|是|-|要比较的另一个ShadowType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ShadowType)

```cangjie
public operator func !=(other: ShadowType): Bool
```

**功能：** 判断两个ShadowType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ShadowType](#enum-shadowtype)|是|-|要比较的另一个ShadowType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SharedTransitionEffectType <: Equatable\<SharedTransitionEffectType>

```cangjie
extend SharedTransitionEffectType <: Equatable<SharedTransitionEffectType>
```

**功能：** 为SharedTransitionEffectType扩展Equatable\<SharedTransitionEffectType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SharedTransitionEffectType](#enum-sharedtransitioneffecttype)

**扩展接口：**

- Equatable\<[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)>

### operator func ==(SharedTransitionEffectType)

```cangjie
public operator func ==(other: SharedTransitionEffectType): Bool
```

**功能：** 判断两个SharedTransitionEffectType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)|是|-|要比较的另一个SharedTransitionEffectType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SharedTransitionEffectType)

```cangjie
public operator func !=(other: SharedTransitionEffectType): Bool
```

**功能：** 判断两个SharedTransitionEffectType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SharedTransitionEffectType](#enum-sharedtransitioneffecttype)|是|-|要比较的另一个SharedTransitionEffectType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SheetMode <: Equatable\<SheetMode>

```cangjie
extend SheetMode <: Equatable<SheetMode>
```

**功能：** 为SheetMode扩展Equatable\<SheetMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SheetMode](#enum-sheetmode)

**扩展接口：**

- Equatable\<[SheetMode](#enum-sheetmode)>

### operator func ==(SheetMode)

```cangjie
public operator func ==(other: SheetMode): Bool
```

**功能：** 判断两个SheetMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetMode](#enum-sheetmode)|是|-|要比较的另一个SheetMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SheetMode)

```cangjie
public operator func !=(other: SheetMode): Bool
```

**功能：** 判断两个SheetMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetMode](#enum-sheetmode)|是|-|要比较的另一个SheetMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SheetSize <: Equatable\<SheetSize>

```cangjie
extend SheetSize <: Equatable<SheetSize>
```

**功能：** 为SheetSize扩展Equatable\<SheetSize>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SheetSize](#enum-sheetsize)

**扩展接口：**

- Equatable\<[SheetSize](#enum-sheetsize)>

### operator func ==(SheetSize)

```cangjie
public operator func ==(other: SheetSize): Bool
```

**功能：** 判断两个枚举值是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetSize](#enum-sheetsize)|是|-|要比较的另一个SheetSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SheetSize)

```cangjie
public operator func !=(other: SheetSize): Bool
```

**功能：** 判断两个枚举值是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetSize](#enum-sheetsize)|是|-|要比较的另一个SheetSize枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SheetType <: Equatable\<SheetType>

```cangjie
extend SheetType <: Equatable<SheetType>
```

**功能：** 为SheetType扩展Equatable\<SheetType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SheetType](#enum-sheettype)

**扩展接口：**

- Equatable\<[SheetType](#enum-sheettype)>

### operator func ==(SheetType)

```cangjie
public operator func ==(other: SheetType): Bool
```

**功能：** 判断两个枚举值是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetType](#enum-sheettype)|是|-|要比较的另一个SheetType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SheetType)

```cangjie
public operator func !=(other: SheetType): Bool
```

**功能：** 判断两个枚举值是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SheetType](#enum-sheettype)|是|-|要比较的另一个SheetType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SideBarContainerType <: Equatable\<SideBarContainerType>

```cangjie
extend SideBarContainerType <: Equatable<SideBarContainerType>
```

**功能：** 为SideBarContainerType扩展Equatable\<SideBarContainerType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SideBarContainerType](#enum-sidebarcontainertype)

**扩展接口：**

- Equatable\<[SideBarContainerType](#enum-sidebarcontainertype)>

### operator func ==(SideBarContainerType)

```cangjie
public operator func ==(other: SideBarContainerType): Bool
```

**功能：** 判断两个SideBarContainerType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SideBarContainerType](#enum-sidebarcontainertype)|是|-|要比较的另一个SideBarContainerType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SideBarContainerType)

```cangjie
public operator func !=(other: SideBarContainerType): Bool
```

**功能：** 判断两个SideBarContainerType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SideBarContainerType](#enum-sidebarcontainertype)|是|-|要比较的另一个SideBarContainerType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SideBarPosition <: Equatable\<SideBarPosition>

```cangjie
extend SideBarPosition <: Equatable<SideBarPosition>
```

**功能：** 为SideBarPosition扩展Equatable\<SideBarPosition>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SideBarPosition](#enum-sidebarposition)

**扩展接口：**

- Equatable\<[SideBarPosition](#enum-sidebarposition)>

### operator func ==(SideBarPosition)

```cangjie
public operator func ==(other: SideBarPosition): Bool
```

**功能：** 判断两个SideBarPosition枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SideBarPosition](#enum-sidebarposition)|是|-|要比较的另一个SideBarPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SideBarPosition)

```cangjie
public operator func !=(other: SideBarPosition): Bool
```

**功能：** 判断两个SideBarPosition枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SideBarPosition](#enum-sidebarposition)|是|-|要比较的另一个SideBarPosition枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SliderChangeMode <: Equatable\<SliderChangeMode>

```cangjie
extend SliderChangeMode <: Equatable<SliderChangeMode>
```

**功能：** 为SliderChangeMode扩展Equatable\<SliderChangeMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SliderChangeMode](#enum-sliderchangemode)

**扩展接口：**

- Equatable\<[SliderChangeMode](#enum-sliderchangemode)>

### operator func ==(SliderChangeMode)

```cangjie
public operator func ==(other: SliderChangeMode): Bool
```

**功能：** 判断两个SliderChangeMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SliderChangeMode](#enum-sliderchangemode)|是|-|要比较的另一个SliderChangeMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SliderChangeMode)

```cangjie
public operator func !=(other: SliderChangeMode): Bool
```

**功能：** 判断两个SliderChangeMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SliderChangeMode](#enum-sliderchangemode)|是|-|要比较的另一个SliderChangeMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SliderStyle <: Equatable\<SliderStyle>

```cangjie
extend SliderStyle <: Equatable<SliderStyle>
```

**功能：** 为SliderStyle扩展Equatable\<SliderStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SliderStyle](#enum-sliderstyle)

**扩展接口：**

- Equatable\<[SliderStyle](#enum-sliderstyle)>

### operator func ==(SliderStyle)

```cangjie
public operator func ==(other: SliderStyle): Bool
```

**功能：** 判断两个SliderStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SliderStyle](#enum-sliderstyle)|是|-|要比较的另一个SliderStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SliderStyle)

```cangjie
public operator func !=(other: SliderStyle): Bool
```

**功能：** 判断两个SliderStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SliderStyle](#enum-sliderstyle)|是|-|要比较的另一个SliderStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SourceTool <: Equatable\<SourceTool>

```cangjie
extend SourceTool <: Equatable<SourceTool>
```

**功能：** 为SourceTool扩展Equatable\<SourceTool>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SourceTool](#enum-sourcetool)

**扩展接口：**

- Equatable\<[SourceTool](#enum-sourcetool)>

### operator func ==(SourceTool)

```cangjie
public operator func ==(other: SourceTool): Bool
```

**功能：** 判断两个SourceTool枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SourceTool](#enum-sourcetool)|是|-|要比较的另一个SourceTool枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SourceTool)

```cangjie
public operator func !=(other: SourceTool): Bool
```

**功能：** 判断两个SourceTool枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SourceTool](#enum-sourcetool)|是|-|要比较的另一个SourceTool枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SourceType <: Equatable\<SourceType>

```cangjie
extend SourceType <: Equatable<SourceType>
```

**功能：** 为SourceType扩展Equatable\<SourceType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SourceType](#enum-sourcetype)

**扩展接口：**

- Equatable\<[SourceType](#enum-sourcetype)>

### operator func ==(SourceType)

```cangjie
public operator func ==(other: SourceType): Bool
```

**功能：** 判断两个SourceType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SourceType](#enum-sourcetype)|是|-|要比较的另一个SourceType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SourceType)

```cangjie
public operator func !=(other: SourceType): Bool
```

**功能：** 判断两个SourceType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SourceType](#enum-sourcetype)|是|-|要比较的另一个SourceType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend StickyStyle <: Equatable\<StickyStyle>

```cangjie
extend StickyStyle <: Equatable<StickyStyle>
```

**功能：** 为StickyStyle扩展Equatable\<StickyStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [StickyStyle](#enum-stickystyle)

**扩展接口：**

- Equatable\<[StickyStyle](#enum-stickystyle)>

### operator func ==(StickyStyle)

```cangjie
public operator func ==(other: StickyStyle): Bool
```

**功能：** 判断两个StickyStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[StickyStyle](#enum-stickystyle)|是|-|要比较的另一个StickyStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(StickyStyle)

```cangjie
public operator func !=(other: StickyStyle): Bool
```

**功能：** 判断两个StickyStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[StickyStyle](#enum-stickystyle)|是|-|要比较的另一个StickyStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend String <: ResourceStr

```cangjie
extend String <: ResourceStr
```

**功能：** 为String扩展ResourceStr接口。

**被扩展类型：**

- String

**扩展接口：**

- [ResourceStr](#interface-resourcestr)

## extend SwipeDirection <: Equatable\<SwipeDirection>

```cangjie
extend SwipeDirection <: Equatable<SwipeDirection>
```

**功能：** 为SwipeDirection扩展Equatable\<SwipeDirection>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SwipeDirection](#enum-swipedirection)

**扩展接口：**

- Equatable\<[SwipeDirection](#enum-swipedirection)>

### operator func ==(SwipeDirection)

```cangjie
public operator func ==(other: SwipeDirection): Bool
```

**功能：** 判断两个SwipeDirection枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwipeDirection](#enum-swipedirection)|是|-|要比较的另一个SwipeDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SwipeDirection)

```cangjie
public operator func !=(other: SwipeDirection): Bool
```

**功能：** 判断两个SwipeDirection枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwipeDirection](#enum-swipedirection)|是|-|要比较的另一个SwipeDirection枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SwipeEdgeEffect <: Equatable\<SwipeEdgeEffect>

```cangjie
extend SwipeEdgeEffect <: Equatable<SwipeEdgeEffect>
```

**功能：** 为SwipeEdgeEffect扩展Equatable\<SwipeEdgeEffect>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SwipeEdgeEffect](#enum-swipeedgeeffect)

**扩展接口：**

- Equatable\<[SwipeEdgeEffect](#enum-swipeedgeeffect)>

### operator func ==(SwipeEdgeEffect)

```cangjie
public operator func ==(other: SwipeEdgeEffect): Bool
```

**功能：** 判断两个SwipeEdgeEffect枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwipeEdgeEffect](#enum-swipeedgeeffect)|是|-|要比较的另一个SwipeEdgeEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SwipeEdgeEffect)

```cangjie
public operator func !=(other: SwipeEdgeEffect): Bool
```

**功能：** 判断两个SwipeEdgeEffect枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwipeEdgeEffect](#enum-swipeedgeeffect)|是|-|要比较的另一个SwipeEdgeEffect枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend SwiperDisplayMode <: Equatable\<SwiperDisplayMode>

```cangjie
extend SwiperDisplayMode <: Equatable<SwiperDisplayMode>
```

**功能：** 为SwiperDisplayMode扩展Equatable\<SwiperDisplayMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [SwiperDisplayMode](#enum-swiperdisplaymode)

**扩展接口：**

- Equatable\<[SwiperDisplayMode](#enum-swiperdisplaymode)>

### operator func ==(SwiperDisplayMode)

```cangjie
public operator func ==(other: SwiperDisplayMode): Bool
```

**功能：** 判断两个SwiperDisplayMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwiperDisplayMode](#enum-swiperdisplaymode)|是|-|要比较的另一个SwiperDisplayMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(SwiperDisplayMode)

```cangjie
public operator func !=(other: SwiperDisplayMode): Bool
```

**功能：** 判断两个SwiperDisplayMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[SwiperDisplayMode](#enum-swiperdisplaymode)|是|-|要比较的另一个SwiperDisplayMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextAlign <: Equatable\<TextAlign>

```cangjie
extend TextAlign <: Equatable<TextAlign>
```

**功能：** 为TextAlign扩展Equatable\<TextAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextAlign](#enum-textalign)

**扩展接口：**

- Equatable\<[TextAlign](#enum-textalign)>

### operator func ==(TextAlign)

```cangjie
public operator func ==(other: TextAlign): Bool
```

**功能：** 判断两个TextAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextAlign](#enum-textalign)|是|-|要比较的另一个TextAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextAlign)

```cangjie
public operator func !=(other: TextAlign): Bool
```

**功能：** 判断两个TextAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextAlign](#enum-textalign)|是|-|要比较的另一个TextAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextAreaType <: Equatable\<TextAreaType>

```cangjie
extend TextAreaType <: Equatable<TextAreaType>
```

**功能：** 为TextAreaType扩展Equatable\<TextAreaType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextAreaType](#enum-textareatype)

**扩展接口：**

- Equatable\<[TextAreaType](#enum-textareatype)>

### operator func ==(TextAreaType)

```cangjie
public operator func ==(other: TextAreaType): Bool
```

**功能：** 判断两个TextAreaType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextAreaType](#enum-textareatype)|是|-|要比较的另一个TextAreaType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextAreaType)

```cangjie
public operator func !=(other: TextAreaType): Bool
```

**功能：** 判断两个TextAreaType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextAreaType](#enum-textareatype)|是|-|要比较的另一个TextAreaType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextCase <: Equatable\<TextCase>

```cangjie
extend TextCase <: Equatable<TextCase>
```

**功能：** 为TextCase扩展Equatable\<TextCase>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextCase](#enum-textcase)

**扩展接口：**

- Equatable\<[TextCase](#enum-textcase)>

### operator func ==(TextCase)

```cangjie
public operator func ==(other: TextCase): Bool
```

**功能：** 判断两个TextCase枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextCase](#enum-textcase)|是|-|要比较的另一个TextCase枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextCase)

```cangjie
public operator func !=(other: TextCase): Bool
```

**功能：** 判断两个TextCase枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextCase](#enum-textcase)|是|-|要比较的另一个TextCase枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextContentStyle <: Equatable\<TextContentStyle>

```cangjie
extend TextContentStyle <: Equatable<TextContentStyle>
```

**功能：** 为TextContentStyle扩展Equatable\<TextContentStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextContentStyle](#enum-textcontentstyle)

**扩展接口：**

- Equatable\<[TextContentStyle](#enum-textcontentstyle)>

### operator func ==(TextContentStyle)

```cangjie
public operator func ==(other: TextContentStyle): Bool
```

**功能：** 判断两个TextContentStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextContentStyle](#enum-textcontentstyle)|是|-|要比较的另一个TextContentStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextContentStyle)

```cangjie
public operator func !=(other: TextContentStyle): Bool
```

**功能：** 判断两个TextContentStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextContentStyle](#enum-textcontentstyle)|是|-|要比较的另一个TextContentStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextDecorationStyle <: Equatable\<TextDecorationStyle>

```cangjie
extend TextDecorationStyle <: Equatable<TextDecorationStyle>
```

**功能：** 为TextDecorationStyle扩展Equatable\<TextDecorationStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextDecorationStyle](#enum-textdecorationstyle)

**扩展接口：**

- Equatable\<[TextDecorationStyle](#enum-textdecorationstyle)>

### operator func ==(TextDecorationStyle)

```cangjie
public operator func ==(other: TextDecorationStyle): Bool
```

**功能：** 判断两个TextDecorationStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextDecorationStyle](#enum-textdecorationstyle)|是|-|要比较的另一个TextDecorationStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextDecorationStyle)

```cangjie
public operator func !=(other: TextDecorationStyle): Bool
```

**功能：** 判断两个TextDecorationStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextDecorationStyle](#enum-textdecorationstyle)|是|-|要比较的另一个TextDecorationStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextDecorationType <: Equatable\<TextDecorationType>

```cangjie
extend TextDecorationType <: Equatable<TextDecorationType>
```

**功能：** 为TextDecorationType扩展Equatable\<TextDecorationType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextDecorationType](#enum-textdecorationtype)

**扩展接口：**

- Equatable\<[TextDecorationType](#enum-textdecorationtype)>

### operator func ==(TextDecorationType)

```cangjie
public operator func ==(other: TextDecorationType): Bool
```

**功能：** 判断两个TextDecorationType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextDecorationType](#enum-textdecorationtype)|是|-|要比较的另一个TextDecorationType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextDecorationType)

```cangjie
public operator func !=(other: TextDecorationType): Bool
```

**功能：** 判断两个TextDecorationType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextDecorationType](#enum-textdecorationtype)|是|-|要比较的另一个TextDecorationType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextHeightAdaptivePolicy <: Equatable\<TextHeightAdaptivePolicy>

```cangjie
extend TextHeightAdaptivePolicy <: Equatable<TextHeightAdaptivePolicy>
```

**功能：** 为TextHeightAdaptivePolicy扩展Equatable\<TextHeightAdaptivePolicy>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)

**扩展接口：**

- Equatable\<[TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)>

### operator func ==(TextHeightAdaptivePolicy)

```cangjie
public operator func ==(other: TextHeightAdaptivePolicy): Bool
```

**功能：** 判断两个TextHeightAdaptivePolicy枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)|是|-|要比较的另一个TextHeightAdaptivePolicy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextHeightAdaptivePolicy)

```cangjie
public operator func !=(other: TextHeightAdaptivePolicy): Bool
```

**功能：** 判断两个TextHeightAdaptivePolicy枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextHeightAdaptivePolicy](#enum-textheightadaptivepolicy)|是|-|要比较的另一个TextHeightAdaptivePolicy枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextInputStyle <: Equatable\<TextInputStyle>

```cangjie
extend TextInputStyle <: Equatable<TextInputStyle>
```

**功能：** 为TextInputStyle扩展Equatable\<TextInputStyle>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextInputStyle](#enum-textinputstyle)

**扩展接口：**

- Equatable\<[TextInputStyle](#enum-textinputstyle)>

### operator func ==(TextInputStyle)

```cangjie
public operator func ==(other: TextInputStyle): Bool
```

**功能：** 判断两个TextInputStyle枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextInputStyle](#enum-textinputstyle)|是|-|要比较的另一个TextInputStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextInputStyle)

```cangjie
public operator func !=(other: TextInputStyle): Bool
```

**功能：** 判断两个TextInputStyle枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextInputStyle](#enum-textinputstyle)|是|-|要比较的另一个TextInputStyle枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TextOverflow <: Equatable\<TextOverflow>

```cangjie
extend TextOverflow <: Equatable<TextOverflow>
```

**功能：** 为TextOverflow扩展Equatable\<TextOverflow>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TextOverflow](#enum-textoverflow)

**扩展接口：**

- Equatable\<[TextOverflow](#enum-textoverflow)>

### operator func ==(TextOverflow)

```cangjie
public operator func ==(other: TextOverflow): Bool
```

**功能：** 判断两个TextOverflow枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextOverflow](#enum-textoverflow)|是|-|要比较的另一个TextOverflow枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TextOverflow)

```cangjie
public operator func !=(other: TextOverflow): Bool
```

**功能：** 判断两个TextOverflow枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TextOverflow](#enum-textoverflow)|是|-|要比较的另一个TextOverflow枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ThemeColorMode <: Equatable\<ThemeColorMode>

```cangjie
extend ThemeColorMode <: Equatable<ThemeColorMode>
```

**功能：** 为ThemeColorMode扩展Equatable\<ThemeColorMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ThemeColorMode](#enum-themecolormode)

**扩展接口：**

- Equatable\<[ThemeColorMode](#enum-themecolormode)>

### operator func ==(ThemeColorMode)

```cangjie
public operator func ==(other: ThemeColorMode): Bool
```

**功能：** 判断两个ThemeColorMode枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ThemeColorMode](#enum-themecolormode)|是|-|要比较的另一个ThemeColorMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ThemeColorMode)

```cangjie
public operator func !=(other: ThemeColorMode): Bool
```

**功能：** 判断两个ThemeColorMode枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ThemeColorMode](#enum-themecolormode)|是|-|要比较的另一个ThemeColorMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TitleHeight <: Equatable\<TitleHeight>

```cangjie
extend TitleHeight <: Equatable<TitleHeight>
```

**功能：** 为TitleHeight扩展Equatable\<TitleHeight>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TitleHeight](#enum-titleheight)

**扩展接口：**

- Equatable\<[TitleHeight](#enum-titleheight)>

### operator func ==(TitleHeight)

```cangjie
public operator func ==(other: TitleHeight): Bool
```

**功能：** 判断两个TitleHeight枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TitleHeight](#enum-titleheight)|是|-|要比较的另一个TitleHeight枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TitleHeight)

```cangjie
public operator func !=(other: TitleHeight): Bool
```

**功能：** 判断两个TitleHeight枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TitleHeight](#enum-titleheight)|是|-|要比较的另一个TitleHeight枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend ToggleType <: Equatable\<ToggleType>

```cangjie
extend ToggleType <: Equatable<ToggleType>
```

**功能：** 为ToggleType扩展Equatable\<ToggleType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [ToggleType](#enum-toggletype)

**扩展接口：**

- Equatable\<[ToggleType](#enum-toggletype)>

### operator func ==(ToggleType)

```cangjie
public operator func ==(other: ToggleType): Bool
```

**功能：** 判断两个ToggleType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ToggleType](#enum-toggletype)|是|-|要比较的另一个ToggleType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(ToggleType)

```cangjie
public operator func !=(other: ToggleType): Bool
```

**功能：** 判断两个ToggleType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[ToggleType](#enum-toggletype)|是|-|要比较的另一个ToggleType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend TouchType <: Equatable\<TouchType>

```cangjie
extend TouchType <: Equatable<TouchType>
```

**功能：** 为TouchType扩展Equatable\<TouchType>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [TouchType](#enum-touchtype)

**扩展接口：**

- Equatable\<[TouchType](#enum-touchtype)>

### operator func ==(TouchType)

```cangjie
public operator func ==(other: TouchType): Bool
```

**功能：** 判断两个TouchType枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TouchType](#enum-touchtype)|是|-|要比较的另一个TouchType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(TouchType)

```cangjie
public operator func !=(other: TouchType): Bool
```

**功能：** 判断两个TouchType枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[TouchType](#enum-touchtype)|是|-|要比较的另一个TouchType枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend UInt32 <: ResourceColor

```cangjie
extend UInt32 <: ResourceColor
```

**功能：** 为UInt32扩展ResourceColor接口，实现转为UInt32颜色取值功能。

**被扩展类型：**

- UInt32

**扩展接口：**

- [ResourceColor](#interface-resourcecolor)

### func toUInt32()

```cangjie
public func toUInt32(): UInt32
```

**功能：** 转为UInt32颜色取值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

|类型|说明|
|:----|:----|
|UInt32|ResourceColor的UInt32值。|

## extend VerticalAlign <: Equatable\<VerticalAlign>

```cangjie
extend VerticalAlign <: Equatable<VerticalAlign>
```

**功能：** 为VerticalAlign扩展Equatable\<VerticalAlign>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [VerticalAlign](#enum-verticalalign)

**扩展接口：**

- Equatable\<[VerticalAlign](#enum-verticalalign)>

### operator func ==(VerticalAlign)

```cangjie
public operator func ==(other: VerticalAlign): Bool
```

**功能：** 判断两个VerticalAlign枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VerticalAlign](#enum-verticalalign)|是|-|要比较的另一个VerticalAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(VerticalAlign)

```cangjie
public operator func !=(other: VerticalAlign): Bool
```

**功能：** 判断两个VerticalAlign枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[VerticalAlign](#enum-verticalalign)|是|-|要比较的另一个VerticalAlign枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend Visibility <: Equatable\<Visibility>

```cangjie
extend Visibility <: Equatable<Visibility>
```

**功能：** 为Visibility扩展Equatable\<Visibility>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [Visibility](#enum-visibility)

**扩展接口：**

- Equatable\<[Visibility](#enum-visibility)>

### operator func ==(Visibility)

```cangjie
public operator func ==(other: Visibility): Bool
```

**功能：** 判断两个Visibility枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Visibility](#enum-visibility)|是|-|要比较的另一个Visibility枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(Visibility)

```cangjie
public operator func !=(other: Visibility): Bool
```

**功能：** 判断两个Visibility枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[Visibility](#enum-visibility)|是|-|要比较的另一个Visibility枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend WebDarkMode <: Equatable\<WebDarkMode>

```cangjie
extend WebDarkMode <: Equatable<WebDarkMode>
```

**功能：** 为WebDarkMode扩展Equatable\<WebDarkMode>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [WebDarkMode](#enum-webdarkmode)

**扩展接口：**

- Equatable\<[WebDarkMode](#enum-webdarkmode)>

### operator func ==(WebDarkMode)

```cangjie
public operator func ==(other: WebDarkMode): Bool
```

**功能：** 判断两个WebDarkMode枚举是否相等。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[WebDarkMode](#enum-webdarkmode)|是|-|要比较的另一个WebDarkMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(WebDarkMode)

```cangjie
public operator func !=(other: WebDarkMode): Bool
```

**功能：** 判断两个WebDarkMode枚举是否不相等。

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[WebDarkMode](#enum-webdarkmode)|是|-|要比较的另一个WebDarkMode枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend WordBreak <: Equatable\<WordBreak>

```cangjie
extend WordBreak <: Equatable<WordBreak>
```

**功能：** 为WordBreak扩展Equatable\<WordBreak>接口，实现相等比较、不等比较功能。

**被扩展类型：**

- [WordBreak](#enum-wordbreak)

**扩展接口：**

- Equatable\<[WordBreak](#enum-wordbreak)>

### operator func ==(WordBreak)

```cangjie
public operator func ==(other: WordBreak): Bool
```

**功能：** 判断两个WordBreak枚举是否相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[WordBreak](#enum-wordbreak)|是|-|要比较的另一个WordBreak枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举相等则返回true，否则返回false。|

### operator func !=(WordBreak)

```cangjie
public operator func !=(other: WordBreak): Bool
```

**功能：** 判断两个WordBreak枚举是否不相等。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|other|[WordBreak](#enum-wordbreak)|是|-|要比较的另一个WordBreak枚举。|

**返回值：**

|类型|说明|
|:----|:----|
|Bool|如果两个枚举不相等则返回true，否则返回false。|

## extend\<T> Array\<T> <: CollectionEx\<T>

```cangjie
extend<T> Array<T> <: CollectionEx<T>
```

**功能：** 为Array\<T>扩展CollectionEx\<T>接口。

**被扩展类型：**

- Array\<T>

**扩展接口：**

- [CollectionEx\<T>](#interface-collectionext)

## extend\<T> ArrayList\<T> <: CollectionEx\<T>

```cangjie
extend<T> ArrayList<T> <: CollectionEx<T>
```

**功能：** 为ArrayList\<T>扩展CollectionEx\<T>接口。

**被扩展类型：**

- ArrayList\<T>

**扩展接口：**

- [CollectionEx\<T>](#interface-collectionext)

### operator func \[](Int64, T)

```cangjie
operator func [](idx: Int64, value!: T): Unit
```

**功能：** 设置指定索引位置的元素值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|idx|Int64|是|-|元素索引。|
|value|T|是|-|**命名参数。** 元素值。|

### operator func \[](Int64)

```cangjie
operator func [](idx: Int64): T
```

**功能：** 获取指定索引位置的元素值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|idx|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:----|:----|
|T|指定索引位置的元素值。|
