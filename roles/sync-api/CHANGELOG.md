# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-22

### Added
- `corezoid_api_sync_encrypt_key` and `corezoid_api_sync_nodes`: settings of the callback proxy between Sync API nodes, templates 6.11.0, 6.12.0, 6.13.0 and 7.0.0. With `corezoid_api_sync` 3.8.2+ set both when there are two or more nodes. The defaults are empty and render the same config as before. Installations with two or more nodes also need a unique Erlang node name (see 1.2.0)

## [1.2.0] - 2026-10-13

### Fixed
- Set a unique Erlang node name `-name corezoid_api_sync@<host IP>` in `releases/*/vm.args` (override with `corezoid_api_sync_node_host`). The RPM ships `@172.17.0.1` on every node, so nodes registered in the cluster as one and callbacks were proxied to self. The service is not restarted by the role — restart nodes one at a time.

## [1.1.0] - 2026-10-08

### Added
- Assert that `/etc/yum.repos.d/corezoid-prod.repo` exists before installing; fails with a message pointing to `role: yum` instead of a cryptic dnf "No package" / GPG error (INF-30520)

## [1.0.0] - 2025-03-05

### Added
- Initial release of the `corezoid_api_sync` role
- Installation and configuration of the `corezoid_api_sync` service from AWS Corezoid repository
- Creation of required directories with proper permissions
- Generation of configuration file from template
- Service management (start, enable on boot)
- Monitoring setup via Monit
- Installation and configuration of Nginx as a reverse proxy for the API
- SSL configuration using provided certificates
- Upstream blocks configuration for load balancing
- Documentation with usage examples and configuration guidance
- Tagging system for flexible execution of role components

### Release Features
- Optimized task structure using blocks and loops
- Full support for RHEL/CentOS 7/8/9 and Amazon Linux 2/2023
- Security setup with minimal required permissions
- Detailed comments for all tasks