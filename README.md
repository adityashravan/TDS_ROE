# TDS ROE - Matrix Build Project

This repository demonstrates a GitHub Actions matrix build strategy with artifact management.

## Contact Information
**Email:** 23f3003784@ds.study.iitm.ac.in

## Project Overview
This project showcases:
- Multi-platform matrix builds (Linux, macOS, Windows)
- Multiple Python version testing (3.9, 3.10, 3.11)
- Parallel job execution
- Artifact generation and management

## Matrix Build Configuration
The GitHub Actions workflow builds across:
- **Operating Systems:** Ubuntu, macOS, Windows
- **Python Versions:** 3.9, 3.10, 3.11
- **Total Configurations:** 9 parallel builds

## Artifacts
Each build generates artifacts with the prefix `build-002880f-<os>-py<version>` containing:
- Build output information
- Platform and Python version details
- Build timestamp and metadata

## Workflow Features
- ✅ Matrix strategy with 9 variants (3 OS × 3 Python versions)
- ✅ Parallel execution of all matrix jobs
- ✅ Unique artifacts for each configuration
- ✅ Step identifier: `matrix-002880f`
- ✅ Artifacts uploaded using `actions/upload-artifact@v4`

## Running the Workflow
The workflow triggers on:
- Push to main/master branch
- Pull requests
- Manual workflow dispatch

## Files in Repository
- `franchisee_finder.py` - Main Python application
- `complete_search.py` - Search functionality
- `debug_franchisee.py` - Debug utilities
- `detailed_check.py` - Validation checks
- `.github/workflows/matrix-build.yml` - GitHub Actions workflow

## Instructions
1. Update the email address in this README
2. Push the changes to GitHub
3. Check the Actions tab to see the matrix build in action
4. Download artifacts from the completed workflow runs

---
*Matrix Build Identifier: 002880f*
