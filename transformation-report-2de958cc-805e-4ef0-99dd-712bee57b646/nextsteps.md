# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run the following command from the root of the solution to ensure all NuGet packages are restored correctly:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages targeting older frameworks.

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Ensure the build completes with zero errors and review any warnings, particularly those related to nullable reference types or obsolete APIs, as these may indicate areas that need attention.

---

## 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected after the migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated to determine whether the failure is due to a migration issue or a pre-existing problem.

---

## 4. Validate the Data Layer

Since `Bookstore.Data` handles data access, verify the following:

- **Database provider compatibility**: Confirm that the database provider (e.g., Entity Framework Core) is targeting a version compatible with the new .NET target framework.
- **Connection strings**: Ensure connection strings in configuration files (e.g., `appsettings.json`) are correct and accessible in the new environment.
- **Migrations**: If using Entity Framework Core, verify that existing migrations are intact and apply them against a test database:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj
```

---

## 5. Validate the Web Application

Run the `Bookstore.Web` project locally to confirm it starts and functions correctly:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Check the following:

- The application starts without runtime exceptions.
- All routes and pages load as expected.
- Any static assets are served correctly.
- Authentication or session handling, if present, works as intended.

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Verify the following:

- All CDK construct library packages are compatible with the current .NET version.
- Review any hardcoded environment values or resource configurations that may need to be updated for the target deployment environment.

---

## 7. Review Configuration Files

Check all environment-specific configuration files across the projects:

- `appsettings.json` and `appsettings.Production.json` in `Bookstore.Web`
- Any `.env` or secrets files used locally

Ensure sensitive values are not committed to source control and are managed through environment variables or a secrets manager.

---

## 8. Check Target Framework Consistency

Verify that all projects in the solution are targeting the same or compatible .NET versions by inspecting each `.csproj` file. Look for the `<TargetFramework>` element and confirm alignment across projects:

```xml
<TargetFramework>net8.0</TargetFramework>
```

Inconsistent target frameworks can cause runtime issues even when the build succeeds.

---

## 9. Perform an End-to-End Smoke Test

Once the application is running locally, perform a manual walkthrough of the core user flows, such as:

- Browsing the bookstore catalog
- Viewing book details
- Any checkout or account-related functionality

This confirms that the integration between `Bookstore.Web`, `Bookstore.Domain`, and `Bookstore.Data` is functioning correctly at runtime.