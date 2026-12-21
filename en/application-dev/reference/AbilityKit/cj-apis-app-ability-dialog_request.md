# ohos.app.ability.dialog_request

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

DialogRequest provides capabilities related to dialog requests, including request results and result codes.

## Import Module

```cangjie
import kit.AbilityKit.*
```

## Usage Instructions

API sample code usage instructions:

- If the first line of sample code contains a "// index.cj" comment, it indicates the sample can be compiled and run in the "index.cj" file of the Cangjie template project.
- If the sample requires obtaining the [Context](./cj-apis-app-ability-ui_ability.md#class-context) application context, it needs to be configured in the "main_ability.cj" file of the Cangjie template project.

For details about the sample project and configuration template mentioned above, refer to [Cangjie Sample Code Instructions](../cj-development-intro.md#Cangjie-Sample-Code-Instructions).

## class RequestResult

```cangjie
public class RequestResult {
    public var result: ResultCode
    public var want: Want
}
```

**Description:** Request result, containing result code and Want information.

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22

### var result

```cangjie
public var result: ResultCode
```

**Description:** Result code.

**Type:** [ResultCode](#enum-resultcode)

**Access:** Readable and Writable

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22

### var want

```cangjie
public var want: Want
```

**Description:** Want information.

**Type:** [Want](./cj-apis-app-ability-want.md#class-want)

**Access:** Readable and Writable

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22

## enum ResultCode

```cangjie
public enum ResultCode {
    | ResultOk
    | ResultCancel
    | ...
}
```

**Description:** Result code.

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22

### ResultCancel

```cangjie
ResultCancel
```

**Description:** Canceled.

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22

### ResultOk

```cangjie
ResultOk
```

**Description:** Success.

**System Capability:** SystemCapability.Ability.AbilityRuntime.Core

**Since:** 22