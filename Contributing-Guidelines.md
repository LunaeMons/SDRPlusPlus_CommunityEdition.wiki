# Contributing Guidelines

Guidelines for contributing to SDR++CE, including code style, testing requirements, and submission process.

> **Note**: This page is under development. Basic contribution workflow is described below.

## Quick Contribution Workflow

1. **Fork the repository** on GitHub
2. **Create a feature branch**: `git checkout -b feature/my-feature`
3. **Make your changes** following the architecture patterns
4. **Test thoroughly** with real hardware and signals
5. **Submit a pull request** with clear description

## Code Style

- Follow existing code patterns in the repository
- Use descriptive variable and function names
- Comment complex DSP algorithms and threading logic
- Ensure thread safety in all module code

## Testing Requirements

- Test with multiple SDR devices when possible
- Verify no audio dropouts or crashes
- Check memory usage and performance impact
- Test configuration persistence

---

**Related Pages:**
- [[Development Setup]] - Setting up your development environment
- [[Module Development Guide]] - Creating modules
