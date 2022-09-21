# Functional Tests

The `testdata/` directory in the repo has some minimal test data, but for a more-thorough test, the tools really need to be tested on an actual Obsidian repository with real-world notes in it.

This page is just some commands that I've used (which can be a starting point for others).

## `obs-filter-vault`

### Create Personal-only Vault

```Bash
cd ~/tmp/
cp -a Worknotes Worknotes.bkup  # just for safety...
obs-filter-vault.py Worknotes/ Personal/ COPY tags INCLUDE personal --attachments --debug
```

### Create Work-only Vault

(Continuing from above.)

```Bash
obs-filter-vault.py Worknotes/ Workonly/ COPY tags EXCLUDE personal --attachments --debug
```

