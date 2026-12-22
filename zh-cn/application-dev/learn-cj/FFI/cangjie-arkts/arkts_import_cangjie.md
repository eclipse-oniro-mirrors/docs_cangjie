# ArkTS 侧使用互操作代码

此章节介绍如何在ArkTS中使用互操作代码，有两种方式：

- 使用import语法加载仓颉模块。
- 使用loadNativeModule接口加载仓颉模块。

## 方式一：使用 import 语法加载仓颉模块

### 使用 import 语法加载仓颉模块并调用接口

> **说明：**
>
> 使用import语法加载仓颉模块的方式和使用import语法加载native模块方式一致，详细介绍请参见：<!--RP1-->[静态方式加载 native 模块](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/arkts-utils/arkts-import-native-module.md)<!--RP1End-->。

下面为使用import语法加载仓颉ohos_app_cangjie_entry模块并调用addNumber接口的示例：

1. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

2. 仓颉侧互操作接口的实现：

    - 实现互操作接口addNumber：

        <!-- compile -->
        ```cangjie
        // entry/src/main/cangjie/index.cj

        // 定义包名，该包名需要和 cjpm.toml 的 package name 保持一致
        package ohos_app_cangjie_entry

        // 导入互操作库
        import kit.CangjieKit.*

        // 定义互操作函数，该函数参数类型必须为(JSContext,JSCallInfo)，返回值类型必须为JSValue
        func addNumber(context: JSContext, callInfo: JSCallInfo): JSValue {
            // 从JSCallInfo获取参数列表
            let arg0: JSValue = callInfo[0]
            let arg1: JSValue = callInfo[1]

            // 把JSValue转换为仓颉类型
            let a: Float64 = arg0.toNumber()
            let b: Float64 = arg1.toNumber()

            // 实际仓颉函数行为
            let value = a + b

            // 把结果转换为JSValue
            let result: JSValue = context.number(value).toJSValue()

            // 返回 JSValue
            return result
        }
        // 必须注册该函数到JSModule中
        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["addNumber"] = runtime.function(addNumber).toJSValue()
        }
        ```

    - 在types->libohos_app_cangjie_entry文件夹下的Index.d.ts文件中，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libohos_app_cangjie_entry/Index.d.ts
        export declare function addNumber(a: number, b: number): number;
        ```

    - 在types->libohos_app_cangjie_entry文件夹下的oh-package.json5文件中将Index.d.ts与仓颉模块对应的so库关联起来：

        > **说明：**
        >
        > 以下代码无须复制，创建仓颉模块以后在工程中已配置好。

        ```json
        // entry/src/main/cangjie/types/libohos_app_cangjie_entry/oh-package.json5
        {
            "name": "libohos_app_cangjie_entry.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

3. 在ArkTS模块内的oh-package.json5文件中的dependencies字段配置对仓颉模块对应的so库的依赖：

    > **说明：**
    >
    > 以下代码无须复制，创建仓颉模块以后在工程中已配置好。

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "libohos_app_cangjie_entry.so": "file:./src/main/cangjie/types/libohos_app_cangjie_entry"
            // ...
        }
    }
    ```

4. ArkTS侧使用import语法直接导入仓颉模块，并调用仓颉addNumber接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉包名的名称，该名称需要和互操作接口所在的包名一致
    import { addNumber } from "libohos_app_cangjie_entry.so";

    // 调用仓颉接口
    let result = addNumber(1, 2);
    console.log(`1 + 2 = ${result}`);
    ```

### 使用 import 语法加载仓颉三方库并调用接口

下面为使用import语法加载仓颉三方库libapplication.so并调用addNumber接口的示例：

> **说明：**
>
> 假设仓颉三方库libapplication.so已经实现了addNumber接口可供ArkTS侧调用。

1. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

2. 在ArkTS工程新建libs->arm64-v8a目录，将仓颉三方库libapplication.so拷贝到ArkTS工程的libs->arm64-v8a目录下。

3. 在ArkTS侧创建仓颉三方库libapplication.so接口声明。

    - 在types->libapplication文件夹下新建Index.d.ts文件，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libapplication/Index.d.ts
        export declare function addNumber(a: number, b: number): number;
        ```

    - 在types->libapplication文件夹下新建oh-package.json5文件，将Index.d.ts与仓颉三方库libapplication.so关联起来：

        ```json
        // entry/src/main/cangjie/types/libapplication/oh-package.json5
        {
            "name": "libapplication.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

4. 在ArkTS模块内的oh-package.json5文件中声明so库的根目录路径。

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "libapplication.so": "file:./src/main/cangjie/types/libapplication"
            // ...
        }
    }
    ```

5. ArkTS侧使用import语法直接导入仓颉三方库libapplication.so，并调用仓颉addNumber接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉三方库的名称，该名称需要和互操作接口所在的包名一致
    import { addNumber } from "libapplication.so";

    // 调用仓颉接口
    let result = addNumber(1, 2);
    console.log(`1 + 2 = ${result}`);
    ```

