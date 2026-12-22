# claude-plugins

A Claude plugin marketplace.

| Plugin | What it does |
| --- | --- |
| [`pumpernickel`](pumpernickel/) | Plans your week of meals, prep cooking and grocery trips. Needs a Pumpernickel account. |

## Install

**Claude Code:**

```
/plugin marketplace add vinkomlacic/claude-plugins
/plugin install pumpernickel@vinkomlacic
```

Then sign in from `/mcp`.

**claude.ai:** under Customize > Plugins, choose Add > Add marketplace > Add from a repository and
enter `vinkomlacic/claude-plugins`. Add the plugin and connect it on its page.

## Changing a plugin

`pumpernickel/` is a copy. Its source is in the Pumpernickel repository, so change it there.
