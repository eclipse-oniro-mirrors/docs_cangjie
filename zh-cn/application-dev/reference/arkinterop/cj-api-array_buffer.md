# ohos.array_buffer（二进制数据缓冲区与类型化数组）

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

本模块提供二进制数据缓冲区与类型化数组能力，包括[ArrayBuffer](#class-arraybuffer)和七种类型化数组（[Int8Array](#class-int8array)、[UInt8Array](#class-uint8array)、[Int16Array](#class-int16array)、[UInt16Array](#class-uint16array)、[Int32Array](#class-int32array)、[UInt32Array](#class-uint32array)、[Float32Array](#class-float32array)），用于存储二进制数据并按元素类型批量读写。

当需要以固定宽度的元素（如Int8、Float32）处理二进制数据，或与文件、网络等接口交互二进制数据时，可使用本模块的接口。

## 导入模块

```cangjie
import kit.CangjieKit.*
```

本模块（ohos.array_buffer）的接口能力由CangjieKit封装提供，通过`import kit.CangjieKit.*`导入后使用。关于Kit导入的更多说明，请参考[接口使用说明](../cj-development-intro.md#接口使用说明)。

## 使用说明

API示例代码使用说明：

- 若示例代码首行有“// index.cj”注释，表示该示例可在仓颉模板工程的“index.cj”文件中编译运行。
- 若示例需获取[Context](../AbilityKit/cj-apis-app-ability-ui_ability.md#class-context)应用上下文，需在仓颉模板工程中的“main_ability.cj”文件中进行配置。

上述示例工程及配置模板详见[仓颉示例代码说明](../cj-development-intro.md#仓颉示例代码说明)。

## class ArrayBuffer

```cangjie
public class ArrayBuffer {
    public init(byteLength: Int64)
}
```

**功能：** 表示原始二进制数据缓冲区，用于为各类型化数组存储数据。ArrayBuffer不能直接读写，需传入类型化数组按元素类型解读原始缓冲区。该类型用于兼容已有ArkTS接口。

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** ArrayBuffer的字节长度。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Int64)

```cangjie
public init(byteLength: Int64)
```

**功能：** 创建指定字节长度的ArrayBuffer，分配的内存全部初始化为0。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|byteLength|Int64|是|-|缓冲区的字节长度，取值范围为[0, 2147483647]。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(8)
```

### func slice(Int64, Option\<Int64>)

```cangjie
public func slice(begin: Int64, end!: Option<Int64> = None): ArrayBuffer
```

**功能：** 选取该ArrayBuffer中的一段字节区间，生成新的ArrayBuffer。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|begin|Int64|是|-|起始字节索引。传入负数时表示begin + arrayBuffer.byteLength位置的索引；超出范围时自动截断。|
|end|Option\<Int64>|否|None|**命名参数。** 结束字节索引（不含）。传入负数时表示end + arrayBuffer.byteLength位置的索引；缺省时为原ArrayBuffer的字节长度。|

**返回值：**

|类型|说明|
|:---|:---|
|[ArrayBuffer](#class-arraybuffer)|新生成的ArrayBuffer。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(8)
let head = buffer.slice(0, end: 4)
let tail = buffer.slice(-2)
```

## class Float32Array

```cangjie
public class Float32Array {
    public init(values: Array<Float32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 32位浮点数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<Float32>)

```cangjie
public init(values: Array<Float32>)
```

**功能：** 由给定元素值序列创建Float32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<Float32>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array([Float32(1.5), Float32(-2.5)])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建Float32Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造Float32Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** Float32Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Float32Array(buffer)
let tail = Float32Array(buffer, byteOffset: 4)
let explicit = Float32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的Float32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Float32
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|Float32|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array([Float32(1.5), Float32(-2.5)])
let first = array[0]
```

### operator func \[](Int64, Float32)

```cangjie
public operator func [](index: Int64, value!: Float32): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|Float32|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Float32Array(4)
array[0] = Float32(1.5)
```

## class Int16Array

```cangjie
public class Int16Array {
    public init(values: Array<Int16>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 16位有符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<Int16>)

```cangjie
public init(values: Array<Int16>)
```

**功能：** 由给定元素值序列创建Int16Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<Int16>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array([258i16, -2i16])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建Int16Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造Int16Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** Int16Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int16Array(buffer)
let tail = Int16Array(buffer, byteOffset: 4)
let explicit = Int16Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的Int16Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int16
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|Int16|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array([258i16, -2i16])
let first = array[0]
```

### operator func \[](Int64, Int16)

```cangjie
public operator func [](index: Int64, value!: Int16): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|Int16|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int16Array(4)
array[0] = 100i16
```

## class Int32Array

```cangjie
public class Int32Array {
    public init(values: Array<Int32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 32位有符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<Int32>)

```cangjie
public init(values: Array<Int32>)
```

**功能：** 由给定元素值序列创建Int32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<Int32>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array([1, -1])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建Int32Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造Int32Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** Int32Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int32Array(buffer)
let tail = Int32Array(buffer, byteOffset: 4)
let explicit = Int32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的Int32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int32
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|Int32|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array([1, -1])
let first = array[0]
```

### operator func \[](Int64, Int32)

```cangjie
public operator func [](index: Int64, value!: Int32): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|Int32|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int32Array(4)
array[0] = 100
```

## class Int8Array

```cangjie
public class Int8Array {
    public init(values: Array<Int8>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 8位有符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<Int8>)

```cangjie
public init(values: Array<Int8>)
```

**功能：** 由给定元素值序列创建Int8Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<Int8>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array([-1i8, 0i8, 1i8])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建Int8Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造Int8Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** Int8Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = Int8Array(buffer)
let tail = Int8Array(buffer, byteOffset: 4)
let explicit = Int8Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的Int8Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): Int8
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|Int8|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array([-1i8, 0i8, 1i8])
let first = array[0]
```

### operator func \[](Int64, Int8)

```cangjie
public operator func [](index: Int64, value!: Int8): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|Int8|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = Int8Array(4)
array[0] = 1i8
```

## class UInt16Array

```cangjie
public class UInt16Array {
    public init(values: Array<UInt16>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 16位无符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<UInt16>)

```cangjie
public init(values: Array<UInt16>)
```

**功能：** 由给定元素值序列创建UInt16Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<UInt16>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array([48879u16])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建UInt16Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造UInt16Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** UInt16Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt16Array(buffer)
let tail = UInt16Array(buffer, byteOffset: 4)
let explicit = UInt16Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的UInt16Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt16
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|UInt16|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array([48879u16])
let first = array[0]
```

### operator func \[](Int64, UInt16)

```cangjie
public operator func [](index: Int64, value!: UInt16): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|UInt16|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt16Array(4)
array[0] = 100u16
```

## class UInt32Array

```cangjie
public class UInt32Array {
    public init(values: Array<UInt32>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 32位无符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<UInt32>)

```cangjie
public init(values: Array<UInt32>)
```

**功能：** 由给定元素值序列创建UInt32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<UInt32>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array([2147483648u32])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建UInt32Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造UInt32Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** UInt32Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt32Array(buffer)
let tail = UInt32Array(buffer, byteOffset: 4)
let explicit = UInt32Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的UInt32Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt32
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|UInt32|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array([2147483648u32])
let first = array[0]
```

### operator func \[](Int64, UInt32)

```cangjie
public operator func [](index: Int64, value!: UInt32): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|UInt32|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt32Array(4)
array[0] = 100u32
```

## class UInt8Array

```cangjie
public class UInt8Array {
    public init(values: Array<UInt8>)
    public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
    public init(length: Int64)
}
```

**功能：** 8位无符号整数的类型化数组，元素内容初始化为0。

**起始版本：** 26.1.0

### prop buffer

```cangjie
public prop buffer: ArrayBuffer
```

**功能：** 类型化数组使用的底层ArrayBuffer。

**类型：** [ArrayBuffer](#class-arraybuffer)

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteLength

```cangjie
public prop byteLength: Int64
```

**功能：** 类型化数组占用的字节数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop byteOffset

```cangjie
public prop byteOffset: Int64
```

**功能：** 类型化数组相对ArrayBuffer起始位置的字节偏移。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### prop length

```cangjie
public prop length: Int64
```

**功能：** 类型化数组的元素个数。

**类型：** Int64

**读写能力：** 只读

**起始版本：** 26.1.0

### init(Array\<UInt8>)

```cangjie
public init(values: Array<UInt8>)
```

**功能：** 由给定元素值序列创建UInt8Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|values|Array\<UInt8>|是|-|元素值序列。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array([10u8, 20u8])
```

### init(ArrayBuffer, Int64, Int64)

```cangjie
public init(buffer: ArrayBuffer, byteOffset!: Int64 = 0, length!: Int64 = -1)
```

**功能：** 基于给定ArrayBuffer创建UInt8Array视图。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|buffer|[ArrayBuffer](#class-arraybuffer)|是|-|用于构造UInt8Array的ArrayBuffer对象。|
|byteOffset|Int64|否|0|**命名参数。** 缓冲区的字节偏移，从0开始。|
|length|Int64|否|-1|**命名参数。** UInt8Array的元素个数。取-1时表示视图覆盖自字节偏移起的全部剩余字节；显式指定时元素总字节数不能超出剩余字节数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let buffer = ArrayBuffer(16)
let view = UInt8Array(buffer)
let tail = UInt8Array(buffer, byteOffset: 4)
let explicit = UInt8Array(buffer, byteOffset: 4, length: 2)
```

### init(Int64)

```cangjie
public init(length: Int64)
```

**功能：** 创建指定元素个数的UInt8Array。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|length|Int64|是|-|元素个数。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array(4)
```

### operator func \[](Int64)

```cangjie
public operator func [](index: Int64): UInt8
```

**功能：** 读取指定索引处的元素。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|

**返回值：**

|类型|说明|
|:---|:---|
|UInt8|返回的元素值。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array([10u8, 20u8])
let first = array[0]
```

### operator func \[](Int64, UInt8)

```cangjie
public operator func [](index: Int64, value!: UInt8): Unit
```

**功能：** 向指定索引处写入元素值。

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|index|Int64|是|-|元素索引。|
|value|UInt8|是|-|**命名参数。** 待写入的元素值，通过下标赋值语句`array[0] = value`传入。|

**示例：**

<!-- compile -->

```cangjie
// index.cj

import kit.CangjieKit.*

let array = UInt8Array(4)
array[0] = 10u8
```