### 使用 import 语法加载仓颉静态库模块并调用接口

1. 在ArkTS工程中创建仓颉静态库模块cangjielib，详情请参见[添加仓颉静态库模块](./add_cangjie_module.md)。

2. 仓颉侧互操作接口的实现：

    - 实现互操作接口addNumber：

        <!-- compile -->
        ```cangjie
        // cangjielib/src/main/cangjie/index.cj
        package ohos_app_cangjie_cangjielib

        // 导入文件
        internal import kit.CangjieKit.JSModule
        internal import kit.CangjieKit.JSContext
        internal import kit.CangjieKit.JSCallInfo
        internal import kit.CangjieKit.JSValue

        // 互操作函数
        func addNumber(context: JSContext, callInfo: JSCallInfo): JSValue {
            // 从JSCallInfo获取参数列表
            let arg0: JSValue = callInfo[0]
            let arg1: JSValue = callInfo[1]

            // 把JSValue转换为仓颉类型
            let a: Float64 = arg0.toNumber()
            let b: Float64 = arg1.toNumber()

            // 实际仓颉函数行为
            let value = a + b

            // 把结果转换为JSValue
            let result: JSValue = context.number(value).toJSValue()

            // 返回 JSValue
            return result
        }

        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["addNumber"] = runtime.function(addNumber).toJSValue()
        }
        ```

    - 在cangjielib->src->main->cangjie->types->libohos_app_cangjie_cangjielib文件夹下的Index.d.ts文件中，提供ArkTS侧接口声明：

        ```typescript
        // cangjielib/src/main/cangjie/types/libohos_app_cangjie_cangjielib/Index.d.ts
        export declare function addNumber(a: number, b: number): number;
        ```

    - 在cangjielib->src->main->cangjie->types->libohos_app_cangjie_cangjielib文件夹下的oh-package.json5文件中将Index.d.ts与仓颉模块对应的so库关联起来：

        > **说明：**
        >
        > 以下代码无须复制，创建仓颉模块以后在工程中已配置好。

        ```json
        // cangjielib/src/main/cangjie/types/libohos_app_cangjie_cangjielib/oh-package.json5
        {
            "name": "libohos_app_cangjie_cangjielib.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

3. 在ArkTS模块内的oh-package.json5文件中的dependencies字段配置对仓颉静态库模块的依赖：

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "cangjielib": "../cangjielib",
            "libohos_app_cangjie_cangjielib.so": "file:../cangjielib/src/main/cangjie/types/libohos_app_cangjie_cangjielib"
            // ...
        }
    }
    ```

4. ArkTS侧使用import语法直接导入仓颉模块，并调用仓颉addNumber接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉包名的名称，该名称需要和互操作接口所在的包名一致
    import { addNumber } from "libohos_app_cangjie_cangjielib.so";

    // 调用仓颉接口
    let result = addNumber(1, 2);
    console.log(`1 + 2 = ${result}`);
    ```

### 使用 import 语法加载本地 HAR 包并调用仓颉接口

> **说明：**
>
> 假设有本地HAR包cangjielib.har中包含libohos_app_cangjie_cangjielib.so，在该so中已经实现了addNumber接口可供ArkTS侧调用。

1. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

2. 将本地HAR包cangjielib.har拷贝到ArkTS工程的libs目录下。

3. 在ArkTS侧创建libohos_app_cangjie_cangjielib.so接口声明。

    - 在types->libohos_app_cangjie_cangjielib文件夹下新建Index.d.ts文件，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libohos_app_cangjie_cangjielib/Index.d.ts
        export declare function addNumber(a: number, b: number): number;
        ```

    - 在types->libohos_app_cangjie_cangjielib文件夹下新建oh-package.json5文件，将Index.d.ts与仓颉库libohos_app_cangjie_cangjielib.so关联起来：

        ```json
        // entry/src/main/cangjie/types/libohos_app_cangjie_cangjielib/oh-package.json5
        {
            "name": "libohos_app_cangjie_cangjielib.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

4. 在ArkTS模块内的oh-package.json5文件中声明HAR包和so的根目录路径。

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "cangjielib": "file:libs/cangjielib.har",
            "libohos_app_cangjie_cangjielib.so": "file:src/main/cangjie/types/libohos_app_cangjie_cangjielib"
            // ...
        }
    }
    ```

