# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.2.1] - 2026-12-01

### Added
- **IRI API v2 Support & Version Discovery**: Added dual-SDK support for `amsc-iri` (v1) and `amsc-iri-v2` (v2) with versioned service client adapters (`_v1`, `_v2`) and a `VersionProber` for automated endpoint version probing and selection.
- **AmSC RIG Gateway Support**: Introduced the `AMSC_RIG` service type and `RigServiceClient` with `/ready` endpoint probing and caching. `Client` automatically expands a RIG gateway entry into per-facility `IriServiceClient` instances named `<shorthand>-rig`, while preserving precedence for direct `AMSC_IRI` entries on name collisions.
- **Configurable `path_prefix` for Bare-Path Facilities**: Added a `path_prefix` credential option (default `/api`) and an `ApiClient` path-rewriting shim so facilities advertising `/vN/...` paths without an `/api/` prefix work transparently across direct and RIG-proxied clients.
- **PAT-Based Authentication via `pat_file`**: Added support for loading Personal Access Tokens from a file via the `pat_file` credential option, documented in `README.md` and `examples/client/credentials-template.yml`.
- **Structural Capability Resolution & Diagnostics**: Added a configurable capability-resolution ladder (declared, resource name, resource group) in `normalize_discovery` with provenance tracking on `ResourceBase.capability_source`, identifier normalization (URN/bare tokens, hyphens/underscores, case), and `Facility.explain_project_resources()` to diagnose unresolved project-resource linkage.

### Changed
- **Versioned IRI Filesystem Architecture**: Reorganized IRI filesystem implementations into `amscrot.serviceclient.amsc_iri` (`IriFilesystemBase`, `IriFilesystemV1`, `IriFilesystemV2`) wired directly to the versioned IRI service clients, leaving `amscrot.serviceclient.filesystem` to export `FilesystemInterface` and `FilesystemError`.
- **IRI SDK Dependencies**: Pinned `amsc-iri==1.2.0` and added `amsc-iri-v2==1.0.0` in `pyproject.toml` and `uv.lock`.
- **Enhanced Error & Task Diagnostics**: Pretty-printed JSON response bodies on IRI API exceptions and included task `result`/`error`/`message` details in `FilesystemError` messages when asynchronous filesystem tasks fail or are canceled.
- **Example Discovery & Submission Script**: Updated `examples/client/discover_and_submit_iri.py` with site selection, dynamic paths, site-specific defaults for ESnet sites, and general usability improvements.

### Fixed
- **Relative `stdout`/`stderr`/`stdin` Path Resolution**: Resolved relative `stdout_path`, `stderr_path`, and `stdin_path` values against the job working `directory` during both job submission and log download to handle implementation variability across IRI endpoints.
- **Project Homepage Metadata**: Updated the `Homepage` URL in `pyproject.toml` and `airflow/pyproject.toml` to point to `https://github.com/doe-iri/iri-facility-api-toolkit`.
- **IRI Status Test Stability**: Pinned `api_version=1` in IRI service client status unit tests.

## [v1.2.0] - 2026-06-30

### Added
- **Direct Job Lookup on `Resource`**: Added `Resource.job(job_id)` to obtain a job handle by ID for status refresh or cancellation without listing all jobs on the resource.
- **Native IRI JobSpec Passthrough**: Added the ability to pass a native `IriJobSpec` object directly into the `Job` constructor (`job_spec` parameter), bypassing generic `JobSpec` translation.
- **In-Memory File Uploads**: Supported uploading in-memory bytes/data streams directly via the remote filesystem interface without requiring writing to local files first.
- **Historical Job Reads**: Exposed a `historical` parameter on the facility client/resource `jobs()` methods to fetch jobs that are no longer in the active scheduler queue.
- **Discovery Metadata Normalization**: Added support for converting raw native discovery items to structured, strongly-typed model hierarchies (e.g. `Facility`, `Project`, `ProjectAllocation`, `UserAllocation`, `Compute`, `Storage`, `Network`, `Allocation`).
- **Discovery Metadata Caching & `session.metadata`**: Introduced a local, TTL-based file cache (`DiscoveryCache`) under `~/.amscrot/metadata/discovery/` and exposed a convenience `session.metadata()` method to query cache-backed (or live) service client discovery information in both native and normalized formats.
- **`uv` Package & Dependency Support**: Reorganized project metadata to move all dependencies from `requirements.txt` to standard PEP 621 dependencies/extras in `pyproject.toml` with `uv` package manager lockfile support.

### Changed
- **First-Class Job `resource_id`**: Promoted `resource_id` to a first-class parameter in the `Job` constructor. The IRI service client now reads it directly from the job object instead of extracting it from `job_spec.attributes`.
- **Lean Dependency Isolation**: Guarded heavy external optional imports (such as `kubernetes`, `sense`, and `paramiko`) so that the core package can be installed, imported, and tested cleanly without requiring optional extras.

## [v1.1.0] - 2026-06-05

- Last stable release with legacy `JobSpec.attributes` resource ID parsing.
