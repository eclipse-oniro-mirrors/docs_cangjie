# Menu Control

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

Bind a pop-up menu to a component. The pop-up menu displays menu items in a vertical list and can be triggered via long press, click, or right-click.

> **Note:**
>
> - CustomBuilder does not support using bindMenu or bindContextMenu to pop up menus. For multi-level menus, use the [Menu](./cj-menu-menu.md#menu) component.
> - The text content of the pop-up menu does not support long-press selection.
> - If the component is a draggable node and bindContextMenu is bound without specifying preview, the menu pop-up will float the drag preview, and the menu options and preview will not avoid each other. Developers can set preview or make the target node non-draggable based on usage scenarios.
> - The menu supports long-press for 500ms to pop up submenus and supports press state following finger movement. Only supports scenarios using the [Menu](./cj-menu-menu.md#menu) component and subcomponents containing [MenuItem](./cj-menu-menuitem.md#menuitem) or [MenuItemGroup](./cj-menu-menuitemgroup.md#menuitemgroup).

## Import Module

```cangjie
import kit.ArkUI.*
```

## func bindContextMenu(?CustomBuilder, ?ResponseType, ?ContextMenuOptions)

```cangjie
func bindContextMenu(builder!: ?CustomBuilder, responseType!: ?ResponseType,
    options!: ?ContextMenuOptions): T
```

**Function:** Binds a context menu to a component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Initial Version:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| builder | ?[CustomBuilder](./cj-common-types.md#type-custombuilder) | Yes | - | **Named parameter.** Custom builder.<br>Initial value: { => }. |
| responseType | ?[ResponseType](./cj-common-types.md#enum-responsetype) | Yes | - | **Named parameter.** Response type.<br>Initial value: ResponseType.LongPress. |
| options | ?[ContextMenuOptions](./cj-common-types.md#class-contextmenuoptions) | Yes | - | **Named parameter.** Context menu options.<br>Initial value: ContextMenuOptions(). |

**Return Value:**

| Type | Description |
| :--- | :--- |
| T | Returns the component instance itself that calls this interface. |

## func bindMenu(?Array\<MenuElement>)

```cangjie
func bindMenu(content: ?Array<MenuElement>): T
```

**Function:** Binds a menu to a component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Initial Version:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| content | ?Array\<[MenuElement](./cj-common-types.md#class-menuelement)> | Yes | - | Array of menu elements. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| T | Returns the component instance itself that calls this interface. |

## func bindMenu(?CustomBuilder)

```cangjie
func bindMenu(builder!: ?CustomBuilder): T
```

**Function:** Binds a custom menu to a component.

**System Capability:** SystemCapability.ArkUI.ArkUI.Full

**Initial Version:** 22

**Parameters:**

| Parameter Name | Type | Required | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| builder | ?[CustomBuilder](./cj-common-types.md#type-custombuilder) | Yes | - | **Named parameter.** Custom builder.<br>Initial value: { => }. |

**Return Value:**

| Type | Description |
| :--- | :--- |
| T | Returns the generic method interface type. |

## Example Code

### Example 1 (Pop Up Custom Menu)

This example demonstrates popping up a custom menu by configuring CustomBuilder with bindMenu.

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import kit.PerformanceAnalysisKit.*

@Entry
@Component
class EntryView {
    @Builder
    func builder() {
        Column {
            Button("Builder content")
                .width(300.px)
                .onClick({
                    evt => Hilog.info(1, "info", "Button in Builder clicked")
                })
        }.width(300.px)
    }

    func build() {
        Column(space: 20) {
            Button("BindMenu").bindMenu(
                [
                    MenuElement(
                        value: "Menu1",
                        action: {
                            => Hilog.info(1, "info", "Menu1 clicked")
                        }
                    ),
                    MenuElement(
                        value: "Menu2",
                        action: {
                            => Hilog.info(1, "info", "Menu2 clicked")
                        }
                    )
                ]
            )

            Button("BindMenu-Custom").bindMenu(builder: builder)
            Button("BindContextMenu-LongPress").bindContextMenu(builder: builder, responseType: ResponseType.RightClick)
        }
    }
}
```

![uni_bind_menu](figures/uni_bind_menu.png)

### Example 2 (Pop Up Regular Menu)

This example demonstrates popping up a regular menu by configuring MenuElement with bindMenu.

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import kit.PerformanceAnalysisKit.*

@Entry
@Component
class EntryView {
    func build() {
        Scroll() {
            Column(space: 10) {
                Button("BindMenu")
                    .bindMenu(
                        [
                            MenuElement(
                                value: "Menu1",
                                action: {
                                    => Hilog.info(1, "info", "MenuElement test: Menu1 clicked")
                                }
                            ),
                            MenuElement(
                                value: "Menu2",
                                action: {
                                    => Hilog.info(1, "info", "MenuElement test: Menu2 clicked")
                                }
                            )
                        ]
                    )
                    .margin(left: 20, top: 20)

                Button("BindMenu")
                    .bindMenu(
                        [
                            MenuElement(
                                value: "Menu1",
                                action: {
                                    => Hilog.info(1, "info", "MenuElement test: Menu1 clicked")
                                }
                            ),
                            MenuElement(
                                value: "Menu2",
                                action: {
                                    => Hilog.info(1, "info", "MenuElement test: Menu2 clicked")
                                }
                            )
                        ]
                    )
                    .margin(left: 20)
            }
        }
    }
}
```

![uni_bind_menu](figures/uni_bind_menu.gif)

### Example 3 (Display, Change, and Transition Effects of Different Menus)

This example tests the display effects of enableArrow, placement, arrowOffset, offset, backgroundColor, and backgroundBlurStyle, configures transition in bindContextMenu to implement the display and exit animations of custom menus and menu previews, and configures hoverScale in preview of bindContextMenu to implement the seamless transition from the component screenshot to the custom preview.

<!-- run -->

```cangjie
package ohos_app_cangjie_entry

import kit.ArkUI.*
import ohos.arkui.state_macro_manage.*
import kit.LocalizationKit.*
import kit.PerformanceAnalysisKit.*

@Entry
@Component
class EntryView {
    @Builder
    func myBuilder() {
        Row() {
            Image(@r(app.media.startIcon)).size(width: 30.vp, height: 30.vp)
            Text("Builder content")
                .width(300.px)
                .onClick({
                    evt => Hilog.info(1, "info", "Builder test: builder clicked!!!")
                })
        }.width(150)
    }

    @Builder
    func MyPreview() {
        Column() {
            Image(@r(app.media.background))
                .width(120)
                .height(120)
        }
    }

    func build() {
        Scroll() {
            Column(space: 10) {
                Text("enableArrow, placement, arrowOffset")
                Button("BindContextMenu-1").bindContextMenu(
                    builder: myBuilder,
                    responseType: ResponseType.LongPress,
                    options: ContextMenuOptions(
                        enableArrow: true,
                        placement: Placement.Bottom,
                        arrowOffset: 20.vp
                    )
                )

                Text(
                    "offset, backgroundColor, backgroundBlurStyle, aboutToAppear -> onAppear -> aboutToDisappear -> onDisappear")
                Button("BindContextMenu-2").bindContextMenu(
                    builder: myBuilder,
                    responseType: ResponseType.LongPress,
                    options: ContextMenuOptions(
                        offset: Position(x: 80.0, y: 80.0),
                        backgroundColor: Color.Blue,
                        backgroundBlurStyle: BlurStyle.BackgroundUltraThick,
                        onAppear: {=> Hilog.info(1, "info", "ContextMenuOptions test: onAppear")},
                        onDisappear: {=> Hilog.info(1, "info", "ContextMenuOptions test: onDisappear")},
                        aboutToAppear: {=> Hilog.info(1, "info", "ContextMenuOptions test: aboutToAppear")},
                        aboutToDisappear: {=> Hilog.info(1, "info", "ContextMenuOptions test: aboutToDisappear")}
                    )
                )

                Text("preview, transition")
                Text("BindContextMenu-3")
                    .width(200)
                    .height(80)
                    .backgroundColor(Color.Gray)
                    .textAlign(TextAlign.Center)
                    .margin(20)
                    .bindContextMenu(
                        builder: myBuilder,
                        responseType: ResponseType.LongPress,
                        options: ContextMenuOptions(
                            preview: this.MyPreview,
                            transition: TransitionEffect.SLIDE_SWITCH
                        )
                    )

                Text("preview, previewAnimationOptions[scale, transition]")
                Text("BindContextMenu-4")
                    .width(200)
                    .height(80)
                    .backgroundColor(Color.Gray)
                    .textAlign(TextAlign.Center)
                    .margin(20)
                    .bindContextMenu(
                        builder: myBuilder,
                        responseType: ResponseType.LongPress,
                        options: ContextMenuOptions(
                            preview: this.MyPreview,
                            previewAnimationOptions: ContextMenuAnimationOptions(
                                transition: TransitionEffect
                                    .OPACITY
                                    .animation(AnimateParam(duration: 4000, curve: Curve.Ease)))
                        )
                    )

                Text("previewAnimationOptions: [hoverScale]")
                Text("BindContextMenu-5")
                    .width(200)
                    .height(80)
                    .backgroundColor(Color.Gray)
                    .textAlign(TextAlign.Center)
                    .margin(20)
                    .bindContextMenu(
                        builder: myBuilder,
                        responseType: ResponseType.LongPress,
                        options: ContextMenuOptions(
                            preview: this.MyPreview,
                            previewAnimationOptions: ContextMenuAnimationOptions()
                        )
                    )
            }
        }
    }
}
```

![uni_bind_menu](figures/uni_bind_context_menu.gif)
