# Workspaces Test Repository

This is a mock repository used for testing the Oh My Zsh workspaces plugin.

## Purpose

This repository serves as a safe, non-critical test target for:
- Integration testing of the workspaces plugin
- Live testing of git operations (worktree creation, branch management, etc.)
- Template system testing
- Multi-project workflow validation

## Usage

This repository is automatically used by the workspaces plugin test suite when running integration tests that require real git operations.

## Structure

```
workspaces-test/
├── README.md           # This file
├── pom.xml            # Maven configuration for Java version testing
├── src/               # Sample source code for testing
│   └── main/
│       └── java/
└── docs/              # Sample documentation
```

## Test Scenarios

The test suite uses this repository to verify:

1. **Git Operations**
   - Worktree creation and management
   - Branch operations (create, switch, delete)
   - Remote operations (push, pull, fetch)
   - Merge and rebase workflows

2. **Java Version Detection**
   - Maven POM parsing
   - .java-version file creation
   - Multi-version project handling

3. **Template System**
   - Spec file generation
   - Template customization
   - Cross-project coordination

4. **Error Handling**
   - Network failure simulation
   - Repository corruption scenarios
   - Permission issue testing

## Safety

- This repository contains only test data and mock code
- No production code or sensitive information
- Safe for destructive testing operations
- Automatically cleaned up after tests

## Maintenance

This repository is maintained as part of the workspaces plugin project. 
It may be reset or recreated as needed for testing purposes.

---

**Note**: This is a test repository. Do not use for production code.