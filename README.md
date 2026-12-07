# PillerinPyörittäjä

Local-first daily reminder and inventory tracker for Android built with .NET 9 MAUI Blazor Hybrid. My first mobile app, built end-to-end and published on Google Play.

## Design

All user data stays on the device with no dependency on third-party cloud platforms. The optional backup and sync server is built to run self-hosted on your own hardware or a standard VM, sized to what the workload actually needs rather than defaulting to managed cloud services.

## Solution Structure

- `MauiBlazorHybrid`: Android client app (.NET 9 MAUI Blazor Hybrid)
- `MauiBlazorHybrid.Core`: Shared domain models and business logic
- `MauiBlazorHybrid.Core.Tests`: Unit tests for core logic
- `MauiBlazorHybrid.BackupServer`: Optional self-hosted backup/sync server
- `MauiBlazorHybrid.BackupServer.Tests`: Unit tests for the backup server

## Build & Test

```bash
dotnet test PillerinPyörittäjä.sln
```
