# AGENTS.md

## Set up for a user

Goal: the user's Python tooling can pin each agent skill name to the exact `SKILL.md` bytes it means, and refuse when they change. This is a library, so "working" means the check below runs with the project's own interpreter.

1. Check what is present.
   - Find the project that will call it (the folder with `pyproject.toml` or `requirements.txt`) and the skills folder to pin (folders that each hold a `SKILL.md`). If the user did not say, ask: "어느 프로젝트에 넣을까요, 그리고 스킬 폴더는 어디인가요? 폴더 위치를 알려주세요." Do not install into the system Python.
   - `uv --version` prints a version. If not: `curl -LsSf https://astral.sh/uv/install.sh | sh`, then `export PATH="$HOME/.local/bin:$PATH"`.
   - The project's interpreter is Python 3.9 or newer; no venv yet: `uv venv` in the project folder.
2. Install into the project: `uv add skill-exposure-manifest` (uv-managed project) or `uv pip install skill-exposure-manifest` (plain venv). No dependencies.
3. Prove it on a scratch tree, with the project's interpreter, so no real skills folder is touched:
   ```sh
   d=$(mktemp -d); mkdir -p $d/skills/demo; printf -- '---\nname: demo\ndescription: demo\n---\n' > $d/skills/demo/SKILL.md
   python - "$d/skills" <<'PY'
   import sys
   from skill_exposure_manifest import derive_manifest, resolve_skill
   m = derive_manifest(sys.argv[1])
   print(len(m["entries"]), m["entries"][0]["canonical_name"], resolve_skill("demo", m, source_root=sys.argv[1])["canonical_name"])
   try:
       resolve_skill("DEMO", m, source_root=sys.argv[1])
   except Exception as e:
       print(type(e).__name__)
   PY
   rm -rf "$d"
   ```
   Success prints `1 demo demo`, then `ExposureManifestError` (names match exactly, never case-folded).
4. Then point `derive_manifest` at the user's real skills folder, and read the manifest back with the user before wiring it into anything. A policy file (tiers, aliases) is the user's decision; the format is in `docs/reference.md` "Policy file".
5. If it fails, in this order:
   - `ModuleNotFoundError: skill_exposure_manifest`: the check ran with a different interpreter than the install.
   - `externally-managed-environment` from pip: you used the system Python; use the project's venv.
   - `ExposureManifestError` on a real folder: a symlinked `SKILL.md`, a path that escapes the root or a backslash path; the message names it. Fix the tree, do not loosen the check.

## Layout

- `src/skill_exposure_manifest/core.py`: the whole library — path validation, discovery, hashing, manifest
  derivation, and resolution. Keep it in one module; the value is a small auditable surface.
- `src/skill_exposure_manifest/__init__.py`: the public names and the version.
- `docs/bench/derive.py`: re-measures derive and resolve and prints `docs/bench/derive.json`; only
  `--write` replaces the committed file.
- `tests/`: the package-local contract suite, run against a temporary fixture tree.
- `.github/workflows/`: `tests.yml` on Ubuntu, macOS and Windows, plus the review workflows.
- `docs/logo.svg`: the mark used in the README.
- `public.json`: export allowlist and repository metadata.

## Commands

Run from the repository root:

```sh
python3 -m compileall -q src
python3 -m pytest -q tests
python3 -c "import sys; sys.path.insert(0,'src'); import skill_exposure_manifest as m; print(m.__version__)"
SKILLS_DIR=/path/to/skills python3 docs/bench/derive.py --write
```

`tests/test_manifest.py` builds its own `SKILL.md` tree and policy in a temporary directory, so it
needs no skills checkout and no install. `tests/conftest.py` puts `src/` on the path when the
package is not installed; CI installs the package first and tests the installed copy.

## Changes

- Resolution is exact string equality against canonical names and aliases. Do not add case folding,
  trimming, substring matching, or fuzzy fallbacks.
- Every refusal raises `ExposureManifestError`. Do not introduce a second exception type.
- Derivation and resolution stay read-only and free of import-time side effects.
- Refuse symlinks and any path that escapes the root, lexically before resolution.
- Paths are POSIX relative paths. Refuse backslashes on every platform so a manifest keeps one meaning.
- Layout belongs to the caller: `source_path` on the registration, `families=` and `generated_root=`
  arguments. Never add a project-specific path constant.
- Keep README.md, README.ko.md, the `pyproject.toml` description and `public.json` aligned.
- A local commit is not publication. Version bumps and PyPI uploads require the maintainer's release
  instruction.

## Hard don'ts

- Do not read the whole filesystem to find skills. Discovery is scoped to the root the caller passed.
- Do not cache across resolves. A stale-but-fast answer defeats the purpose of the digest check.
- Do not write to the skills tree from any function in this package, including "repair" helpers.
