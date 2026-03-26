---
name: skill-global-sync
description: Sync skills from Claude Code's plugin cache (~/.claude/plugins/cache) to agent-skills-compatible directories (.agents/skills/ or ~/.agents/skills/) so they work in VS Code Copilot and other tools supporting the Agent Skills open standard. Use this skill when the user wants to share Claude Code plugin skills with VS Code Copilot, after installing new Claude Code plugins, when setting up a new dev environment, or when asked to "sync skills", "make skills available in VS Code", or "reconcile agent skills".
argument-hint: "[personal|project|both]"
---

# Skill Global Sync

Syncs skills from Claude Code's plugin cache to agent-skills-compatible directories so they're available in VS Code Copilot and any tool that supports the [Agent Skills](https://agentskills.io) open standard.

**Source:** `~/.claude/plugins/cache` (all installed Claude Code plugins)
**Targets:**
- `personal` → `~/.agents/skills/` — available across all your projects (default)
- `project` → `.agents/skills/` in the current working directory — this project only
- `both` → sync to both

If `$ARGUMENTS` is provided, use it as the target. Otherwise default to `personal`.

## Steps

### 1. Discover all skills in the plugin cache

Run this command to find every `SKILL.md` in the plugin cache (macOS/Linux compatible):

```bash
find ~/.claude/plugins/cache -name "SKILL.md" -path "*/skills/*/SKILL.md" 2>/dev/null \
  | while read f; do echo "$(stat -f '%m' "$f" 2>/dev/null || stat -c '%Y' "$f" 2>/dev/null) $f"; done \
  | sort -n
```

This returns `<mtime> <path>` pairs sorted oldest-to-newest. The `stat` command uses `-f '%m'` on macOS and `-c '%Y'` on Linux. The plugin cache has several structures — all are covered by the `*/skills/*/SKILL.md` pattern:

| Cache structure | Example |
|---|---|
| Named marketplace | `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/skills/<skill>/SKILL.md` |
| Cursor convention | `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/.cursor/skills/<skill>/SKILL.md` |
| Temp git install | `~/.claude/plugins/cache/temp_git_<hash>/skills/<skill>/SKILL.md` |

### 2. Deduplicate — keep the newest version of each skill

The same skill name often appears in multiple plugin versions. Group by skill directory name (the parent folder of `SKILL.md`) and keep only the path with the highest mtime.

Since the find output is sorted oldest-to-newest, the last write to `paths[skill_name]` wins — giving you the newest version of each skill.

```bash
find ~/.claude/plugins/cache -name "SKILL.md" -path "*/skills/*/SKILL.md" 2>/dev/null \
  | while read f; do echo "$(stat -f '%m' "$f" 2>/dev/null || stat -c '%Y' "$f" 2>/dev/null) $f"; done \
  | sort -n \
  | awk '{
      path=$2;
      n=split(path, parts, "/skills/");
      rest=parts[n];
      split(rest, name_parts, "/");
      skill_name=name_parts[1];
      paths[skill_name]=path
    } END {
      for (s in paths) print paths[s]
    }'
```

Each line of output is the path to the `SKILL.md` for the latest version of a skill. The skill directory to copy is the `dirname` of that path.

### 3. Determine the sync target(s)

Based on `$ARGUMENTS`:
- `personal` (or empty): target is `~/.agents/skills/`
- `project`: target is `.agents/skills/` relative to the current working directory
- `both`: sync to both

Create the target directory if it doesn't exist:
```bash
mkdir -p ~/.agents/skills/      # for personal
mkdir -p .agents/skills/        # for project
```

### 4. Read existing skills in the target

```bash
ls ~/.agents/skills/ 2>/dev/null      # personal target
ls .agents/skills/ 2>/dev/null        # project target
```

### 5. Reconcile — copy new and updated skills

For each skill from Step 2, compare against the target:

**Skill is missing from target** → copy the entire skill directory:
```bash
cp -r "<plugin-skill-dir>/." "<target>/<skill-name>/"
```

Copy the whole directory (not just `SKILL.md`) to preserve bundled scripts, references, assets, and other supporting files.

**Skill already exists in target** → compare content to decide whether to update:
```bash
diff -rq "<plugin-skill-dir>" "<target>/<skill-name>/" > /dev/null 2>&1
```
If there are differences AND the cache version is newer than the target version, overwrite it:
```bash
cp -r "<plugin-skill-dir>/." "<target>/<skill-name>/"
```

**Conflict** (same skill name from different plugins both newer than target): warn the user and skip — they can resolve manually.

### 6. Validate VS Code Copilot compatibility

After syncing, verify each synced skill's `name` frontmatter matches its directory name — VS Code Copilot requires this:

```bash
for skill_dir in <target>/*/; do
  skill_name=$(basename "$skill_dir")
  frontmatter_name=$(grep -m1 "^name:" "$skill_dir/SKILL.md" 2>/dev/null | sed 's/^name: *//')
  if [ -n "$frontmatter_name" ] && [ "$frontmatter_name" != "$skill_name" ]; then
    echo "MISMATCH: $skill_name has name: $frontmatter_name in frontmatter"
  fi
done
```

Log any mismatches as warnings. They won't break Claude Code but may cause issues in VS Code Copilot.

### 7. Report results

Print a clear summary:

```
Skill Global Sync complete
  Source:  ~/.claude/plugins/cache
  Target:  ~/.agents/skills/

  ✓ New skills synced:     12
  ↑ Updated skills:         3
  — Already up to date:     8
  ⚠ Conflicts skipped:      0

Skills available in ~/.agents/skills/:
  brainstorming, cli-discovery, frontend-design, skill-creator, ...

VS Code Copilot will discover these from ~/.agents/skills/ automatically.
If using project-level skills, commit .agents/skills/ to version control.
```

## Notes

- Skills synced to `~/.agents/skills/` are personal — they don't appear in git and are available in all your projects.
- Skills synced to `.agents/skills/` are project-scoped — commit them to version control to share with your team.
- VS Code Copilot discovers personal skills from `~/.agents/skills/` and project skills from `.agents/skills/`, `.github/skills/`, and `.claude/skills/` automatically.
- After syncing, you can invoke skills in VS Code Copilot with `/skill-name` in the chat.
