# 第三方组件声明 NOTICE（v0.3）

> 本文件随 BimAngle 系列软件、NuGet SDK 程序包及示例代码仓库一并分发。
> 英文版见 `NOTICE.md`。本文件为**权利归属与许可来源声明**，不授予任何权利；各组件的使用条件以其权利人公布的许可条款为准。
> 文档状态：v0.3 · 2026-11-18 · 正式发布版。

## 1. 我方软件

BimAngle Engine、BimAngle Engine Express、BimAngle Author、BimAngle Cloud、BimAngle Browser 及其 SDK 程序库、文档与示例代码：

- 著作权 © 2017-2026 洛阳毕安格网络科技有限公司（`Luoyang BimAngle Network Technology Co., Ltd.`）。保留所有权利。
- 使用条件见《毕安格软件许可协议》（`LICENSE-zh-CN.md` / `LICENSE.md`）；示例代码见《BimAngle 示例代码许可》；数据处理见附件 C（`PRIVACY-zh-CN.md` / `PRIVACY.md`）。
- 本 NOTICE 的任何内容均不得解释为对上述软件授予开源许可或放弃权利。

## 2. 宿主软件与平台（由用户自行取得授权）

| 组件 | 权利人 | 关联模块 | 说明 |
|---|---|---|---|
| Autodesk Revit 及 Revit API | Autodesk, Inc. | BimAngle Engine RVT / Express RVT | RVT 模块以 Revit 插件形式运行，须持有有效的 Revit 许可并遵守 Autodesk 许可条款 |
| Autodesk Navisworks 及 API | Autodesk, Inc. | BimAngle Engine NW / Express NW | NW 模块以 Navisworks 插件形式运行，同上 |
| Bentley MicroStation CE | Bentley Systems, Incorporated | BimAngle Engine DGN / Express DGN | DGN 模块以 MicroStation 插件形式运行，须遵守 Bentley 许可条款 |
| SketchUp 及相关格式库 | 各自权利人 | BimAngle Engine SKP / Express SKP | 相关依赖的授权由用户自行评估 |
| Microsoft .NET Framework | Microsoft Corporation | 全部 .NET 组件 | 运行时依赖，适用 Microsoft 相应许可 |
| NuGet 包依赖 | 各自权利人 | SDK 与示例项目 | 以各包自身许可为准，随包提供的许可文件优先 |

**注意**：以服务端方式为不特定对象提供模型转换服务时，宿主软件许可可能对使用场景另有限制，请自行向相应权利人确认。

## 3. 浏览器端查看组件（BimAngle Browser 内置）

| 组件 | 权利人 | 许可 | 用途 |
|---|---|---|---|
| Autodesk Forge Viewer v3.11 | Autodesk, Inc. | 专有许可，使用条件以 Autodesk 公布的适用条款为准 | 加载 SVF / F2D 轻量化数据（第三方 WebGL 脚本库） |
| three.js | three.js contributors | MIT License | 加载 glTF / glb 数据 |
| CesiumJS | Cesium GS, Inc. 及贡献者 | Apache License 2.0 | 加载 3D Tiles 数据 |

**关于 Autodesk Forge Viewer v3.11**：该脚本库为 Autodesk 专有许可组件，权利归 Autodesk 所有；我方不授予其使用权，使用条件以 Autodesk 公布的许可条款为准，请自行评估并取得必要授权。

**MIT License / Apache License 2.0**：相应组件的许可全文可在其官方仓库获取；本 NOTICE 不替代该等许可文本。使用、修改或再分发上述开源组件时，应保留其版权声明与许可文本。

## 4. 其他随产品提供的组件

| 组件 | 权利人 | 说明 |
|---|---|---|
| BimAngle Browser 内置查看组件 | 各自权利人 | 即第 3 节所列三项；具体版本以随产品附带的文件及其自带许可声明为准。如另随附 Web 服务器或浏览器运行时，其清单与许可标识以安装目录内相应组件的许可文件为准 |
| SDK 程序包的第三方依赖 | 各自权利人 | 以各包内的 nuspec、NOTICE 及随附的第三方依赖清单为准；发布时由构建流程自动生成该清单，避免遗漏 |
| 图像处理、压缩与几何处理依赖 | 各自权利人 | 同上，以各包实际依赖清单为准 |

## 5. 商标

Autodesk、Revit、Navisworks、Forge、APS、Bentley、MicroStation、SketchUp、Cesium、three.js、NuGet、Microsoft、.NET 等名称与标识，归各自权利人所有。本 NOTICE 不构成商标授权，亦不表示存在代理、隶属或背书关系。

## 6. 名称说明

本文件中的第三方组件名称按各权利人公布的法定名称列示（含历史上使用过的名称与版本），用于准确标识权利归属；产品文档与营销材料中可能使用通用称谓，两者指代同一组件时，就法律识别以本文件为准。
