# Release Process

This project uses Git tags + GitHub Releases.

## Versioning
Recommended: SemVer-ish for now.
- `0.x.y` = beta phase
- Patch bump for fixes, minor bump for user-visible features

## Release checklist
1. Update `README.md` if needed
2. Update `CHANGELOG.md` (add the new version at the top)
3. Ensure tests pass:
   - `PYTHONPATH=src python -m pytest -q`
4. Confirm runtime works:
   - App starts
   - Validate link
   - Start/Stop
   - Logs created
5. Create tag:
   - `git tag v0.x.y`
   - `git push origin v0.x.y`
6. Create GitHub Release:
   - Title: `v0.x.y (Beta)`
   - Notes: copy from CHANGELOG
7. (Optional but ideal) Attach binaries:
   - AppImage
   - .deb

## Release notes format (template)
### Highlights
- ...

### Fixes
- ...

### Known issues
- ...
