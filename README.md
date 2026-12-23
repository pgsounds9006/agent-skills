# agent-skills

## Codex 설치

Git과 Codex CLI를 설치한 뒤 터미널에서 다음 명령을 실행합니다.

```sh
codex plugin marketplace add pgsounds9006/agent-skills
codex plugin add pgsounds9006@agent-skills
```

설치 후 새 대화를 시작합니다. `agent-skills`는 이 저장소의 마켓플레이스 이름이고 `pgsounds9006`은 플러그인 이름입니다.

## 스킬

| 호출명 | 역할 |
| --- | --- |
| [`$pgsounds9006:software-development`](plugins/pgsounds9006/skills/software-development/SKILL.md) | 개발 과정에서 근거와 가정을 구분하고, 무엇을 탐색하고 검증하고 단순화할지 판단합니다. |
| [`$pgsounds9006:software-design`](plugins/pgsounds9006/skills/software-design/SKILL.md) | 논리적 경계와 Protobuf 입출력 계약을 설계하고 검토합니다. 명시적으로 호출할 때만 적용됩니다. |
| [`$pgsounds9006:code-conventions`](plugins/pgsounds9006/skills/code-conventions/SKILL.md) | 코드를 작성하거나 검토할 때 가독성과 모듈 구성을 점검합니다. |
| [`$pgsounds9006:ui-design`](plugins/pgsounds9006/skills/ui-design/SKILL.md) | 사용자가 무엇을 알아차리고 어떻게 조작해야 하는지에 맞춰 화면 배치와 컴포넌트의 책임을 정합니다. |

## 업데이트

```sh
codex plugin marketplace upgrade agent-skills
codex plugin add pgsounds9006@agent-skills
```

새 대화에서 변경 사항을 확인합니다.

## 스킬 추가

[플러그인의 skills 폴더](plugins/pgsounds9006/skills)에 스킬 이름으로 디렉터리를 만들고 `SKILL.md`를 추가합니다. 파일 상단의 YAML에 폴더명과 같은 `name`과 사용 조건을 담은 `description`을 적습니다. 배포할 때는 [plugin.json](plugins/pgsounds9006/plugin.json)의 `version`을 올립니다. 같은 플러그인에 스킬을 추가할 때는 마켓플레이스 목록을 수정할 필요가 없습니다.
