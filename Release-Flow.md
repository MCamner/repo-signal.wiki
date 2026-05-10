# Release Flow

The `release.sh` script is a safe release-check wrapper. It does not publish automatically.

## Steps

```bash
git status
repo-signal doctor
./release.sh
```

`release.sh` runs:

1. git status check
2. test suite
3. doctor output
4. README score

## Before tagging a release, verify

* working tree is clean
* `VERSION` matches release target
* `CHANGELOG.md` has entry for the version
* tests pass
* doctor output has no blockers
* README score is acceptable

## Tag and push

```bash
git tag vX.Y.Z
git push origin vX.Y.Z
```
