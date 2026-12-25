# skill-exposure-manifest 참고 문서

[README](https://github.com/elfenomenokim/skill-exposure-manifest/blob/main/README.ko.md) · [English](https://github.com/elfenomenokim/skill-exposure-manifest/blob/main/docs/reference.md)

## 함수

| 함수 | 하는 일 |
| --- | --- |
| `derive_manifest(root, registrations=None)` | `root` 아래 모든 깊이의 `SKILL.md`를 기록합니다. 이름, 별칭, 경로, SHA-256, 실행 정책 |
| `resolve_skill(query, manifest, *, source_root)` | 기록한 파일을 모두 확인한 뒤, 이름이나 별칭이 `query`와 같은 항목 하나를 돌려줍니다 |
| `canonical_policy_manifest(project_root, policy_path, *, families=..., generated_root=...)` | policy 파일에 등록한 skill만 기록합니다. `(manifest, {name: Path})`를 돌려줍니다 |
| `resolve_canonical_skill(query, *, project_root, policy_path, ...)` | policy를 거쳐 이름이나 별칭 하나를 찾습니다. `name`, `query`, `source_path`, `source`, `omitted` |
| `unlisted_skills(project_root, policy_path)` | 등록도 제외도 안 한 skill 폴더 |
| `policy_exclusions(project_root, policy_path)` | 확인을 거친 제외 목록 |
| `enumerate_skill_dirs(project_root)` | root 바로 아래 skill 폴더와 생성된 폴더의 `(폴더, 이름)` |

## policy 파일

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

- `canonical_name`, `aliases`, `runtime_policy`는 꼭 있어야 합니다. policy 파일에서는 `source_path`를 뺄 수 있고, 그러면 `<name>/SKILL.md`입니다. `derive_manifest`에 넘기는 등록에는 네 가지가 모두 필요합니다.
- `source_path`는 root 아래 어디든 됩니다. 파일 이름은 `SKILL.md`여야 합니다.
- `celebrity_`나 `mentor_`로 시작하는 이름에 쓸 수 있는 경로가 없으면 `dot-skill/skills/<분류>/`에서 찾습니다. `families=`와 `generated_root=`로 바꿉니다.
- `tier`는 1 또는 2입니다. tier 2만 `"model_visible": false`로 숨길 수 있습니다.
- 제외 항목에는 `canonical_name`, `source_path`, `reason`이 있고, 동시에 등록할 수 없습니다.

## 오류

거절은 모두 `ValueError`의 하나인 `ExposureManifestError`입니다. 이름이나 별칭이 겹침(두 파일을 모두 알려 줍니다), root를 벗어나거나 symlink를 지나는 경로, `SKILL.md`가 아닌 파일, 바뀐 파일, 잘못된 등록, 없는 이름이 해당합니다.

## 한계

- 지문은 `SKILL.md`의 내용만 봅니다.
- `resolve_skill`은 모든 항목을 확인합니다. 파일 하나가 바뀌거나 없어지면 모든 조회를 거절합니다.
- symlink 폴더는 찾지 않습니다. `unlisted_skills`는 바로 아래 폴더와 `generated_root`만 봅니다.
- 경로는 POSIX 방식입니다. 역슬래시는 어디서나 거절하고, `~`는 풀지 않습니다.
- 저장해 두는 결과가 없어 조회할 때마다 파일을 읽습니다. 여러 번 찾는다면 한 번 기록하고 `resolve_skill`을 부르세요.

## 잰 값

2026-11-19, macOS arm64(M5 Pro), Python 3.12.8, 아홉 번. `docs/bench/derive.json`.

| 항목 | 최소 | 중앙값 |
| --- | --- | --- |
| `canonical_policy_manifest`, skill 64개 | 97ms | 119ms |
| `resolve_canonical_skill`, 이름 하나 | 82ms | 119ms |

## 다른 도구

| 필요한 것 | 더 맞는 도구 |
| --- | --- |
| skill을 설치하고 lock 파일로 폴더 전체를 확인 | [`npx skills`](https://github.com/vercel-labs/skills)(`skills-lock.json`) |
| Claude Code에서 skill을 찾아 쓰기만 | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| `SKILL.md` 형식 자체 | [Agent Skills 규격](https://agentskills.io/specification) |
| 파일을 고칠 수 있는 상대를 막기 | 서명한 commit과 코드 검토 |
