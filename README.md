## License

> ⚠️ **This repository is NOT open source.** The code here is SDK integration sample code governed by the separate *BimAngle Sample Code License*; it is not licensed under MIT, Apache or any other open-source license. See [LICENSE.md](LICENSE.md) ([中文](LICENSE-zh-CN.md)).

- This repository contains UI-layer and integration examples only. It contains **no core conversion engine source code and no SDK binaries**. SDK libraries are obtained separately via NuGet (`Bimangle.ForgeEngine.*`) and are governed by the *BimAngle Software License Agreement*.
- **If you hold any valid license issued by us** — group/self-issued, long- or short-term electronic license, USBKEY, code-signing certificate license, account-based license, or any other form, regardless of duration or module bundle (**excluding trial/evaluation licenses**) — you may use the sample code (including modifications) commercially and compile, copy and **distribute it to end users** as part of your own product, with no additional fee or separate permission.
- **Without a valid license**: internal, non-commercial evaluation and learning only; no production or commercial use, and no distribution of the sample code or derivative portions to third parties.
- In all cases, do not remove or circumvent license validation or company identifiers embedded in the SDK, and do not use this repository to redistribute SDK binaries.
- Third-party components and host applications used by the samples (Autodesk Revit / Navisworks, Bentley MicroStation, etc.) are subject to their own licenses; see [NOTICE.md](NOTICE.md).

To purchase a license or for enquiries: liuyongsheng@msn.com | bimangle.com, bimangle.cn

## 许可与授权 / License

> ⚠️ **本仓库不是开源项目。** 仓库中的代码为 SDK 集成示例代码，受独立的《BimAngle 示例代码许可》约束，未采用 MIT / Apache 等开源许可。详见 [LICENSE-zh-CN.md](LICENSE-zh-CN.md)（[English](LICENSE.md)）。

- 本仓库仅包含界面层与集成示例，**不包含核心转换引擎源码，也不包含 SDK 二进制程序库**。SDK 程序库通过 NuGet（`Bimangle.ForgeEngine.*`）单独获取，其使用受《毕安格软件许可协议》约束。
- **持有我方签发的任一有效授权**（集团/自主授权、长期或短期电子授权、USBKEY、代码签名证书授权、账户授权等，不限形式与期限；**试用/评测授权除外**）时：允许将示例代码（含修改）用于商业目的，并作为自有产品的组成部分编译、复制与**分发给最终用户**，无需额外费用或另行申请。
- **未持有有效授权时**：仅限内部、非商业的评估与学习；不得用于生产或商业项目，不得向第三方分发示例代码或其衍生部分。
- 无论是否持有授权，均不得移除或绕过 SDK 内置的授权校验与公司标识，不得把本仓库用作 SDK 二进制的再分发渠道。
- 示例项目依赖的第三方组件与宿主软件（Autodesk Revit / Navisworks、Bentley MicroStation 等）适用各自许可，清单见 [NOTICE-zh-CN.md](NOTICE-zh-CN.md)。

购买授权或咨询：liuyongsheng@msn.com ｜ bimangle.com、bimangle.cn

## What is BimAngle Engine SDK?

BimAngle Engine can export your model to other formats, such as **Autodesk Forge Viewer SVF/F2D**, **glTF/glb**, **Cesium 3D Tiles**, etc. No need to rely on other online services, can be run offline.

BimAngle Engine has six versions so far, namely **RVT**, **NW** ,**DWG**, **DGN**, **SKP** and **3DXML**.

#### BimAngle Engine RVT
The runtime environment is **Autodesk Revit** addin, support Autodesk Revit 2014-2025.

#### BimAngle Engine NW
The runtime environment is **Autodesk Navisworks** addin, support Autodesk Navisworks Manager 2014-2025.

#### BimAngle Engine DWG
For *.dwg(AutoCAD drawing), no other software dependencies are required.

#### BimAngle Engine DGN
The runtime environment is **Bentley MicroStation CE** addin.

#### BimAngle Engine SKP
For *.skp(SketchUp model), no other software dependencies are required.

#### BimAngle Engine 3DXML
For *.3dxml, no other software dependencies are required.

## Quick start

* Clone or download this repository
* Depending on the version you choose, use **Visual Studio 2022** to open the corresponding solution file(*.sln)
* Copy all nuget scripts from **NugetCommands.txt**, paste to VS2022 **(Menu)Tools** -> **NuGet Package Manager** -> **Package Manager Console**, and run these nuget scripts, this step will ensure the "BimAngle Engine SDK" available
* Rebuild the solution
* for BimAngle Engine **RVT**, run Revit and load model, you can find export button in toolbar.
* for BimAngle Engine **NW**, run Navisworks and load model, you can find export button in toolbar.
* for BimAngle Engine **DWG**, just run it
* for BimAngle Engine **DGN**, run MicroStation CE and load model, you can find export button in toolbar.
* for BimAngle Engine **SKP**, just run it
* for BimAngle Engine **3DXML**, just run it

## How to purchase licenses? / 如何购买授权？
See the [License](#license) section above (中文见上方「许可与授权」). To purchase a license or for enquiries: liuyongsheng@msn.com | bimangle.com, bimangle.cn


