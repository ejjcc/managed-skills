# skill-profile

Load only the [Agent Skills](https://code.claude.com/docs/en/skills) each project needs. Keep a lean global base, park everything else in a pool, and symlink pool skills into projects per **profile** — without ever touching your global config.

## The problem

Claude Code loads the name + description of **every** installed skill into **every** session. With 50–100+ skills, that eats a meaningful slice of your context window before you type a word, and irrelevant descriptions degrade skill matching. Related upstream feature requests: [anthropics/claude-code#39749](https://github.com/anthropics/claude-code/issues/39749), [#43928](https://github.com/anthropics/claude-code/issues/43928), [#37463](https://github.com/anthropics/claude-code/issues/37463).

## The approach

```
~/.claude/skills/         lean permanent base — every session sees these; never touched
~/.claude/skills-pool/    parked skills — loaded by NO session; just storage
<project>/.claude/skills/ symlinks into the pool, managed per project by this tool
```

Claude Code natively follows symlinks in project `.claude/skills/` and dedups skills reachable from more than one location. Switching a profile only rewrites symlinks in the current project, so:

- **Global config is never modified** — no `settings.json` edits, no `skillOverrides`, nothing to restore.
- **Physical isolation** — a skill not linked into the project costs zero context.
- **Git-safe** — links are auto-added to `.git/info/exclude` (local-only ignore), so personal skill names never leak into shared repos.
- **Zero dependencies** — one Python 3 file, stdlib only.

## Install

```bash
git clone https://github.com/ejjcc/managed-skills
cp managed-skills/bin/skill-profile ~/.claude/scripts/skill-profile
chmod +x ~/.claude/scripts/skill-profile
alias skill-profile=~/.claude/scripts/skill-profile   # add to your shell rc
```

Then create your config home at `~/.claude/skill-profiles/` (override with `$SKILL_PROFILE_HOME`):

```
~/.claude/skill-profiles/
  catalog.json        skill -> group mapping (see examples/catalog.json)
  profiles/
    frontend.json     a profile = pool groups + extra skills (see examples/profiles/)
```

`catalog.json` has two sections: `global` groups document what stays in `~/.claude/skills/`; `pool` groups are what this tool manages. An optional `config` section overrides the three directory paths, so any agent that reads a skills directory can be targeted.

## Migrate your skills into the pool

1. In `catalog.json`, list your always-on skills under `global` and situational ones under `pool` groups.
2. Run `skill-profile sync-pool --dry-run`, review, then `skill-profile sync-pool` — it moves every global skill listed under `pool` into the pool directory.
3. Commit `~/.claude` if you version-control it.

## Usage

```bash
cd my-frontend-app
skill-profile apply frontend         # link the profile's pool skills into this project
skill-profile link sql-tuning data   # ad-hoc: add a single skill or a whole group
skill-profile unlink sql-tuning
skill-profile status                 # drift check (global/pool vs catalog) + project links
skill-profile list                   # profiles and pool groups
skill-profile clear                  # remove all managed links from this project
```

Installing a new skill (works with any installer — marketplace, `npx skills`, git clone, hand-written):

```bash
# 1. install as usual; it lands in the global skills dir
# 2. classify it — this records it in the catalog AND moves it to where it belongs:
skill-profile add sql-tuning data            # into an existing pool group (parks it)
skill-profile add sql-tuning data --link     # ...and link it into this project now
skill-profile add my-daily-tool base         # into a global group (stays always-on)
skill-profile add new-thing pool/experiments # create a new group on the fly
skill-profile forget old-skill               # after uninstalling one
```

Changes take effect in **new** sessions. The tool only ever removes symlinks that point into the pool — real project skills and foreign symlinks are never touched.

**Device-level profiles**: `apply <profile> --global` (and `link/unlink/clear --global`) manages the links in the global skills dir instead of a project — e.g. a work machine loads the work profile for every session. The links stay local to the machine: a managed `.gitignore` inside the skills dir (which ignores itself) keeps them out of a version-controlled config repo, even one using a whitelist-style root .gitignore.

## Agent integration

Install the companion wrapper skill so your agent can drive the tool from natural language ("load the frontend profile", "link sql-tuning into this project", "classify this new skill"):

```bash
npx -y skills@latest add ejjcc/managed-skills --skill skill-profile --agent claude-code -y
```

It is a thin `SKILL.md` mapping those requests to the CLI commands (see [skills/skill-profile/](skills/skill-profile/SKILL.md)). Keep it in your always-on skills directory. In recent Claude Code versions newly linked skills register live in the running session; suggest a fresh session as a fallback.

## Maintenance

- **New skill installed?** It lands in your global dir; `status` flags it as unclassified. Run `skill-profile add <name> <group>` to classify it (moving between global and pool happens automatically). `sync-pool` remains available for bulk migrations after editing `catalog.json` by hand.
- **Upstream refresh of pooled skills**: installers only see the global dir, so parked skills neither get overwritten nor updated. To refresh a skill suite (e.g. `npx skills add larksuite/cli -y -g` reinstalls all its skills into the global dir), just run the installer and then `skill-profile sync-pool` — pool-cataloged skills move back to the pool, and a freshly installed copy replaces its stale pool copy.
- **Multi-device**: put the config home and pool inside whatever directory you already sync (e.g. a git-managed `~/.claude`); the tool itself is a single file you copy along.
- Out of scope: plugin skills (manage via `enabledPlugins` / `/plugin`) and bundled skills (`disableBundledSkills`).

## Alternatives

- Native [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) — per-skill visibility states in settings; edits global/project settings files rather than isolating physically.
- [valllabh/skill-manager](https://github.com/valllabh/skill-manager) — global on/off by moving skill dirs; no per-project profiles.
- [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) — desktop app with presets syncing across 15+ agents; heavier footprint.

## License

MIT