5. ArkTS侧使用import语法直接导入仓颉模块，并调用仓颉addNumber接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉包名的名称，该名称需要和互操作接口所在的包名一致
    import { addNumber } from "libohos_app_cangjie_cangjielib.so";

    // 调用仓颉接口
    let result = addNumber(1, 2);
    console.log(`1 + 2 = ${result}`);
    ```

### 使用 import 语法加载仓颉三方库 A，且三方库 A 依赖三方库 B

> **说明：**
>
> 假设ArkTS需要加载仓颉三方库A中的returnA接口，且三方库A中的returnA接口依赖三方库B的returnB接口。

#### 方案一：通过cjpm.toml 配置三方库依赖

1. 在ArkTS工程中新建package_a和package_b目录，在package_a目录下创建a.cj和cjpm.toml文件，在package_b目录下创建b.cj和cjpm.toml文件。

    - a.cj文件

        <!-- compile -arkts_import_cangjie-example1 -->
        <!-- cfg="libpackage_b.so" -->
        ```cangjie
        // package_a/a.cj
        package package_a
        // 导入互操作库
        import kit.CangjieKit.JSModule
        import kit.CangjieKit.JSContext
        import kit.CangjieKit.JSCallInfo
        import kit.CangjieKit.JSValue
        // 导入三方库 B
        import package_b.returnB

        // 定义三方库 A 中的 returnA 接口
        public func returnA(context: JSContext, callInfo: JSCallInfo): JSValue {
            let result = "A " + returnB()
            return context.string(result).toJSValue()
        }

        // 注册该函数到JSModule中
        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["returnA"] = runtime.function(returnA).toJSValue()
        }
        ```

    - b.cj文件

        <!-- compile -arkts_import_cangjie-example1 -->
        <!-- cfg="-p package_b --output-type=dylib" -->
        ```cangjie
        // package_b/b.cj
        package package_b

        public func returnB(): String {
            return "B"
        }
        ```

    - 在三方库A的cjpm.toml的dependencies字段添加对三方库B的依赖：

        ```toml
        # package_a/cjpm.toml
        [dependencies]
          [dependencies.package_b]
            path = "../package_b"
        ```

2. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

3. 在ArkTS侧创建仓颉三方库A接口声明。

    - 在types->libpackage_a文件夹下新建Index.d.ts文件，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libpackage_a/Index.d.ts
        export declare function returnA(): string;
        ```

    - 在types->libpackage_a文件夹下新建oh-package.json5文件，将Index.d.ts与仓颉三方库A关联起来。

        ```json
        // entry/src/main/cangjie/types/libpackage_a/oh-package.json5
        {
            "name": "libpackage_a.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

4. 在ArkTS模块内的oh-package.json5文件中声明仓颉三方库A的根目录路径：

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "libpackage_a.so": "file:./src/main/cangjie/types/libpackage_a"
            // ...
        }
    }
    ```

5. 在entry模块内的cjpm.toml文件中的dependencies字段声明仓颉三方库A的路径：

    ```toml
    # entry/cjpm.toml
    [dependencies]
      [dependencies.package_a]
        path = "../package_a"
    ```

