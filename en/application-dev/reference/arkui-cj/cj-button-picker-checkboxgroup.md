# CheckboxGroup

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

A checkbox group component used to control the select-all or deselect-all state of checkboxes.

## Import Module

```cangjie
import kit.ArkUI.*
```

## Child Components

None

## Creating the Component

### init(?String)

```cangjie
public init(group!: ?String = None)
```

**Function:** Creates a checkbox group that can control the select-all or deselect-all state of checkboxes within the group. Checkboxes and CheckboxGroups with the same group value belong to the same group.

When used with cached components (e.g., List), the selected state of uncreated checkboxes needs to be manually controlled by the application.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| group | ?String | No | None | **Named parameter.** The group name of the checkboxes. |

## Common Attributes/Common Events

Common Attributes: All supported.

Common Events: All supported.

## Component Attributes

### func mark(?ResourceColor, ?Length, ?Length)

```cangjie
public func mark(
    strokeColor!: ?ResourceColor = None,
    size!: ?Length = None,
    strokeWidth!: ?Length = None
): This
```

**Function:** Sets the style of the check mark inside the checkbox.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 26.1.0

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| strokeColor | ?[ResourceColor](cj-common-types.md) | No | None | **Named parameter.** Color of the internal icon. Initial value: Color.White. |
| size | ?Length | No | None | **Named parameter.** Size of the internal icon, in vp. The default size is the same as the width of the checkbox component. Percentage values are not supported. If an invalid value is set, the default value is used. |
| strokeWidth | ?Length | No | None | **Named parameter.** Thickness of the internal icon, in vp. Percentage values are not supported. If an invalid value is set, the default value is used. Initial value: 2.vp. |

### func selectAll(?Bool)

```cangjie
public func selectAll(value: ?Bool): This
```

