# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2025-11-14

### Added

- Basic extensible framework with connection module and client entrypoint
  - `SonarConnection` class for handling HMAC-based authentication with Sonar API
  - `SonarClient` class as the main entry point for API interactions
  - Support for connection pooling, retry logic, and timeout configuration
  - Automatic HMAC token generation for each request
  - `set_timeout(timeout)` helper method to update connection timeout after initialization
  - `set_retry_settings(max_retries, retry_delay)` helper method to update retry settings after initialization

- System module with sites endpoint
  - `SonarSystem` class for system-related operations
  - `sites()` method to retrieve system sites

- DNS check module with basic CRUD operations
  - `SonarDns` class for DNS check management
  - `get_all()` method to retrieve all DNS checks
  - `get(dnsv2_check_id)` method to retrieve a specific DNS check by ID
  - `create()` method to create new DNS checks with comprehensive configuration options
  - `delete(dnsv2_check_id)` method to delete DNS checks by ID

- Check resource modules structure
  - `SonarChecks` class as parent resource for all check types
  - Submodules for HTTP, ICMP, DNS, TCP, and SSL Certificate checks
  - Extensible architecture for adding additional check types

- Package configuration
  - `pyproject.toml` for modern Python packaging
  - MIT License
  - Basic README with installation and usage examples

- Repo configuration
  - Boilerplate Python `.gitignore`
  - Basic contribution guidelines in `CONTRIBUTING.md`

