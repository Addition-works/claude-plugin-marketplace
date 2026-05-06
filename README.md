# [Organization Name] Plugin Marketplace

Private Claude Code plugin marketplace for [Organization Name].

## Plugins

| Plugin | Description |
|--------|-------------|
| `plugin-template` | [Description] |

## User setup

### 1. Add this marketplace

```shell
/plugin marketplace add your-github-org/this-repo-name
```

### 2. Install a plugin

```shell
/plugin install plugin-template@org-name-plugins
```

### 3. Enable background auto-updates (recommended)

This is a private repository. Add your GitHub token to your shell config so Claude Code can pull updates automatically:

```bash
# ~/.zshrc or ~/.bashrc
export GITHUB_TOKEN=your_personal_access_token
```

Token needs: `repo` scope (read access to private repositories).

---

## Development (internal)

### Test locally before publishing

```bash
/plugin marketplace add ./path/to/marketplace-boilerplate
/plugin install plugin-template@org-name-plugins
```

### Validate before pushing

```bash
claude plugin validate .
```

### Release a new version

Bump `version` in both `plugin.json` and `marketplace.json` for the affected plugin, then push to `main`.
