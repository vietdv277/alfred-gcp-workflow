# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Alfred workflow for Google Cloud Platform (GCP) that enables fuzzy searching across 250+ GCP services and live resource search across 20+ services. Built with Go 1.22.4 and the AwGo library for Alfred integration.

## Build and Development Commands

```bash
# Build the workflow binary
make build
# or
go build -o run

# Create a release build
make release

# Build for development (output to custom name)
go build -o alfred-gcp-workflow
```

**Development workflow:**
1. Build the binary: `go build -o alfred-gcp-workflow`
2. Open Alfred GCP Workflow settings in Alfred
3. Click on the Script Filter block
4. Update the script path to point to your built binary

## Architecture

The codebase follows a hierarchical orchestration pattern with these key components:

### Core Flow (main.go → cmd → orchestrator)

1. **main.go**: Entry point that:
   - Embeds services.yml and regions.yml using Go embed
   - Initializes workflow, logging, and config
   - Creates and runs the Runner

2. **cmd/runner.go**: Command runner that:
   - Parses command-line flags (`--query`, `--rebuild-cache`)
   - Rewires magic queries (for Alfred's Magic Actions)
   - Delegates to orchestrator

3. **orchestrator/**: Core routing engine with handler chain:
   - **PreFlight**: Validates gcloud binary path exists
   - **Context**: Shared state across handlers (workflow, services, active config, parsed query)
   - **Handlers**: Intent, Config, Region, Home, Service, SubService, Fallback, Error
   - Query routing based on parsed query type (home, config override @, region override $, service, subservice)

### Service Hierarchy (services/)

- **Service struct**: Represents GCP services with parent/child relationships
  - Parent services: Top-level GCP services (e.g., "compute")
  - Child services: Subservices (e.g., "instances" under "compute")
- **services.yml**: YAML definition of all services (should be sorted alphabetically by ID)
- Service URLs use Go templates with gcloud.Config fields (Project, Region, Zone)

### Query Parsing (parser/)

The parser extracts structured data from user queries:
- **Intent queries**: Special commands like "gcloud-path"
- **Config overrides**: `@config-name` to select different gcloud config
- **Region overrides**: `$region-name` to select specific region
- **Service/SubService**: First word(s) match service hierarchy
- **RemainingQuery**: Fuzzy search within results

Example: `compute instances @prod $us-west1 my-vm` parses to:
- Service: compute
- SubService: instances
- Config: prod
- Region: us-west1
- RemainingQuery: my-vm

### GCloud Wrappers (gcloud/)

Each file defines:
- Command builders for gcloud CLI invocations
- DTOs (Data Transfer Objects) for unmarshalling gcloud JSON output
- Helper functions (e.g., GetActiveConfig, GetAllConfigs, GetAllRegions)

Key files:
- **cmd.go**: Base command execution utilities
- **config.go**: gcloud configuration management
- **region.go**: Region validation and filtering
- **url.go**: GCP Console URL generation
- Individual service files (compute.go, storage.go, etc.)

### Resource Searchers (searchers/)

Implements live resource search for GCP resources:

- **searcher.go**: Registry pattern with service_id/subservice_id keys
  - Example keys: "compute/instances", "storage/buckets", "iam/serviceaccounts"
- **Searcher interface**: `Search(wf, svc, config, pq) error`
- Each searcher package contains:
  - DTO structs for gcloud command output
  - Searcher implementation with Search method
  - Resource-specific formatting logic

**To add a new searcher:**
1. Create gcloud command wrapper in `gcloud/[service].go`
2. Create searcher package in `searchers/[service]/`
3. Implement Searcher interface
4. Register in `searchers/searcher.go` GetDefaultRegistry()
5. Update services.yml with new subservice

### Workflow Utilities (workflow/)

- **config/**: Manages workflow configuration (gcloud binary path)
- **log/**: Logging wrapper for AwGo
- **resource/**: Alfred item builders, spinners, resource formatters
- **arg/**: Command-line argument structs
- **env/**: Environment variable helpers (e.g., cache TTL)

## Key Design Patterns

### Services Definition (services.yml)

Services are hierarchical with parent/child relationships:
- Services with SubServices show 🗂️ in subtitle
- Subservices with searchers show 🔍⚡️ in subtitle
- Keep services sorted alphabetically by ID using: `yq '.|= sort_by(.id)' services.yml > tmp.yml && mv tmp.yml services.yml`

### Region Support

Not all resources support all regions:
- Searchers validate region support before calling gcloud
- Some resources are global (snapshots, templates, Pub/Sub)
- Region is stored in gcloud.Config and passed through context

### Caching

- Default cache TTL: 7 days
- Configurable via `ALFRED_GCP_WORKFLOW_CACHE_TTL_SECONDS` environment variable
- Cache managed by AwGo library
- Rebuild cache with `--rebuild-cache` flag

### Magic Actions

Uses AwGo Magic Actions for workflow tools:
- Clear cache
- View logs
- Reset internal data
- Triggered by special prefix (defined in orchestrator.MagicPrefix)

## Important Files

- **services.yml**: Defines all GCP services and subservices (keep sorted!)
- **regions.yml**: GCP region definitions
- **info.plist**: Alfred workflow metadata
- **icon.png**: Workflow icon
- **tools/release.sh**: Release build script

## Dependencies

- **github.com/deanishe/awgo**: Alfred workflow library (core dependency)
- **gopkg.in/ini.v1**: INI file parsing (for gcloud configs)
- **gopkg.in/yaml.v2**: YAML parsing (for services/regions)

## Development Notes

- No tests currently exist in the codebase
- The workflow uses the user's local gcloud CLI - never handles credentials directly
- Only non-sensitive data is cached (project names, regions, resource names)
- Fuzzy matching powered by AwGo's fuzzy package
- All gcloud commands are executed via shell, parsing JSON output
