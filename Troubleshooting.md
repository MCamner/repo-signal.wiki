# Troubleshooting

## `repo-signal` command not found

Check installation:

```bash
pip show repo-signal
which repo-signal
```

Reinstall in editable mode:

```bash
pip install -e .
```

Use bin wrapper directly:

```bash
./bin/repo-signal --help
```

## AI provider errors

Check that the relevant API key is set:

```bash
echo $ANTHROPIC_API_KEY
echo $OPENAI_API_KEY
```

## RepoAware returns no context

Run with debug mode to see what context is being built:

```bash
repo-signal repoaware --mode debug "your question"
```

## Doctor reports missing files

Run from the root of the target repo:

```bash
cd ~/your-repo
repo-signal doctor
```

## Tests failing

```bash
cd repo-signal
pip install -e ".[dev]"
pytest tests/
```

## release.sh blocked

Check git status first — release.sh requires a clean working tree:

```bash
git status
git stash
./release.sh
```