**Function:** Sets whether to select all checkboxes. If the [Checkbox](./cj-button-picker-checkbox.md#checkbox) in the same group explicitly sets the select attribute, the Checkbox's setting takes precedence.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| value | ?Bool | Yes | - | Whether to select all. Initial value: false.<br>When true, all checkboxes in the group are selected. When false, none are selected. |

### func selectedColor(?ResourceColor)

```cangjie
public func selectedColor(value: ?ResourceColor): This
```

**Function:** Sets the color for the selected or partially selected state.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| value | ?[ResourceColor](./cj-common-types.md#interface-resourcecolor) | Yes | - | The color for the selected or partially selected state. |

## Component Events

### func onChange(?OnCheckboxGroupChangeCallback)

```cangjie
public func onChange(callback: ?OnCheckboxGroupChangeCallback): This
```

**Function:** Triggers a callback when the selected state of the CheckboxGroup or any checkbox within the group changes.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| callback | ?[OnCheckboxGroupChangeCallback](#type-oncheckboxgroupchangecallback) | Yes | - | Information about the checkbox group. Initial value: { _ => } |

## Basic Type Definitions

### class CheckboxGroupResult

```cangjie
public class CheckboxGroupResult {
    public var name: Array<String>
    public var status: SelectStatus
    public init(
        status: SelectStatus,
        name: Array<String>
    )
}
```

**Function:** Information about the selected state of a checkbox group.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

#### var name

```cangjie
public var name: Array<String>
```

**Function:** Names of all selected checkboxes in the group.

**Type:** Array\<String>

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

#### var status

```cangjie
public var status: SelectStatus
```

**Function:** The selection status.

**Type:** [SelectStatus](./cj-common-types.md#enum-selectstatus)

**Read/Write:** Readable and Writable

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

#### init(SelectStatus, Array\<String>)

```cangjie
public init(
    status: SelectStatus,
    name: Array<String>
)
```

**Function:** Constructs information about the selected state of a checkbox group.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Since Version:** 22

**Parameters:**

| Parameter | Type | Required | Default | Description |
|:---|:---|:---|:---|:---|
| status | [SelectStatus](./cj-common-types.md#enum-selectstatus) | Yes | - | The selection status. |
| name | Array\<String> | Yes | - | Names of all selected checkboxes in the group. |

### type OnCheckboxGroupChangeCallback

```cangjie
public type OnCheckboxGroupChangeCallback = (CheckboxGroupResult) -> Unit
```

**Function:** Type alias for (CheckboxGroupResult) -> Unit.

**Type:** ([CheckboxGroupResult](#class-checkboxgroupresult)) -> Unit

## Example Code

### Example 1 (Setting Up a Checkbox Group)

This example demonstrates how to control the select-all or deselect-all state of checkboxes.

<!-- run -->

```cangjie

package ohos_app_cangjie_entry
import kit.ArkUI.*
import kit.PerformanceAnalysisKit.*
import ohos.arkui.state_macro_manage.*
import std.collection.ArrayList

func loggerInfo(str: String) {
    Hilog.info(0, "CangjieTest", str)
}

func formatNames(names: Array<String>): String {
    var result = ""
    for(name in names) {
        result += name + ";"
    }
    result
}

@Entry
@Component
class EntryView {
    func build() {
        Column(){
            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                CheckboxGroup(group:"checkboxGroup")
                .size(width: 50.vp, height: 50.vp)
                .selectedColor(0xed6f21)
                .selectAll(false)
                .onChange({ val =>
                    loggerInfo("checkboxGroup onChange names:" + formatNames(val.name))
                })

                Text("Select All").fontSize(50)
            }
            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                Checkbox(name: "checkbox1", group:"checkboxGroup")
                .size(width: 50.vp, height: 50.vp)

                Text("checkbox1").fontSize(50)
            }

            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                Checkbox(name: "checkbox2", group:"checkboxGroup")
                .size(width: 50.vp, height: 50.vp)

                Text("checkbox2").fontSize(50)
            }
        }
    }
}
```

![checkbox_group](figures/checkbox_group.gif)

### Example 2 (Custom Checkmark Style)

This example demonstrates how to customize the checkmark style of a checkbox group by configuring the mark attribute.

<!-- run -->

```cangjie

package ohos_app_cangjie_entry
import kit.ArkUI.*
import kit.PerformanceAnalysisKit.*
import ohos.arkui.state_macro_manage.*
import std.collection.ArrayList

func loggerInfo(str: String) {
    Hilog.info(0, "CangjieTest", str)
}

func formatNames(names: Array<String>): String {
    var result = ""
    for(name in names) {
        result += name + ";"
    }
    result
}

@Entry
@Component
class EntryView {
    func build() {
        Column(){
            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                CheckboxGroup(group:"checkboxGroup1")
                .size(width: 50.vp, height: 50.vp)
                .selectedColor(0xed6f21)
                .selectAll(true)
                .onChange({ val =>
                    loggerInfo("checkboxGroup1 onChange names:" + formatNames(val.name))
                })

                Text("Select All").fontSize(50)
            }
            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                Checkbox(name: "checkbox1", group:"checkboxGroup1")
                .size(width: 50.vp, height: 50.vp)

                Text("checkbox1").fontSize(50)
            }

            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                Checkbox(name: "checkbox2", group:"checkboxGroup1")
                .size(width: 50.vp, height: 50.vp)

                Text("checkbox2").fontSize(50)
            }

            Flex(justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center) {
                Checkbox(name: "checkbox3", group:"checkboxGroup1")
                .size(width: 50.vp, height: 50.vp)

                Text("checkbox3").fontSize(50)
            }
        }
    }
}
```

![checkbox_group2](figures/checkbox_group2.gif)

### Example 3 (Customizing the Check Mark Style)

This example uses the [mark](#func-markresourcecolor-length-length) API to set the internal icon style of the **CheckboxGroup** and **Checkbox** components.

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*

@Entry
@Component
class EntryView {
    func build() {
        Row() {
            Column() {
                Flex(justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center) {
                    CheckboxGroup(group: "checkboxGroup")
                        .selectedColor(Color.Orange)
                        .mark(strokeColor: Color.Black, size: 40, strokeWidth: 5)
                        .onChange({ val =>
                            Hilog.info(0, "CangjieTest", "checkbox group content changed")
                        })
                        .width(30)
                        .height(30)
                    Text("Select All").fontSize(20)
                }.margin(right: 15)
                Flex(justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center) {
                    Checkbox(name: "checkbox1", group: "checkboxGroup")
                        .selectedColor(0x39A2DB)
                        .mark(strokeColor: Color.Black, size: 50, strokeWidth: 5)
                        .onChange({ value: Bool =>
                            Hilog.info(0, "CangjieTest", "checkbox1 change is ${value}")
                        })
                    Text("checkbox1").fontSize(20)
                }
                Flex(justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center) {
                    Checkbox(name: "checkbox2", group: "checkboxGroup")
                        .selectedColor(0x39A2DB)
                        .shape(CheckBoxShape.RoundedSquare)
                        .onChange({ value: Bool =>
                            Hilog.info(0, "CangjieTest", "checkbox2 change is ${value}")
                        })
                    Text("checkbox2").fontSize(20)
                }
                Flex(justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center) {
                    Checkbox(name: "checkbox3", group: "checkboxGroup")
                        .selectedColor(0x39A2DB)
                        .shape(CheckBoxShape.RoundedSquare)
                        .onChange({ value: Bool =>
                            Hilog.info(0, "CangjieTest", "checkbox3 change is ${value}")
                        })
                    Text("checkbox3").fontSize(20)
                }
            }
        }
    }
}
```

![checkboxGroup3](figures/checkboxGroup3.png)
