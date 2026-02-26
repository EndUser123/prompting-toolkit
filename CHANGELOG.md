# Changelog

All notable changes to prompting-toolkit will be documented in this file.

## [0.1.0] - 2026-02-26

### Added
- Initial release of the prompting-toolkit monorepo
- **packages/hook** - Real-time prompt enhancement for Claude Code users
  - Automatic noise cleaning from terminal artifacts
  - Complexity analysis (simple/moderate/complex/expert)
  - Domain detection (security, testing, database, frontend)
  - Interactive choice UI for enhanced vs. original prompts
  - Multi-terminal safe with isolated state per session
- **packages/framework** - Advanced prompting strategies for Python developers
  - 23+ prompting techniques including Chain-of-Verification, Socratic, Self-Refine
  - Meta-prompt optimization with Genetic Algorithm (GA) and Differential Evolution (DE)
  - Context-aware automatic technique selection
  - Performance monitoring and optimization tracking
  - Constitutional compliance with built-in safety constraints
- Comprehensive examples demonstrating both standalone and integrated usage
- Migration documentation from original prompt-enhancement and prompting-framework packages

### Changed
- Consolidated prompt-enhancement and prompting-framework into unified monorepo structure
- Updated package structure for better organization and independent publishing
- Enhanced documentation with cross-package examples

### Fixed
- Updated test suite for monorepo compatibility