6. ArkTS侧使用import语法直接导入仓颉三方库A，并调用仓颉returnA接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉三方库的名称，该名称需要和互操作接口所在的包名一致
    import { returnA } from "libpackage_a.so";

    // 调用仓颉接口
    let result = returnA();
    console.log(`${result}`);
    ```

#### 方案二：三方库 B 作为三方库 A 的子包

1. 在ArkTS工程中新建package_a和package_a->package_b目录，在package_a目录下创建a.cj和cjpm.toml文件，在package_b目录下创建b.cj文件。

    - a.cj文件

        <!-- compile -arkts_import_cangjie-example2 -->
        <!-- cfg="libpackage_a.package_b.so" -->
        ```cangjie
        // package_a/a.cj
        package package_a
        // 导入互操作库
        import kit.CangjieKit.JSModule
        import kit.CangjieKit.JSContext
        import kit.CangjieKit.JSCallInfo
        import kit.CangjieKit.JSValue
        // 导入子包 B
        import package_a.package_b.returnB

        // 定义三方库 A 中的 returnA 接口
        public func returnA(context: JSContext, callInfo: JSCallInfo): JSValue {
            let result = "A " + returnB()
            return context.string(result).toJSValue()
        }

        // 注册该函数到JSModule中
        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["returnA"] = runtime.function(returnA).toJSValue()
        }
        ```

    - b.cj文件

        <!-- compile -arkts_import_cangjie-example2 -->
        <!-- cfg="-p package_b --output-type=dylib" -->
        ```cangjie
        // package_a/package_b/b.cj
        package package_a.package_b

        public func returnB(): String {
            return "B"
        }
        ```

2. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

3. 在ArkTS侧创建仓颉三方库A接口声明。

    - 在types->libpackage_a文件夹下新建Index.d.ts文件，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libpackage_a/Index.d.ts
        export declare function returnA(): string;
        ```

    - 在types->libpackage_a文件夹下新建oh-package.json5文件，将Index.d.ts与仓颉三方库A关联起来。

        ```json
        // entry/src/main/cangjie/types/libpackage_a/oh-package.json5
        {
            "name": "libpackage_a.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

4. 在ArkTS模块内的oh-package.json5文件中声明仓颉三方库A的根目录路径：

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "libpackage_a.so": "file:./src/main/cangjie/types/libpackage_a"
            // ...
        }
    }
    ```

5. 在entry模块内的cjpm.toml文件中的dependencies字段声明仓颉三方库A的路径：

    ```toml
    # entry/cjpm.toml
    [dependencies]
      [dependencies.package_a]
        path = "../package_a"
    ```

6. ArkTS侧使用import语法直接导入仓颉三方库A，并调用仓颉returnA接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉三方库的名称，该名称需要和互操作接口所在的包名一致
    import { returnA } from "libpackage_a.so";

    // 调用仓颉接口
    let result = returnA();
    console.log(`${result}`);
    ```

#### 方案三：三方库 B 作为一个模块，编译成 har 包

1. 在ArkTS工程中创建仓颉静态库模块package_b，详情请参见[添加仓颉静态库模块](./add_cangjie_module.md)。在模块package_b下声明returnB接口：

    <!-- compile -arkts_import_cangjie-example3 -->
    <!-- cfg="-p ohos_app_cangjie_package_b --output-type=dylib" -->
    ```cangjie
    // package_b/src/main/cangjie/index.cj
    package ohos_app_cangjie_package_b

    public func returnB(): String {
        return "B"
    }
    ```

2. 在ArkTS模块内的oh-package.json5文件中的dependencies字段配置对仓颉静态库模块package_b的依赖：

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "package_b": "../package_b",
            // ...
        }
    }
    ```

3. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

4. 在cangjie文件夹下新建package_a目录，在package_a目录下新建src->a.cj文件和cjpm.toml文件。

    - a.cj

        <!-- compile -arkts_import_cangjie-example3 -->
        <!-- cfg="libohos_app_cangjie_package_b.so" -->
        ```cangjie
        // entry/src/main/cangjie/package_a/src/a.cj

        package package_a
        // 导入互操作库
        import kit.CangjieKit.JSModule
        import kit.CangjieKit.JSContext
        import kit.CangjieKit.JSCallInfo
        import kit.CangjieKit.JSValue
        // 导入三方库 B
        import ohos_app_cangjie_package_b.returnB

        // 定义三方库 A 中的 returnA 接口
        public func returnA(context: JSContext, callInfo: JSCallInfo): JSValue {
            let result = "A " + returnB()
            return context.string(result).toJSValue()
        }

        // 注册该函数到JSModule中
        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["returnA"] = runtime.function(returnA).toJSValue()
        }
        ```

    - 在三方库A的cjpm.toml的dependencies字段添加对三方库B的依赖：

        ```toml
        # entry/src/main/cangjie/package_a/cjpm.toml
        [dependencies]
          [dependencies.ohos_app_cangjie_package_b]
            path = "../package_b"
        ```

