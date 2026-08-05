# Candidate packages

Each squad submits candidate packages on its own `team/<squad>` branch as
`candidates/<CVE>/`. A package normally carries `meta.yaml`, `patch.diff` and a
regression test under `tests/`. Squads sometimes submit an incomplete package;
the review cycle records what is missing instead of rejecting it silently.
