# CLAUDE.md — AI Assistant Guide for dotnet-app

## Project Overview

This is an ASP.NET Core 8.0 Web API application built as a workshop/demo project for Red Hat OpenShift deployment. It uses a GitOps workflow with ArgoCD and Tekton CI/CD pipelines, deployed to Kubernetes via Helm charts.

## Repository Structure

```
dotnet-app/
├── my-app.Service/              # Main ASP.NET Core Web API project
│   ├── Controllers/
│   │   └── HelloController.cs   # API controller with /hello/hello endpoint
│   ├── Program.cs               # Entry point, minimal hosting, route config
│   ├── Startup.cs               # Legacy startup class (redundant with Program.cs)
│   ├── my-app.Service.csproj    # Project file (.NET 8.0)
│   ├── appsettings.json         # Production configuration
│   ├── appsettings.Development.json
│   └── my-app.Service.http      # REST client test file
├── GitOps/                      # Kubernetes/ArgoCD deployment manifests
│   ├── Argo-App.yaml            # ArgoCD Application definition
│   ├── PipelineRun.yaml         # Tekton pipeline run definition
│   └── values.yaml              # Helm chart values
├── template/                    # Pipeline templates with placeholder variables
│   └── PipelineRun.yaml
├── Containerfile                # Multi-stage Docker build (Red Hat UBI8 base)
├── dotnet-app.sln               # Visual Studio solution file
├── init_env.sh                  # Workshop environment setup script
├── start_pipeline.sh            # Tekton pipeline execution script
└── .gitignore
```

## Tech Stack

- **Runtime:** .NET 8.0
- **Framework:** ASP.NET Core Web API (minimal hosting model)
- **API Docs:** Swagger/OpenAPI via Swashbuckle.AspNetCore 6.2.3
- **Container Base:** Red Hat UBI8 (`registry.access.redhat.com/ubi8/dotnet-80`)
- **Orchestration:** Kubernetes / OpenShift
- **GitOps:** ArgoCD
- **CI/CD:** Tekton Pipelines
- **Config Management:** Helm
- **Container Registry:** GitHub Container Registry (ghcr.io)

## Build & Run Commands

```bash
# Restore dependencies
dotnet restore dotnet-app.sln

# Build the project
dotnet build dotnet-app.sln

# Run the application (listens on port 8080 by default)
dotnet run --project my-app.Service/my-app.Service.csproj

# Publish a release build
dotnet publish my-app.Service/my-app.Service.csproj -c Release -o out

# Build container image
podman build -f Containerfile -t dotnet-app .
```

## API Endpoints

| Method | Route           | Response            | Source                    |
|--------|-----------------|---------------------|---------------------------|
| GET    | `/hello`        | `Hello, RedHat!`    | Program.cs (minimal API)  |
| GET    | `/hello/hello`  | `Hello, World!`     | HelloController.cs        |
| GET    | `/swagger`      | Swagger UI          | Swashbuckle middleware    |

Note: The controller route resolves to `/hello/hello` because the controller route is `[Route("[controller]")]` (which maps to "hello") plus the action route `[Route("hello")]`.

## Key Configuration

- **Port:** Configured via `PORT` environment variable, defaults to `8080`
- **Swagger:** Always enabled (no environment check)
- **Nullable reference types:** Enabled
- **Implicit usings:** Enabled
- **Root namespace:** `my_app.Service` (underscores due to hyphens in project name)

## Project Conventions

### Code Style
- C# with nullable reference types enabled
- ASP.NET Core minimal hosting model in Program.cs
- Controller classes use `[ApiController]` attribute and `[Route("[controller]")]` routing
- Action methods prefixed with HTTP verb (e.g., `GetHello`)
- PascalCase for public members, standard C# conventions

### Namespace
- Root namespace: `my_app.Service`
- Controllers: `my_app.Service.Controllers`

### Architecture
- Single-project solution (no separate library or test projects)
- Minimal API routes defined directly in Program.cs
- Controller-based routes in Controllers/ directory
- No repository pattern, no service layer — kept deliberately simple

## Deployment Workflow

1. **Code changes** are committed to git
2. **Tekton pipeline** (`start_pipeline.sh`) builds the container image, pushes to GHCR
3. **Image tag** in `GitOps/values.yaml` is updated and committed
4. **ArgoCD** syncs the new state to the OpenShift cluster automatically

### Container Details
- Multi-stage build using Red Hat UBI8 .NET 8 images
- Runs as non-root user (UID 1001)
- Exposes port 8080

## Files to Never Commit

These are in `.gitignore` and should stay excluded:
- `*/bin`, `*/obj`, `*/out` — .NET build artifacts
- `env_vars.sh` — Contains sensitive environment variables (credentials, tokens)
- `.fake` — FAKE build tool cache
- `details` — Local configuration

## Testing

There are no automated test projects in this solution. Testing is done manually via:
- The `.http` file in `my-app.Service/my-app.Service.http` (VS Code REST client)
- Swagger UI at `/swagger/index.html`

## Known Issues

1. **Redundant Startup.cs:** The `Startup.cs` file is not referenced by `Program.cs` and has no effect at runtime. Program.cs uses the modern minimal hosting model directly.
2. **Stale .http file:** The REST client file references `/weatherforecast/` which does not exist.
