# Third-party notices

FCS includes the following open source software. Each component is used under the license named here; the full
license texts are linked.

| Component | License | Copyright / source |
|---|---|---|
| MoreFortniteReplayDecompression (fork of FortniteReplayDecompressor) | MIT | Copyright (c) 2020-2026 Shiqan – https://github.com/Shiqan/FortniteReplayDecompressor |
| Velopack | MIT | Copyright © 2021 Caelan Sayler, © 2024 Velopack Ltd. – https://github.com/velopack/velopack |
| Refit | MIT | .NET Foundation and Contributors – https://github.com/reactiveui/refit |
| ReactiveUI.Primitives / ReactiveUI.Disposables | MIT | .NET Foundation and Contributors – https://github.com/reactiveui |
| .NET MAUI, ASP.NET Core Components, Microsoft.Data.Sqlite, Microsoft.Extensions.*, Microsoft.IO.RecyclableMemoryStream | MIT | Microsoft Corporation / .NET Foundation – https://github.com/dotnet |
| SQLitePCLRaw | Apache-2.0 | Copyright Eric Sink – https://github.com/ericsink/SQLitePCL.raw |
| SQLite | Public domain | https://sqlite.org/copyright.html |
| Bootstrap 5.3.3 | MIT | Copyright 2011-2024 The Bootstrap Authors – https://github.com/twbs/bootstrap |

## License texts

- MIT: https://opensource.org/license/mit
- Apache-2.0: https://www.apache.org/licenses/LICENSE-2.0

## Oodle

Replays are decompressed with Oodle (Copyright Epic Games, Inc. / RAD Game Tools). Oodle is **not** part of the
installer: the app loads `oodle-data-shared.dll` at runtime (built from Unreal Engine by
https://github.com/WorkingRobot/OodleUE, provided by the FCS server and checked against a fixed SHA-256). Its use is
subject to Epic's terms (Unreal Engine EULA).
