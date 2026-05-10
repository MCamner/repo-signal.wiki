# Commands

## Core commands

```bash
repo-signal analyze              # scan repo, produce signal report
repo-signal doctor               # repo health, release maturity, docs quality, AI readiness
repo-signal readme-score .       # score README quality
repo-signal ask "question"       # AI-assisted repo question
```

## RepoAware

```bash
repo-signal repoaware "how does routing work"
repo-signal repoaware --mode debug "what does the scanner do"
```

## Skills

```bash
repo-signal skill new <name>     # create a new repo-local skill
repo-signal export-codex         # export skill context for AI use
```

## Bin wrapper

```bash
./bin/repo-signal readme-score .
./bin/repo-signal analyze
```

## Release wrapper

```bash
./release.sh                     # runs status, tests, doctor, README scoring — does not publish
```