5. 在ArkTS侧创建仓颉三方库A接口声明。

    - 在types->libpackage_a文件夹下新建Index.d.ts文件，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libpackage_a/Index.d.ts
        export declare function returnA(): string;
        ```

    - 在types->libpackage_a文件夹下新建oh-package.json5文件，将Index.d.ts与仓颉三方库A关联起来。

        ```json
        // entry/src/main/cangjie/types/libpackage_a/oh-package.json5
        {
            "name": "libpackage_a.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

6. 在ArkTS模块内的oh-package.json5文件中声明仓颉三方库A和静态库模块package_b的路径：

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "package_b": "../package_b",
            "libpackage_a.so": "file:./src/main/cangjie/types/libpackage_a"
            // ...
        }
    }
    ```

7. 在entry模块内的cjpm.toml文件中的dependencies字段声明仓颉三方库A的路径：

    ```toml
    # entry/cjpm.toml
    [dependencies]
      [dependencies.package_a]
        path = "../package_a"
    ```

8. ArkTS侧使用import语法直接导入仓颉三方库A，并调用仓颉returnA接口：

    ```typescript
    // 导入仓颉动态库，该动态库名称为仓颉三方库的名称，该名称需要和互操作接口所在的包名一致
    import { returnA } from "libpackage_a.so";

    // 调用仓颉接口
    let result = returnA();
    console.log(`${result}`);
    ```

## 方式二：使用 loadNativeModule 接口加载仓颉模块

> **说明：**
>
> loadNativeModule接口详细介绍请参考：<!--RP2-->[同步方式动态加载 native 模块](https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/arkts-utils/js-apis-load-native-module.md)<!--RP2End-->

下面为使用loadNativeModule接口加载仓颉ohos_app_cangjie_entry模块并调用addNumber函数的示例：

1. 在ArkTS工程中创建仓颉模块，详情请参见[在 ArkTS 工程中添加仓颉模块](./add_cangjie_module.md)。

2. 仓颉侧互操作接口的实现：

    - 实现互操作接口addNumber：

        <!-- compile -->
        ```cangjie
        // entry/src/main/cangjie/index.cj

        // 定义包名，该包名需要和 cjpm.toml 的 package name 保持一致
        package ohos_app_cangjie_entry

        // 导入互操作库
        import kit.CangjieKit.*

        // 定义互操作函数，该函数参数类型必须为(JSContext,JSCallInfo)，返回值类型必须为JSValue
        func addNumber(context: JSContext, callInfo: JSCallInfo): JSValue {
            // 从JSCallInfo获取参数列表
            let arg0: JSValue = callInfo[0]
            let arg1: JSValue = callInfo[1]

            // 把JSValue转换为仓颉类型
            let a: Float64 = arg0.toNumber()
            let b: Float64 = arg1.toNumber()

            // 实际仓颉函数行为
            let value = a + b

            // 把结果转换为JSValue
            let result: JSValue = context.number(value).toJSValue()

            // 返回 JSValue
            return result
        }
        // 必须注册该函数到JSModule中
        let EXPORT_MODULE = JSModule.registerModule {
            runtime, exports => exports["addNumber"] = runtime.function(addNumber).toJSValue()
        }
        ```

    - 在types->libohos_app_cangjie_entry文件夹下的Index.d.ts文件中，提供ArkTS侧接口声明：

        ```typescript
        // entry/src/main/cangjie/types/libohos_app_cangjie_entry/Index.d.ts
        export declare function addNumber(a: number, b: number): number;
        ```

    - 在types->libohos_app_cangjie_entry文件夹下的oh-package.json5文件中将Index.d.ts与仓颉模块对应的so库关联起来：

        > **说明：**
        >
        > 以下代码无须复制，创建仓颉模块以后在工程中已配置好。

        ```json
        // entry/src/main/cangjie/types/libohos_app_cangjie_entry/oh-package.json5
        {
            "name": "libohos_app_cangjie_entry.so",
            "types": "./Index.d.ts",
            "version": "1.0.0",
            "description": ""
        }
        ```

3. 在ArkTS模块内的oh-package.json5文件中的dependencies字段配置对仓颉模块对应的so库的依赖：

    > **说明：**
    >
    > 以下代码无须复制，创建仓颉模块以后在工程中已配置好。

    ```json
    // entry/oh-package.json5
    {
        "dependencies": {
            // ...
            "libohos_app_cangjie_entry.so": "file:./src/main/cangjie/types/libohos_app_cangjie_entry"
            // ...
        }
    }
    ```

4. ArkTS侧使用loadNativeModule加载libohos_app_cangjie_entry.so，调用仓颉addNumber接口：

    ```typescript
    // 使用 loadNativeModule 接口加载仓颉动态库
    let module: ESObject = loadNativeModule("libohos_app_cangjie_entry.so");

    // 调用仓颉接口
    let result: number = module.addNumber(1, 2);
    console.log(`1 + 2 = ${result}`);
    ```
