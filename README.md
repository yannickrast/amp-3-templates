# AMP 3 Templates

Application templates for CubeCoders AMP 3.

## Usage

Add the repository as a template source in AMP (Settings → Templates → Template Repositories):

```
yannickrast/amp-3-templates
```

AMP 3 reads templates only from Git or zip/tgz URLs, never from a local folder. Reload the source after a push and create a fresh instance; existing instances keep their original slug and datastore.

## Files

- `<template>.ampspec`: main definition (JSON), one file per application.
- `configtemplates/<template>/`: extra config templates with `{{placeholders}}`.

## Notes

- `TemplateSlug` must equal the file name; `Id` never changes.
- Keep JSON strict, no comments or trailing commas, LF line endings.
- Every referenced key needs an entry under `Locale.en` (not a flat `Localization` block).
- Avoid numeric settings in `CommandLineParameterFormat` (`IncludeInCommandLine: false`).
- Shards start with the fixed `ampstart.sh` entrypoint. Foreign images cannot be used directly; use an `ampbase` tag or `ExtraContainerPackages`.
- `{{UserSettings}}` does not work; `{{$MaxUsers}}` works only in `CommandLineArgs`.
- Do not invent values; test with a fresh instance after every push.

## Templates

- `star-wars-movie-battles-2`: STAR WARS: Movie Battles II
