# 검사 붙이기 (ci.yml)

[README로 돌아가기](../README.md)

이 워크플로는 pnpm을 쓰는 저장소용이에요. `pnpm-lock.yaml`이 있어야 해요.

저장소에 `.github/workflows/ci.yml`을 만들고 이렇게 적어요.

```yaml
name: ci
on: [pull_request, push]
jobs:
  ci:
    uses: parksubeom/bumpist-ship/.github/workflows/ci.yml@v0
```

다음 PR부터 `ci / ci` 검사가 붙어요.

- `package.json`의 `typecheck`, `lint`, `test`, `build`, `check:schemas`를 이 순서로 돌려요. 없는 스크립트는 건너뛰어서, 처음부터 다 갖추지 않아도 붙일 수 있어요.
- 결과는 `quality-ci` 아티팩트(C5 형식 JSON)로 남아요. 긴 로그를 뒤지지 않아도 어떤 검사가 실패했는지 파일로 볼 수 있어요.
- Node 버전은 `with: { node-version: "24" }`, 하위 폴더의 패키지는 `with: { working-directory: apps/web }`으로 바꿔요. 기본은 Node 22와 저장소 루트예요.

## 다른 도구와 주고받는 파일 형식

- C5 품질 보고서: 검사 항목별 결과, 실패한 규칙 번호, 미리보기 주소 ([스키마](https://parksubeom.github.io/bumpist-ship/schemas/quality/v0.json))
