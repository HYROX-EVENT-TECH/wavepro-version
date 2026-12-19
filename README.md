# wavepro-version
WavePro version pointer -- min required version + download link, updated on each release.

## CI

CI (`.github/workflows/ci.yml`, job `version-csv`) checks `version.csv` on
every pull request and every push to `main`: exactly one `min_version,X.Y.Z`
line, LF line endings, a final newline and nothing else. An empty value
(`min_version,`) also passes: the app reads it as no minimum, the emergency
switch for the force-upgrade check. The check is `scripts/check_version_csv.py`
(standard library only), with its tests beside it.
