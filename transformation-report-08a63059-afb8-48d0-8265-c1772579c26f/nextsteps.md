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

Run a NuGet package restore to ensure all dependencies are resolved correctly before building:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages targeting older frameworks.

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compile-time issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types or obsolete APIs, as these can indicate subtle compatibility issues introduced during migration.

---

## 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected on the new runtime:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test output carefully. Any test failures that did not exist in the legacy project should be investigated, as they may point to behavioral differences between the old and new target frameworks.

---

## 4. Verify Data Layer Functionality

Since `Bookstore.Data` handles data access, confirm the following:

- **Database migrations**: If Entity Framework Core is in use, verify that existing migrations are compatible with the new version. Run the following to check the current migration state:

```bash
dotnet ef migrations list --project app/Bookstore.Data
```

- **Connection strings**: Confirm that connection strings in configuration files (`appsettings.json`) are correct and accessible in the new environment.
- **Schema integrity**: Run the application against a development or staging database and verify that reads and writes function as expected.

---

## 5. Validate the Web Application

Start the `Bookstore.Web` project locally and perform manual or automated smoke testing:

```bash
dotnet run --project app/Bookstore.Web --configuration Release
```

Check the following:

- All routes resolve correctly and return expected responses.
- Authentication and authorization flows work as intended.
- Static assets are served correctly.
- Any middleware that was present in the legacy project has an equivalent in the new pipeline.

Pay particular attention to any ASP.NET Core middleware or configuration that may have changed behavior between framework versions.

---

## 6. Review the CDK Project

If `Bookstore.Cdk` is used for infrastructure provisioning, review its configuration to ensure it reflects the correct runtime targets and any environment-specific settings that apply to the migrated application.

---

## 7. Review Target Framework References

Open each `.csproj` file and confirm that the `<TargetFramework>` element is set to the intended version (e.g., `net8.0`). Ensure no projects are still referencing `netcoreapp` or `net4x` target monikers unintentionally.

---

## 8. Check for Removed or Changed APIs

Use the .NET Upgrade Assistant compatibility analyzer or review the [.NET breaking changes documentation](https://learn.microsoft.com/en-us/dotnet/core/compatibility/) for the specific version you have migrated to. Focus on areas such as:

- `System.Web` replacements
- Configuration API changes
- Serialization behavior differences (`System.Text.Json` vs `Newtonsoft.Json`)

---

## 9. Publish the Application

Once validation is complete, publish the application to confirm the output is correct:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Review the contents of the `./publish` directory to ensure all required files, assets, and dependencies are present before deploying to the target environment.