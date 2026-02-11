# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code plugin marketplace repository that provides the "vv" plugin - a structured development workflow toolkit with four role-based skills: analyze, architect, develop, and review.

## Repository Structure

```
.claude-plugin/
  marketplace.json          # Marketplace configuration defining available plugins
plugins/
  vv/
    .claude-plugin/
      plugin.json           # Plugin metadata (name, version, description)
    skills/
      analyze/SKILL.md      # Business Analyst prompt generator
      architect/SKILL.md    # Solutions Architect prompt generator
      develop/SKILL.md      # Developer prompt generator
      review/SKILL.md       # Code Reviewer prompt generator
```

## Development Workflow

The "vv" plugin implements a phased development workflow:

1. **Analyze** - Business Analyst creates REQUIREMENTS.md by gathering requirements, constraints, and goals
2. **Architect** - Solutions Architect reads REQUIREMENTS.md and produces SPEC.md with solution design and implementation plan
3. **Develop** - Developer implements from SPEC.md using test-driven development, OpenSpec, and feature branches
4. **Review** - Code Reviewer evaluates changes against SPEC.md and produces COMMENTS.md with actionable feedback

Each phase produces artifacts that feed into the next phase.

## Skills Configuration

All skills in this plugin use `disable-model-invocation: true` in their frontmatter, meaning they are prompt generators rather than executable skills. When invoked, they generate system prompts for different roles.

The develop skill references OpenSpec (`npm install -g @fission-ai/openspec` from https://openspec.dev) for implementation tracking.

## Adding or Modifying Skills

1. Create/edit `plugins/vv/skills/{skill-name}/SKILL.md`
2. Add YAML frontmatter with `description` and `disable-model-invocation: true`
3. Write the prompt generation instructions in the body
4. The skill becomes automatically available through the plugin

## Local Testing

The plugin is already enabled in `.claude/settings.local.json`. Changes to skill files take effect immediately - no build or installation step required.
