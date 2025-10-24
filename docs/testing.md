# Testing Documentation

This document describes how this repository is used for testing the workspaces plugin.

## Test Scenarios

### Worktree Testing
- Create feature branches
- Test branch switching
- Verify worktree cleanup

### Template Testing
- Generate SPEC.md files
- Test template customization
- Verify metadata insertion

### Java Version Testing
- Parse pom.xml for Java versions
- Create .java-version files
- Test version detection logic

## Sample Changes

When testing the plugin, the following types of changes might be made:

1. **Feature Development**
   - Add new methods to TestApplication.java
   - Create new classes for features
   - Update documentation

2. **Bug Fixes**
   - Fix issues in existing code
   - Add regression tests
   - Update version numbers

3. **Refactoring**
   - Rename classes or methods
   - Reorganize package structure
   - Clean up code

## Safety

All changes made during testing are temporary and will be cleaned up automatically by the test suite.