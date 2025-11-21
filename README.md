LibraryManagementSystem
=====================

This repository is a Windows Forms .NET Framework 4.7.2 application. The project targets .NET Framework and therefore must be built on Windows (or in CI that provides the .NET Framework Developer Pack).

Quick actions to verify build
-----------------------------

1) Run CI on GitHub
- Push your branch to GitHub and open a pull request (or push to `main`/`master`).
- The included workflow at `.github/workflows/windows-build.yml` runs on `windows-latest`, installs the .NET Framework 4.7.2 Developer Pack and Visual Studio Build Tools via Chocolatey, then runs `msbuild` on the solution.

2) Build locally on Windows
- Install the .NET Framework 4.7.2 Developer Pack (Developer Pack / Targeting Pack). Download from Microsoft or use Chocolatey.
- Install Visual Studio or Visual Studio Build Tools (msbuild). Using Chocolatey:

```powershell
choco install netfxdevpack472 -y
choco install visualstudio2022buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.MSBuildTools"
msbuild LibraryManagementSystem.sln /p:Configuration=Release /m
```

3) Retargeting to .NET 6+ (optional)
- If you want to build on macOS or Linux, you can retarget the project to `net6.0-windows` or `net7.0-windows` and enable `UseWindowsForms` in the project file. Note: a WinForms app still only runs on Windows; retargeting allows using the `dotnet` SDK for builds on non-Windows platforms but may require code adjustments.

What I changed
---------------
- Fixed a syntax error in `LibraryManagementSystem/LibraryManagementSystem/Models/Book.cs` (removed an extra `}`).
- Added CI workflow `.github/workflows/windows-build.yml` to build on a Windows runner.
- Added this `README.md` with verification instructions.

If you'd like, I can:
- Prepare a branch with further fixes and instructions to push,
- Attempt a safe retarget to `net6.0-windows` and run a local `dotnet build` to validate (note: WinForms won't run on macOS), or
- Walk you step-by-step through building on a Windows machine.

Tell me which you'd like next.