# webcmd-plugin-allrecipes

Allrecipes recipe extraction commands for Webcmd.

This plugin packages the Allrecipes `recipe` adapter from
[`ankitranjan7/webcmd` PR #6](https://github.com/agentrhq/webcmd/pull/6)
as an external Webcmd plugin.

## Install

```bash
# From GitHub
webcmd plugin install github:rishabhraj36/allrecipes-plugin-webcmd

# From local development directory
webcmd plugin install file:///path/to/allrecipes-plugin-webcmd
```

## Commands

| Command | Type | Description |
|---------|------|-------------|
| `allrecipes/recipe` | JavaScript | Extract an Allrecipes recipe from a recipe URL |

## Examples

```bash
webcmd allrecipes recipe "https://www.allrecipes.com/recipe/23600/worlds-best-lasagna/" -f json
webcmd allrecipes recipe "https://www.allrecipes.com/recipe/23600/worlds-best-lasagna/" -f table
```

## Development

```bash
# Install locally for development (symlinked, changes reflect immediately)
webcmd plugin install file:///path/to/allrecipes-plugin-webcmd

# Verify commands are registered
webcmd list | grep allrecipes

# Run a command
webcmd allrecipes recipe "https://www.allrecipes.com/recipe/23600/worlds-best-lasagna/"
```

## Source And License

The adapter runtime files are from [`ankitranjan7/webcmd`](https://github.com/agentrhq/webcmd/pull/6),
which is licensed under Apache-2.0. See [LICENSE](./LICENSE).
