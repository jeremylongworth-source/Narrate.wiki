# Getting started

Build the Windows desktop app from a checkout of [Narrate](https://github.com/jeremylongworth-source/Narrate). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/ReportForge.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\ReportForge.Desktop.exe
```

Keep the published folder together. Set `REPORTFORGE_PYTHON` to a full Python executable path if Python is outside your PATH.

In the desktop app, press **F1** and choose **Load example** to open the bundled sample files.

Follow [build and verify a report](Build-and-Verify) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Narrate#readme) lists tests that run without research archives.
