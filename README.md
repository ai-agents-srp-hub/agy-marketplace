# Antigravity Marketplace (`agy-marketplace`)

`https://github.com/ai-agents-srp-hub` Organization에서 제공하는 **Google Antigravity** 전용 플러그인 마켓플레이스 카탈로그 저장소입니다.

## 등록된 플러그인 목록

| 플러그인 | 버전 | 설명 | 저장소 |
| :--- | :---: | :--- | :--- |
| `agy-plugin-merge-request-pipeline` | `2.1.2` | `git worktree` 격리 환경 기반 `develop` → `main` 순차 PR/MR 생성, 머지 완료 실시간 감지 및 Fast-Forward 동기화 파이프라인 | [agy-plugin-merge-request-pipeline](https://github.com/ai-agents-srp-hub/agy-plugin-merge-request-pipeline) |

| `agy-plugin-docs-governance` | `1.0.0` | `STD-DOC-001` 표준 기반 프로젝트 문서(`docs/`)·통합 Wiki·이슈 거버넌스 상시 규칙 및 내용별 6개 전문 스킬 올인원 번들 | [agy-plugin-docs-governance](https://github.com/ai-agents-srp-hub/agy-plugin-docs-governance) |

## 설치 방법

Google Antigravity CLI(`agy`)에서 각 플러그인 저장소 URL로 직접 설치할 수 있습니다.

```bash
# Antigravity Merge Request Pipeline 설치
agy plugin install https://github.com/ai-agents-srp-hub/agy-plugin-merge-request-pipeline

# Antigravity Docs Governance 설치
agy plugin install https://github.com/ai-agents-srp-hub/agy-plugin-docs-governance

# 설치된 플러그인 확인
agy plugin list
```

## 카탈로그 검증 방법

`marketplace.json`은 `agy plugin validate` 공식 규격(`source.url` + `source.sha256`)을 준수합니다.

```bash
agy plugin validate ./marketplace.json
```

## 플러그인 추가 및 버전 갱신 가이드

Antigravity의 `marketplace.json`은 무결성 검증을 위해 불변(immutable) 아카이브 URL(커밋 SHA 또는 릴리스 태그 `.zip`)과 `sha256` 해시를 요구합니다. 대상 플러그인의 `main` 브랜치가 갱신되면 아래 절차로 `marketplace.json`을 업데이트하십시오.

```bash
REPO="agy-plugin-merge-request-pipeline"
SHA="$(git ls-remote https://github.com/ai-agents-srp-hub/${REPO}.git refs/heads/main | awk '{print $1}')"
URL="https://github.com/ai-agents-srp-hub/${REPO}/archive/${SHA}.zip"
DIGEST="$(curl -sSL "$URL" | sha256sum | awk '{print $1}')"
echo "url:    $URL"
echo "sha256: $DIGEST"
```

## 라이선스

[Apache License 2.0](./LICENSE)
