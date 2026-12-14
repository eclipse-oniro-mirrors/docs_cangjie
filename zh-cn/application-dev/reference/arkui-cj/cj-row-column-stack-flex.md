# Flex

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

Flex是以弹性方式布局子组件的容器组件，提供更加有效的方式对容器内的子元素进行排列、对齐和分配剩余空间。

具体指南请参考[弹性布局](../../arkui-cj/cj-layout-development-flex-layout.md)。

> **说明：**
>
> - Flex组件在渲染时存在二次布局过程，因此在对性能有严格要求的场景下建议使用[Column](cj-row-column-stack-column.md)、[Row](cj-row-column-stack-row.md)代替。
> - Flex组件主轴默认不设置时撑满父容器，[Column](cj-row-column-stack-column.md)、[Row](cj-row-column-stack-row.md)组件主轴不设置时默认是跟随子节点大小。
> - 主轴长度可设置为[LengthMetrics.AUTO](./cj-common-types.md#static-let-auto)使Flex自适应子组件布局，自适应时，Flex长度受[constraintSize](./cj-universal-attribute-layoutconstraints.md#func-constraintsizelength-length-length-length)属性以及父容器传递的最大最小长度限制且constraintSize属性优先级更高。

## 导入模块

```cangjie
import kit.ArkUI.*
```

## 子组件

可以包含子组件。

## 创建组件

### init(?FlexDirection, ?FlexWrap, ?FlexAlign, ?ItemAlign, ?FlexAlign, () -> Unit)

```cangjie
public init(direction!: ?FlexDirection = None, wrap!: ?FlexWrap = None,
    justifyContent!: ?FlexAlign = None, alignItems!: ?ItemAlign = None,
    alignContent!: ?FlexAlign = None, child!: () -> Unit = {=>})
```

**功能：** 创建一个Flex容器。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|direction|?[FlexDirection](./cj-common-types.md#enum-flexdirection)|否|None| **命名参数。** 初始值: FlexDirection.Row 子组件在Flex容器上排列的方向，即主轴的方向。|
|wrap|?[FlexWrap](./cj-common-types.md#enum-flexwrap)|否|None| **命名参数。** 初始值: FlexWrap.NoWrap Flex容器是单行/列还是多行/列排列。|
|justifyContent|?[FlexAlign](./cj-common-types.md#enum-flexalign)|否|None| **命名参数。** 初始值: FlexAlign.Start 所有子组件在Flex容器主轴上的对齐格式。|
|alignItems|?[ItemAlign](./cj-common-types.md#enum-itemalign)|否|None| **命名参数。** 初始值: ItemAlign.Start 所有子组件在Flex容器交叉轴上的对齐格式。|
|alignContent|?[FlexAlign](./cj-common-types.md#enum-flexalign)|否|None| **命名参数。** 初始值: FlexAlign.Start 交叉轴中有额外的空间时，多行内容的对齐方式。仅在wrap为Wrap或WrapReverse下生效。|
|child|()->Unit|否|{=>}| **命名参数。** 声明容器内的子组件。|

### init(?FlexDirection, ?FlexWrap, ?FlexAlign, ?ItemAlign, ?FlexAlign, ?FlexSpaceOptions, () -> Unit)

```cangjie
public init(direction!: ?FlexDirection = None, wrap!: ?FlexWrap = None,
    justifyContent!: ?FlexAlign = None, alignItems!: ?ItemAlign = None,
    alignContent!: ?FlexAlign = None, space!: ?FlexSpaceOptions,
    child!: () -> Unit = {=>})
```

**功能：** 创建一个Flex容器，并配置主轴与交叉轴方向子组件间距。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|direction|?[FlexDirection](./cj-common-types.md#enum-flexdirection)|否|None| **命名参数。** 子组件在Flex容器上排列的方向，即主轴的方向。设置后，子组件将按照指定的方向在主轴上依次排列。<br>初始值：FlexDirection.Row。<br>取值包括：<br>- Row：主轴为水平方向，起点在左端。<br>- RowReverse：主轴为水平方向，起点在右端。<br>- Column：主轴为垂直方向，起点在上端。<br>- ColumnReverse：主轴为垂直方向，起点在下端。<br>Row和RowReverse的起点位置受容器的direction属性影响。|
|wrap|?[FlexWrap](./cj-common-types.md#enum-flexwrap)|否|None| **命名参数。** Flex容器是单行/列还是多行/列排列。设置后，子组件将在容器中按指定的换行方式进行布局。<br>初始值：FlexWrap.NoWrap。<br>取值包括：<br>- NoWrap：不换行，子组件总宽度超过容器宽度时被压缩。<br>- Wrap：换行，第一行在上方。<br>- WrapReverse：换行，第一行在下方。<br>**说明：** 在多行布局时，通过交叉轴方向，确认新行堆叠方向。|
|justifyContent|?[FlexAlign](./cj-common-types.md#enum-flexalign)|否|None| **命名参数。** 所有子组件在Flex容器主轴上的对齐格式。设置后，子组件将按照指定的对齐方式在主轴方向上分布和排列。<br>初始值：FlexAlign.Start。<br>取值包括：<br>- Start：首端对齐。<br>- Center：居中对齐。<br>- End：尾端对齐。<br>- SpaceBetween：两端对齐，子组件之间间距相等。<br>- SpaceAround：子组件两侧间距相等。<br>- SpaceEvenly：子组件之间及两端间距完全相等。<br>**说明：** 当justifyContent设置为SpaceBetween、SpaceAround、SpaceEvenly时，space参数不生效。|
|alignItems|?[ItemAlign](./cj-common-types.md#enum-itemalign)|否|None| **命名参数。** 所有子组件在Flex容器交叉轴上的对齐格式。设置后，子组件将按照指定的对齐方式在交叉轴方向上定位。<br>初始值：ItemAlign.Start。<br>取值包括：<br>- Auto：使用父容器的对齐方式。<br>- Start：首部对齐。<br>- Center：居中对齐。<br>- End：尾部对齐。<br>- Stretch：拉伸填充。<br>- Baseline：基线对齐。|
|alignContent|?[FlexAlign](./cj-common-types.md#enum-flexalign)|否|None| **命名参数。** 当交叉轴存在额外空间时，多行内容之间的对齐方式。仅在wrap为Wrap或WrapReverse下生效。<br>初始值：FlexAlign.Start。<br>取值包括：<br>- Start：首端对齐。<br>- Center：居中对齐。<br>- End：尾端对齐。<br>- SpaceBetween：两端对齐，行与行之间间距相等。<br>- SpaceAround：每行两侧间距相等。<br>- SpaceEvenly：行与行之间及两端间距完全相等。|
|space|?[FlexSpaceOptions](#class-flexspaceoptions)|是|-| **命名参数。** 主轴与交叉轴方向的子组件间距配置。|
|child|() -> Unit|否|{=>}| **命名参数。** 声明Flex容器的子组件。|

> **说明：**
>
> 当justifyContent设置为SpaceBetween、SpaceAround或SpaceEvenly时，space配置的间距不生效，间距按对齐规则分布。

## 通用属性/通用事件

通用属性：全部支持。

通用事件：全部支持。

## 基础类型定义

### class FlexSpaceOptions

```cangjie
public class FlexSpaceOptions {
    public var mainSpacing: ?LengthMetrics
    public var crossSpacing: ?LengthMetrics
    public init(mainSpacing!: ?LengthMetrics = None, crossSpacing!: ?LengthMetrics = None)
}
```

**功能：** 设置Flex容器的子组件在主轴或交叉轴的间距。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

#### var mainSpacing

```cangjie
public var mainSpacing: ?LengthMetrics
```

**功能：** Flex容器主轴上相邻子组件之间的间距。设置后，主轴方向相邻子组件之间将按指定间距进行分隔，在单行或多行布局时均生效。当mainSpacing为负数或设置百分比，或者justifyContent设置为FlexAlign.SpaceBetween、FlexAlign.SpaceAround、FlexAlign.SpaceEvenly时，该参数不生效。初始值：LengthMetrics(0.0, unit: LengthUnit.Px)。

**类型：** ?[LengthMetrics](./cj-common-types.md#class-lengthmetrics)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

#### var crossSpacing

```cangjie
public var crossSpacing: ?LengthMetrics
```

**功能：** Flex容器交叉轴上相邻行之间的间距。设置后，交叉轴方向相邻行之间将按指定间距进行分隔，仅在多行布局（wrap为Wrap或WrapReverse）时生效。当crossSpacing为负数或设置百分比时，该参数不生效。初始值：LengthMetrics(0.0, unit: LengthUnit.Px)。

**类型：** ?[LengthMetrics](./cj-common-types.md#class-lengthmetrics)

**读写能力：** 可读写

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

#### init(?LengthMetrics, ?LengthMetrics)

```cangjie
public init(mainSpacing!: ?LengthMetrics = None, crossSpacing!: ?LengthMetrics = None)
```

**功能：** 构造函数，用于创建一个FlexSpaceOptions对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

|参数名|类型|必填|默认值|说明|
|:---|:---|:---|:---|:---|
|mainSpacing|?[LengthMetrics](./cj-common-types.md#class-lengthmetrics)|否|None|主轴方向的子组件间距。|
|crossSpacing|?[LengthMetrics](./cj-common-types.md#class-lengthmetrics)|否|None|交叉轴方向的行间距。|

## 示例代码

### 示例1（子组件排列方向）

该示例通过设置direction实现不同的子组件排列方向效果。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import std.collection.*

@Entry
@Component
class EntryView {
    func build() {
        Column {
            Column(space: 5) {
                Text("direction:Row")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)

                // 子组件在容器主轴上行布局
                Flex(direction: FlexDirection.Row) {
                    Text("1")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("4")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .height(70)
                    .width(90.percent)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)

                Text("direction:RowReverse")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上反向行布局
                Flex(direction: FlexDirection.RowReverse) {
                    Text("1")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("4")
                        .width(20.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .height(70)
                    .width(90.percent)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)

                Text("direction:Column")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上列布局
                Flex(direction: FlexDirection.Column) {
                    Text("1")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("4")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .width(90.percent)
                    .height(160)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)
                Text("direction:ColumnReverse")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上反向列布局
                Flex(direction: FlexDirection.ColumnReverse) {
                    Text("1")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("4")
                        .width(100.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .width(90.percent)
                    .height(160)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)
            }
                .width(100.percent)
                .margin(top: 5)
        }.width(100.percent)
    }
}
```

![flex1](figures/flex_1.png)

### 示例2（子组件单/多行排列）

该示例通过设置wrap实现子组件单行或多行的排列效果。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*

@Entry
@Component
class EntryView {
    func build() {
        Column {
            Column(space: 5) {
                Text("Wrap")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                Flex(wrap: FlexWrap.Wrap) {
                    Text("1")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .width(90.percent)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)

                Text("NoWrap")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                Flex(wrap: FlexWrap.NoWrap) {
                    Text("1")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                }
                    .width(90.percent)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)

                Text("WrapReverse")
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                Flex(wrap: FlexWrap.WrapReverse, direction: FlexDirection.Row) {
                    Text("1")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xF5DEB3)
                    Text("2")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                    Text("3")
                        .width(50.percent)
                        .height(50)
                        .backgroundColor(0xD2B48C)
                }
                    .width(90.percent)
                    .height(120)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)
            }
                .width(100.percent)
                .margin(top: 5)
        }.width(100.percent)
    }
}
```

![flex](figures/flex_0.png)

### 示例3（子组件在主轴上的对齐格式）

该示例通过设置justifyContent实现子组件在主轴上不同的对齐效果。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import std.collection.*

@Component
class JustifyContentFlex {
    // 初始化对齐方式：子组件在容器主轴上首端对齐
    var justifyContent: FlexAlign = FlexAlign.Start

    func build() {
        Flex(justifyContent: this.justifyContent) {
            Text('1')
                .width(20.percent)
                .height(50)
                .backgroundColor(0xF5DEB3)
            Text('2')
                .width(20.percent)
                .height(50)
                .backgroundColor(0xD2B48C)
            Text('3')
                .width(20.percent)
                .height(50)
                .backgroundColor(0xF5DEB3)
        }
            .width(90.percent)
            .padding(10)
            .backgroundColor(0xAFEEEE)
    }
}

@Entry
@Component
class EntryView {
    func build() {
        Column {
            Column(space: 5) {
                Text('justifyContent:Start')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                JustifyContentFlex() // 子组件在容器主轴上首端对齐
                Text('justifyContent:Center')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                JustifyContentFlex(justifyContent: FlexAlign.Center) // 子组件在容器主轴上居中对齐
                Text('justifyContent:End')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                JustifyContentFlex(justifyContent: FlexAlign.End) // 子组件在容器主轴上尾端对齐
                Text('justifyContent:SpaceBetween')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上均分容器布局，第一个子组件与行首对齐，最后一个子组件与行尾对齐。
                JustifyContentFlex(justifyContent: FlexAlign.SpaceBetween)
                Text('justifyContent:SpaceAround')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上均分容器布局，第一个子组件与行首对齐，最后一个子组件与行尾对齐。
                JustifyContentFlex(justifyContent: FlexAlign.SpaceAround)
                Text('justifyContent:SpaceEvenly')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器主轴上均分容器布局，子组件之间的距离与第一子组件到行首、最后一个子组件到行尾的距离相等
                JustifyContentFlex(justifyContent: FlexAlign.SpaceEvenly)
            }
                .width(100.percent)
                .margin(top: 5)
        }.width(100.percent)
    }
}
```

![flex](figures/flex_3.png)

### 示例4（子组件在交叉轴上的对齐方式）

该示例通过设置alignItems实现子组件在主轴上的不同的对齐效果。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import std.collection.*

@Component
class AlignItemsFlex {
    // 初始化对齐方式：子组件在容器交叉轴上首部对齐
    var alignItems: ItemAlign = ItemAlign.Auto

    func build() {
        Flex(alignItems: this.alignItems) {
            Text('1')
                .width(33.percent)
                .height(30)
                .backgroundColor(0xF5DEB3)
            Text('2')
                .width(33.percent)
                .height(40)
                .backgroundColor(0xD2B48C)
            Text('3')
                .width(33.percent)
                .height(50)
                .backgroundColor(0xF5DEB3)
        }
            .width(90.percent)
            .height(80)
            .padding(10)
            .backgroundColor(0xAFEEEE)
    }
}

@Entry
@Component
class EntryView {
    func build() {
        Column {
            Column(space: 5) {
                Text('alignItems:Auto')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上首部对齐
                AlignItemsFlex()
                Text('alignItems:Start')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上首部对齐
                AlignItemsFlex(alignItems: ItemAlign.Start)
                Text('alignItems:Center')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上居中对齐
                AlignItemsFlex(alignItems: ItemAlign.Center)
                Text('alignItems:End')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上尾部对齐
                AlignItemsFlex(alignItems: ItemAlign.End)
                Text('alignItems:Stretch')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上拉伸填充
                AlignItemsFlex(alignItems: ItemAlign.Stretch)
                Text('alignItems:Baseline')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 子组件在容器交叉轴上与文本基线对齐
                AlignItemsFlex(alignItems: ItemAlign.Baseline)
            }
                .width(100.percent)
                .margin(top: 5)
        }.width(100.percent)
    }
}
```

![flex](figures/flex_4.png)

### 示例5（多行内容的对齐方式）

该示例通过设置alignContent实现多行内容的不同对齐效果。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import std.collection.*

@Component
class AlignContentFlex {
    // 初始化对齐方式：多行布局下子组件首部对齐
    var alignContent: FlexAlign = FlexAlign.Start

    func build() {
        Flex(wrap: FlexWrap.Wrap, alignContent: this.alignContent) {
            Text('1')
                .width(50.percent)
                .height(20)
                .backgroundColor(0xF5DEB3)
            Text('2')
                .width(50.percent)
                .height(20)
                .backgroundColor(0xD2B48C)
            Text('3')
                .width(50.percent)
                .height(20)
                .backgroundColor(0xD2B48C)
        }
            .width(90.percent)
            .height(90)
            .padding(10)
            .backgroundColor(0xAFEEEE)
    }
}

@Entry
@Component
class EntryView {
    func build() {
        Column {
            Column(space: 5) {
                Text('alignContent:Start')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下子组件首部对齐
                AlignContentFlex()
                Text('alignContent:Center')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下子组件居中对齐
                AlignContentFlex(alignContent: FlexAlign.Center)
                Text('alignContent:End')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下子组件尾部对齐
                AlignContentFlex(alignContent: FlexAlign.End)
                Text('alignContent:SpaceBetween')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下第一行子组件与列首对齐，最后一行子组件与列尾对齐
                AlignContentFlex(alignContent: FlexAlign.SpaceBetween)
                Text('alignContent:SpaceAround')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下第一行子组件到列首的距离和最后一行子组件到列尾的距离是相邻行之间距离的一半
                AlignContentFlex(alignContent: FlexAlign.SpaceAround)
                Text('alignContent:SpaceEvenly')
                    .fontSize(9)
                    .fontColor(0xCCCCCC)
                    .width(90.percent)
                // 多行布局下相邻行之间的距离与第一行子组件到列首的距离、最后一行子组件到列尾的距离完全一样
                Flex(wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceEvenly) {
                    Text('1')
                        .width(50.percent)
                        .height(20)
                        .backgroundColor(0xF5DEB3)
                    Text('2')
                        .width(50.percent)
                        .height(20)
                        .backgroundColor(0xD2B48C)
                    Text('3')
                        .width(50.percent)
                        .height(20)
                        .backgroundColor(0xF5DEB3)
                    Text('4')
                        .width(50.percent)
                        .height(20)
                        .backgroundColor(0xD2B48C)
                    Text('5')
                        .width(50.percent)
                        .height(20)
                        .backgroundColor(0xF5DEB3)
                }
                    .width(90.percent)
                    .height(90)
                    .padding(10)
                    .backgroundColor(0xAFEEEE)
            }
                .width(100.percent)
                .margin(top: 5)
        }.width(100.percent)
    }
}
```

![flex](figures/flex_5.png)

### 示例6（宽度自适应的Flex容器）

该示例实现了Flex在宽度设置LengthMetrics.AUTO后可以自适应子组件布局的能力。

``` cangjie
package ohos_app_cangjie_entry
import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*

@Component
class Demo {
    @Prop var text: String

    func build() {
        Button() {
            Flex() {
                Image(@r(app.media.startIcon))
                .width(16)
                .height(16)

                Row() {
                    Text(this.text)
                    .margin(
                        left: 6,
                        right: 6
                    )
                    .fontSize(14)
                    .maxLines(1)
                    .textOverflow(overflow: TextOverflow.Ellipsis)
                }

                Image(@r(app.media.startIcon))
                .width(16)
                .height(16)
            }.width(LengthMetrics.AUTO)
        }
        .backgroundColor(0xAFEEEE)
        .height(36)
        .padding(left: 16, right: 16)
        .constraintSize(maxWidth: 156)
        .width(LengthMetrics.AUTO)
    }
}

@Entry
@Component
class EntryView {
    build() {
        Column(space: 12 ) {
            Text('Width does not reach max length').fontSize(11).fontColor(0XCCCCCC).width(50.percent)
            Demo(text: '123' )
            Text('Width reaches max length').fontSize(11).fontColor(0XCCCCCC).width(50.percent)
            Demo(text: '1234567890-1234567890-1234567890-1234567890')
        }
    }
}
```

![flex-auto](figures/flex-auto.png)

### 示例7（子组件单/多行排列时的主/交叉轴间距）

该示例通过[FlexSpaceOptions](#class-flexspaceoptions)设置Flex容器的子组件在主轴和交叉轴上的间距。

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import ohos.base.*

@Entry
@Component
class EntryView {
    func build() {
        Column(space: 5) {
            Text("Wrap").fontSize(9).fontColor(0xCCCCCC).width(90.percent)
            Flex(wrap: FlexWrap.Wrap, space: FlexSpaceOptions(
                mainSpacing: LengthMetrics(50.0, unit: LengthUnit.Px),
                crossSpacing: LengthMetrics(50.0, unit: LengthUnit.Px))) {
                Text("1").width(40.percent).height(50).backgroundColor(0xF5DEB3)
                Text("2").width(40.percent).height(50).backgroundColor(0xD2B48C)
                Text("3").width(40.percent).height(50).backgroundColor(0xD2B48C)
            }
            .width(90.percent)
            .padding(10)
            .backgroundColor(0xAFEEEE)
            .margin(top: 5)

            Text("NoWrap").fontSize(9).fontColor(0xCCCCCC).width(90.percent)
            Flex(wrap: FlexWrap.NoWrap, space: FlexSpaceOptions(
                mainSpacing: LengthMetrics(50.0, unit: LengthUnit.Px),
                crossSpacing: LengthMetrics(50.0, unit: LengthUnit.Px))) {
                Text("1").width(50.percent).height(50).backgroundColor(0xF5DEB3)
                Text("2").width(50.percent).height(50).backgroundColor(0xD2B48C)
                Text("3").width(50.percent).height(50).backgroundColor(0xF5DEB3)
            }
            .width(90.percent)
            .padding(10)
            .backgroundColor(0xAFEEEE)
            .margin(top: 5)

            Text("WrapReverse").fontSize(9).fontColor(0xCCCCCC).width(90.percent)
            Flex(direction: FlexDirection.Row, wrap: FlexWrap.WrapReverse, space: FlexSpaceOptions(
                mainSpacing: LengthMetrics(50.0, unit: LengthUnit.Px),
                crossSpacing: LengthMetrics(50.0, unit: LengthUnit.Px))) {
                Text("1").width(40.percent).height(50).backgroundColor(0xF5DEB3)
                Text("2").width(40.percent).height(50).backgroundColor(0xD2B48C)
                Text("3").width(40.percent).height(50).backgroundColor(0xD2B48C)
            }
            .width(90.percent)
            .padding(10)
            .backgroundColor(0xAFEEEE)
            .margin(top: 5)
        }
        .width(100.percent)
    }
}
```

![flex7](figures/flex7.png)
