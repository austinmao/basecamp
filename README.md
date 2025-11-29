# Basecamp

Everything you need to start your Claude Code expedition.

A curated marketplace of Claude Code plugins for task management, memory, workflows, and best practices.

## Quick Install

```bash
# Add the marketplace
/plugin marketplace add austinmao/basecamp

# Install Meridian
/plugin install meridian@basecamp

# Initialize in your project
/init-meridian
```

## Available Plugins

### Meridian

Task management framework for Claude Code with:

- **Structured task briefs** - YAML-based task definitions with objectives, requirements, and acceptance criteria
- **Persistent memory** - Append-only log of architectural decisions that survive context compaction
- **Approval workflows** - Plan mode integration with hooks that enforce task creation
- **12 lifecycle hooks** - Session start, security guards, pre-stop validation, and more
- **6 skills** - Task manager, memory curator, git safety, spec-kit integration, and more
- **Sub-agents** - Specialized agents for hooks/skills development

```bash
/plugin install meridian@basecamp
```

## For Teams

Add to your project's `.claude/settings.json` for automatic setup:

```json
{
  "extraKnownMarketplaces": {
    "basecamp": {
      "source": {
        "source": "github",
        "repo": "austinmao/basecamp"
      }
    }
  },
  "enabledPlugins": {
    "meridian@basecamp": true
  }
}
```

When team members trust the project folder, basecamp and Meridian install automatically.

## License

MIT
