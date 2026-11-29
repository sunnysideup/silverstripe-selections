# Changelog

## [Unreleased] — from a306a66 to fb28301 (2026-11-29)

### Changed
- The module is now aligned with Silverstripe 5. Its Sunnysideup helper packages are required from their `5.x-dev` branches instead of `dev-main`.
- Saving display items and filter items now uses the Silverstripe 5 convention for the pre-save hook (`onBeforeWrite` is now `protected` rather than `public`).
- Large internal tidy-up of the selection, filter, display and sort models (stricter comparisons, simpler conditionals, removed unused imports, modern class-name and callable syntax). Behaviour is intended to be unchanged.
- Selection lists in the model admin dropdown are sorted using the array-style sort syntax.

### Fixed
- Pre-defined selections are now only applied when they belong to the model being managed and the current user is allowed to view them. Previously any selection ID passed in the URL could be applied.
- Selection caching now correctly handles records that were looked up but not found (a `null` result is no longer re-queried each time).
- Filter item editing no longer errors when a model has no search fields available for the chosen field.
- Filter and field-type helpers now always return strings or safe defaults when the field type cannot be determined, avoiding errors on invalid or missing fields.
- Removed an import of a class that does not exist in most environments (`BcMath\Number`) and other unused imports (including GraphQL), which could cause errors.

### Dependencies
- Added as direct requirements: `sunnysideup/classes-and-fields-info` (`5.x-dev`) and `sunnysideup/add-casted-variables` (`5.x-dev`). The former was previously only a dev requirement.
- Changed: `sunnysideup/optionsetfield-grouped` from `dev-main` to `5.x-dev`; `sunnysideup/sswebpack_engine_only` (dev) from `dev-master` to `5.x-dev`.
- No major version bumps in the versions constrained by this module (`silverstripe/framework` `^5.0`, `silverstripe/admin` `^2.0`). Note that the Silverstripe 5 upgrade itself is a major platform change.

### ⚠️ Review carefully
- Silverstripe 5 upgrade: sites using this module must be on Silverstripe 5 and compatible versions of the `5.x-dev` dependencies. The dependencies are unstable dev branches.
- `onBeforeWrite` on `DisplayItem` and `FilterItem` changed from public to protected. Any custom code calling it directly will break.
- Permission behaviour changed: predefined selections are now restricted by model class and `canView()`. Users who previously relied on loading other selections via the URL will no longer see them.
