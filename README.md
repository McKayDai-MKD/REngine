# REngine

一个小型规则引擎：把业务规则写成 JavaScript 片段放在 `.rule` 文件里，C# 程序启动时加载这些文件，调用时传入参数并取回返回值。

A small rule engine for .NET: business rules are written as JavaScript snippets in `.rule` files, loaded at start-up, and evaluated with named parameters. Rules live in files, so a rule can change without recompiling the application.

## 规则文件

规则写在 `*.rule` 文件里，一个文件可以包含多个 `region`，一个 `region` 里可以有多个 `rule`：

```
#region 折扣规则
    rule default
        return 1;
    end rule

    rule A公司
        if(customerScore>=0&&customerScore<100)
            return 1;
        if(customerScore>=100&&customerScore<300)
            return 0.8;
        return 0.5;
    end rule

    rule B公司
        return 0.6;
    end rule
#endregion
```

规则体就是 JavaScript。调用时传入的参数，在规则体里可以直接当变量用（上面例子里的 `customerScore`）。找不到指定名字的规则时，会退回到同一个 `region` 里名为 `default` 的规则。

## 在 C# 里调用

```csharp
// 调用“折扣规则”这个 region 里的 default 规则，传入 customerScore
var result = REngine.InvokeAsFloat("折扣规则", REngine.CreateParameter("customerScore", 220));

// 调用“折扣规则”里名为“A公司”的规则
var result = REngine.InvokeAsFloat("折扣规则", "A公司", REngine.CreateParameter("customerScore", 220));
```

对外公开的入口是 `REngine.InvokeAsFloat`；内部的 `Engine` 还提供取整数、小数、布尔和字符串等返回值的方法。

## 配置

在应用的 `app.config` 里配置两项：

```xml
<appSettings>
  <!-- 规则文件所在目录，程序启动时读取这个目录下所有 *.rule 文件 -->
  <add key="REngine.RulefilesPath" value="rules"/>
  <!-- 设为 1 时，找不到规则就抛异常；不配置或为其他值时，退回到 default 规则 -->
  <add key="REngine.ThrowExceptionIfNotfoundRule" value="1"/>
</appSettings>
```

## 怎么跑

用 Visual Studio 打开 `Code/REngine.sln`（.NET Framework 4.0），把 `REngineTestConsole` 设为启动项目并运行。示例规则在 `REngineTestConsole/rules/` 下，共 4 个文件，控制台会依次调用并输出结果。

## 目录结构

| 路径 | 内容 |
|---|---|
| `Code/REngine/REngine.cs` | 加载规则文件、按“region.rule”的名字查找规则 |
| `Code/REngine/Engine.cs` | 执行规则：把参数注入 JavaScript 上下文，运行后取回返回值 |
| `Code/REngine/Parsers/` | 解析规则文件里的 `region` 和 `rule` |
| `Code/REngine/DefaultJavascriptGenerator.cs` | 把规则体包装成可执行的 JavaScript 函数 |

## 注意

- 规则就是可以执行的 JavaScript，只能加载可信来源的规则文件。
- 规则文件只在程序启动时加载一次，修改后需要重启程序。
- 依赖 Noesis.Javascript（JavaScript 引擎 Jurassic 的 .NET 封装），每执行 1500 次会重建一次上下文。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
