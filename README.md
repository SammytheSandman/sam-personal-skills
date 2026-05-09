# sam-personal-skills

Sam Roland's personal Claude plugin marketplace. Used to install custom skills into Claude Code and Cowork.

## Installed plugins

- **midcentury-prose** — Write prose in the tone, register, and clarity of a high-quality 1950s federal administrative report (Hoover Commission / Plain Letters register, not modern bureaucratese).

## How to install in Cowork

1. Open Cowork (Claude desktop app).
2. In a chat, ask Cowork to add a marketplace and install the plugin:
   > Add the marketplace `SammytheSandman/sam-personal-skills` and install the `midcentury-prose` plugin.
3. Restart Cowork. The skill will appear in the `/` menu.

## How to install in Claude Code

```
/plugin marketplace add SammytheSandman/sam-personal-skills
/plugin install midcentury-prose@sam-personal-skills
```

(Or keep using the local copy at `~/.claude/skills/midcentury-prose/`.)

## Layout

```
.claude-plugin/marketplace.json          # marketplace manifest
plugins/
  midcentury-prose/
    .claude-plugin/plugin.json           # plugin manifest
    skills/midcentury-prose/SKILL.md     # the skill itself
```
