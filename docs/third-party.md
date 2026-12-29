# 依赖组件与许可声明

本项目的运行时依赖如下，均按其各自许可证使用；版权归各自作者所有，许可证全文见对应 NuGet 包内的 LICENSE 或所列项目主页。

## 运行时依赖

| 组件 | 版本 | 许可证 | 用途 |
| --- | --- | --- | --- |
| Newtonsoft.Json | 13.0.1 | MIT | 配置与报文序列化 |
| S7netplus (S7.Net) | 0.20.0 | MIT | 西门子 S7 通讯 |
| FluentModbus | 5.3.2 | MIT | Modbus TCP / RTU |
| OPCFoundation.NetStandard.Opc.Ua.* | 1.5.378.196 | OPC Foundation MIT | OPC UA 通道（调试用） |
| MySqlConnector | 2.3.7 | MIT | MySQL 访问 |
| Microsoft.Data.Sqlite 系列 | 7.0.5 | MIT | SQLite 访问 |
| SQLitePCLRaw 系列 | 2.1.4 | Apache-2.0（SQLite 内核公有领域） | SQLite 引擎绑定 |
| Microsoft.Owin / Owin.Hosting / Owin.Host.HttpListener | 4.2.3 / 1.0 | Apache-2.0 | Web API 承载 |
| Microsoft.AspNet.WebApi.Core / Client / Owin | 5.3.0 / 6.0.0 | Apache-2.0 | 对外接口 |
| Swashbuckle.Core | 5.6.0 | BSD-3-Clause | 接口文档 |
| Microsoft.Extensions.DependencyInjection | 11.0.0 | MIT | 依赖注入 |
| BouncyCastle.Cryptography | 2.5.1 | MIT | OPC UA 证书 |

完整清单（含 BCL 补充包与仅编译期组件）见源码仓库内的 `第三方组件与许可.md`。

## 已移除

| 组件 | 原版本 | 许可证 | 说明 |
| --- | --- | --- | --- |
| EPPlus | 4.5.3.3 | LGPL-3.0 | 已移除。告警 / 组盘记录 / 操作审计三处 xlsx 导出改为自研 `XlsxExport`（直接生成 OpenXML 包，零第三方依赖），不再需要履行 LGPL 分发义务 |

## 自有代码

界面框架（主题窗体、顶栏、圆角、深色滚动条、树滚动宿主）、协议业务层封装、调度与库位规则、权限体系、xlsx 导出均为本项目自行实现，不含第三方源码。图像处理仅用 .NET 自带 GDI+。

## 说明

本仓库为展示仓，不含二进制与源码；上述声明供技术交流时说明依赖合规性。
本程序不含 GPL / AGPL / LGPL 组件，分发时无需开源自有代码。
