# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.7] - 2026-02-15

### Fixed
- Self-update now updates script at its actual location ($PSScriptRoot) instead of current directory

## [1.6.6] - 2026-02-15

### Fixed
- Use proper sparse-checkout patterns with leading / for no-cone mode
- Include entire .github folder for reliable workflow file sync

## [1.6.5] - 2026-02-15

### Fixed
- Update script now correctly passes items to sparse-checkout via stdin

## [1.6.4] - 2026-02-15

### Fixed
- Update script now uses sparse-checkout no-cone mode to correctly sync workflow files

## [1.6.3] - 2026-02-15

### Fixed
- Use git remote URL instead of gh CLI to detect repository (gh CLI returns upstream for forks)

## [1.6.2] - 2026-02-15

### Fixed
- Issue creation script now correctly targets fork repository (not upstream) for all operations
- Delete issues script now correctly targets fork repository (not upstream)

## [1.6.1] - 2026-02-15

### Changed
- Project selection now only shows active (non-closed) projects
- Repo-linked projects are listed first and marked as recommended
- Press Enter to accept recommended project

### Fixed
- Auto-create missing labels before applying them to issues

## [1.6.0] - 2026-02-15

### Added
- Issue creation script now prompts to select a GitHub Project at startup
- Support for both repository and organization projects
- Issues are automatically assigned to selected project after creation

## [1.5.1] - 2026-02-15

### Fixed
- Fixed self-update mechanism (script was looking in wrong location after v1.3.1 move)

## [1.5.0] - 2026-02-15

### Added
- Update script now syncs Odoo workflow files (sync-odoo-userstory.yml, sync-odoo-initialize-project.yml)

## [1.4.0] - 2026-02-04

### New Features
- Update script now fetches from latest GitHub release by default


## [1.3.2] - 2026-02-04

### Bug Fixes
- update versioning


## [1.3.1] - 2026-02-04

### Changed
- Removed duplicate update-smartcoding-latest.ps1 from .smartcoding folder (keeping root version only)

### Documentation
- Added release process instructions to copilot-instructions.md

## [1.3.0] - 2026-02-04

### Changed
- Issue creation script now properly handles forked repositories
- Issues will be created in the forked repository itself (not the parent)
- Added fork detection and clear messaging about target repository
- Updated repository info display to show fork status

## [1.2.0] - 2026-02-04

### Added
- Project type distinction: Kairos Core, Kairos Implementation, Other Implementation
- Documentation path routing based on project type (`.docs/core/` vs `.docs/<client-name>/`)
- Forked repository detection and warnings
- New "Step 0: Determine Project Context" in all AI instruction workflows
- Project Context section in starter requirements template

### Changed
- Updated `AI_INSTRUCTIONS-0-starter-requirements.md` with project type determination
- Updated `AI_INSTRUCTIONS-1-HLSD.md` with documentation context checks
- Updated `AI_INSTRUCTIONS-8-ChangeRequest.md` with dynamic docs path
- Updated `AI_INSTRUCTIONS-9-BugReport.md` with dynamic docs path
- Updated `.github/base-instructions.md` with project type rules
- Updated `.smartcoding/README.md` with documentation paths guide

### Documentation
- Added Documentation Paths by Project Type table
- Added forked repository handling guidelines
- Clarified that Kairos Core docs should not be modified in forked repos

## [1.0.1] - 2025-12-28

### Added
- Pre-configured label system in `.github/labeler.yml` with area-based labels
- GitHub issue templates (epic.yml, user-story.yml) in `.github/ISSUE_TEMPLATE/`
- Label guidelines in user stories documentation (up to 4 labels per issue)
- Automated label application from labeler.yml configuration

### Changed
- Updated `03-user-stories.md` format documentation to include issue template and labeling instructions
- Updated `AI_INSTRUCTIONS-3-DSD.md` with issue template references and label guidelines
- Updated `AI_INSTRUCTIONS-4-DSD-IssueCreation.md` to use pre-configured labels (removed label creation step)
- Modified `create-story-issue.py` to use existing labels instead of creating new ones
- Parser in `create-story-issue.py` now aligns with actual markdown format and issue template structure
- Epic parser now handles `## Epic N:` format from actual DSD documents
- Story parser now handles `### Story N.M:` format and extracts all fields correctly
- Issue body builders now match epic.yml and user-story.yml template field structure

### Removed
- Label creation functionality from `create-story-issue.py` (labels are pre-configured)
- `LABEL_COLORS` configuration (no longer needed)
- `ensure_label_exists()` function (labels already exist)
- `created_labels` tracking variable
- References to `create-labels.py` and `delete-all-labels.py` from documentation

### Documentation
- Added instructions for using issue templates in user story creation
- Specified to use up to 4 labels from `.github/labeler.yml` per issue
- Updated AI instructions to reference pre-configured label system
- Clarified that labels are managed through repository configuration

## [1.0.0] - 2025-12-21

### Added
- Initial release of SmartCoding HLSD Template
- Complete C4 model documentation structure
- AI coding assistant integration
- Versioned HLSD generation workflow

[Unreleased]: https://github.com/Cnext-eu/smartcoding-kairos-template/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Cnext-eu/smartcoding-kairos-template/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Cnext-eu/smartcoding-kairos-template/releases/tag/v1.0.0
