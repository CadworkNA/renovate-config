# Renovate Config

The [Renovate](https://docs.renovatebot.com/) rules shared by the CadworkNA repositories, in `default.json`.

A repository uses them with this `renovate.json`, and adds its own rules after `extends` when it needs any:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>CadworkNA/renovate-config"]
}
```

Updates come on Tuesday, at any hour.
Mend runs Renovate only once a day, at an hour of its choosing, on a repository that has not merged one of its pull requests yet, so a window of a few hours would be missed.

The Renovate app is installed on selected repositories only, so a repository has to be added to it first, in the organization's settings.

Take an image from Docker Hub when it is published there too, as uv is under `astral/uv`: `ghcr.io` gives Renovate no release date, and a release without a date is held back, so a new version of an image pulled from it is never offered.
A new digest of the same tag is taken without the wait, from either registry.

Give every Python dependency a version in `pyproject.toml`, a lower bound is enough: Renovate skips a dependency that has none.
