# Agents and Tasks for smeserver-manager-locale

This document describes the agents and tasks needed to manage the smeserver-manager-locale repository.

## Available Agents

### 1. `explore`
Fast agent specialized for exploring codebases. Use this when you need to quickly find files by patterns, search code for keywords, or answer questions about the codebase.

### 2. `general`
General-purpose agent for researching complex questions and executing multi-step tasks.

## Tasks

### Task 1: Locale Management
- **Description**: Manage translation files for different languages
- **Files involved**: `.po` and `.pot` files in `root/usr/share/smanager/lib/SrvMngr/I18N/po/`
- **Actions**:
  - Identify all available language translations
  - Check translation completeness
  - Generate new translation files when needed

### Task 2: Translation Analysis
- **Description**: Analyze translation quality and completeness
- **Files involved**: All `.po` files in the repository
- **Actions**:
  - Compare translation counts between languages
  - Identify untranslated messages
  - Validate message consistency across languages

### Task 3: Repository Maintenance
- **Description**: Maintain the repository structure and documentation
- **Files involved**: All repository files including README.md, Makefile
- **Actions**:
  - Update documentation when new translations are added
  - Verify build configurations
  - Ensure proper file permissions

## Usage Examples

### Explore the locale directory structure
```
explore
```

### Analyze translation completeness for Backup module
```
general
```

## Key Commands and Configuration

- The repository contains translation files for 24 languages in the Backup module:
  bg, da, de, el, en, es, et, fr, he, hu, id, it, ja, nb, nl, pl, pt-br, pt, ro, ru, sl, sv, th, tr, zh-cn, zh-tw
- Translation files are located in `root/usr/share/smanager/lib/SrvMngr/I18N/po/Backup/`
- The template file is `Backup.pot` with 194 messages
- Build process uses `createlinks` script and `msgfmt` to compile `.po` files into `.mo` files
- All build and packaging configuration is in the `smeserver-manager-locale.spec` file

## Repository Structure

The repository contains:
- Translation files (.po and .pot) for multiple languages
- Build scripts (`createlinks`, `Makefile`)
- RPM package specification file (`smeserver-manager-locale.spec`)
- Documentation files (`README.md`)
