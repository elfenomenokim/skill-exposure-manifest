# skill-exposure-manifest reference

[README](https://github.com/elfenomenokim/skill-exposure-manifest/blob/main/README.md) · [한국어](https://github.com/elfenomenokim/skill-exposure-manifest/blob/main/docs/ko/reference.md)

## Functions

| Function | What it does |
| --- | --- |
| `derive_manifest(root, registrations=None)` | Records every `SKILL.md` under `root`, at any depth: name, aliases, path, SHA-256 and runtime policy |
| `resolve_skill(query, manifest, *, source_root)` | Checks every recorded file, then returns the one entry whose name or alias equals `query` |
| `canonical_policy_manifest(project_root, policy_path, *, families=..., generated_root=...)` | Records only the skills a policy file registers. Returns `(manifest, {name: Path})` |
| `resolve_canonical_skill(query, *, project_root, policy_path, ...)` | Resolves one name or alias through the policy: `name`, `query`, `source_path`, `source`, `omitted` |
| `unlisted_skills(project_root, policy_path)` | Skill folders that the policy neither registers nor excludes |
| `policy_exclusions(project_root, policy_path)` | The checked exclusion list |
| `enumerate_skill_dirs(project_root)` | `(folder, name)` for each skill folder directly under the root, plus generated ones |

## Policy file

```json
{
  "schema": "cch-skill-exposure-policy/2",
  "registrations": [
    {
      "canonical_name": "release-notes",
      "aliases": ["changelog"],
      "source_path": "release-notes/SKILL.md",
      "runtime_policy": {"tier": 1, "model_visible": true}
    }
  ],
  "exclusions": []
}
```

- `canonical_name`, `aliases` and `runtime_policy` are required. `source_path` may be left out in a policy file; then it is `<name>/SKILL.md`. Registrations passed to `derive_manifest` need all four.
- `source_path` may point anywhere below the root. It must name a file called `SKILL.md`.
- A name starting with `celebrity_` or `mentor_` with no usable path is looked for under `dot-skill/skills/<category>/`. Change this with `families=` and `generated_root=`.
- `tier` is 1 or 2. Only a tier-2 skill can have `"model_visible": false`.
- An exclusion has `canonical_name`, `source_path` and `reason`, and cannot also be registered.

## Errors

Every refusal raises `ExposureManifestError`, a `ValueError`: a duplicate name or alias (both files are named), a path that leaves the root or goes through a symlink, a file that is not `SKILL.md`, a changed file, a malformed registration, or an unknown name.

## Limits

- Only the bytes of `SKILL.md` are fingerprinted.
- `resolve_skill` checks all entries, so one changed or missing file refuses every query.
- Symlinked folders are not discovered. `unlisted_skills` looks only at direct folders and `generated_root`.
- Paths are POSIX paths; a backslash is refused on every system, and `~` is not expanded.
- No cache: each resolve reads the files again. For many lookups, record once and call `resolve_skill`.

## Numbers

Measured on 2026-11-19 on macOS arm64 (M5 Pro), Python 3.12.8, nine runs. See `docs/bench/derive.json`.

| What | Min | Median |
| --- | --- | --- |
| `canonical_policy_manifest`, 64 skills | 97 ms | 119 ms |
| `resolve_canonical_skill`, one name | 82 ms | 119 ms |

## Other tools

| Need | Better fit |
| --- | --- |
| Install skills and verify their whole folders against a lock file | [`npx skills`](https://github.com/vercel-labs/skills) (`skills-lock.json`) |
| Just list and load skills in Claude Code | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| The `SKILL.md` format itself | [Agent Skills specification](https://agentskills.io/specification) |
| Protect against someone who can edit your files | signed commits and code review |
