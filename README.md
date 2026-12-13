<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-ship" width="100%"></h1>

<p align="center">
  <img alt="최신 태그" src="https://img.shields.io/github/v/tag/parksubeom/bumpist-ship?style=flat-square&color=4F46E5&label=tag">
  <img alt="라이선스: MIT" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square">
</p>

GitHub Actions에서 한 줄로 불러 쓰는 재사용 워크플로 세 개예요. 저장소마다 검사와 배포 설정을 복사하지 않고 여기 있는 것을 불러 쓰면, 고칠 때도 이곳 한 군데만 고치면 돼요.

| 워크플로 | 하는 일 |
| --- | --- |
| `ci.yml` | 설치, 타입 검사, 린트, 테스트, 빌드, 스키마 검사를 돌리고 결과를 JSON 보고서로 남겨요 |
| `deploy.yml` | PR마다 Vercel 미리보기, main은 운영으로 배포하고 주소를 PR 댓글로 남겨요 |
| `publish.yml` | Changesets로 버전을 올리고, 토큰 없이 trusted publishing으로 npm에 배포해요 |

그 밖에 Renovate 공용 설정과, Bumpist 저장소 다섯 개를 한 폴더에 받는 스크립트가 있어요.

> [!NOTE]
> 최신 고정 태그는 v0.3.0이에요. `ci.yml`은 bumpist-design과 bumpist-agents의 PR 검사에, `publish.yml`은 bumpist-design의 npm 배포에 쓰고 있어요. `deploy.yml`은 아직 실제 프로젝트에 붙여 돌려 본 적이 없어요.

세 워크플로 모두 pnpm을 쓰는 저장소용이에요. `pnpm-lock.yaml`이 있어야 해요.

## 검사 (ci.yml)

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

## 미리보기와 운영 배포 (deploy.yml)

저장소에 `.github/workflows/deploy.yml`을 만들어요.

```yaml
name: deploy
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
  pull-requests: write
jobs:
  deploy:
    uses: parksubeom/bumpist-ship/.github/workflows/deploy.yml@v0
    with:
      environment: ${{ github.event_name == 'push' && 'production' || 'preview' }}
    secrets:
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```

비밀값 세 개를 저장소에 넣어요.

1. 프로젝트 폴더에서 `npx vercel link`를 실행하면 `.vercel/project.json`이 생겨요. 그 안의 `orgId`와 `projectId`를 넣어요.

   ```sh
   gh secret set VERCEL_ORG_ID --body "<orgId>"
   gh secret set VERCEL_PROJECT_ID --body "<projectId>"
   ```

2. Vercel 계정 설정의 Tokens에서 토큰을 만들고 `gh secret set VERCEL_TOKEN`을 실행해 붙여 넣어요.
3. Vercel이 GitHub 연동으로 한 번 더 배포하지 않게 `vercel.json`에 `{ "git": { "deploymentEnabled": false } }`를 적어요.

PR을 올리면 미리보기 주소가 PR 댓글로 달리고, `quality-deploy` 아티팩트에 `previewUrl`로 남아요. main에 합치면 운영 주소로 배포돼요. 포크에서 온 PR은 비밀값을 받을 수 없어서 배포를 건너뛰어요.

## npm 배포 (publish.yml)

[Changesets](https://github.com/changesets/changesets)를 쓰는 저장소용이에요(`pnpm add -D @changesets/cli && pnpm changeset init`). `.github/workflows/release.yml`을 만들어요.

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
  id-token: write
jobs:
  publish:
    uses: parksubeom/bumpist-ship/.github/workflows/publish.yml@v0
```

npm 토큰은 필요 없어요. GitHub가 실행마다 발급하는 신원 증명으로 npm에 로그인하는 trusted publishing을 써요. 대신 npm 쪽에 이 워크플로를 믿어도 된다고 한 번 알려 줘야 해요.

1. npmjs.com에서 패키지마다 Settings > Trusted Publisher > GitHub Actions를 골라요.
2. 저장소는 **이 워크플로를 부르는 저장소**, 워크플로 파일은 **`release.yml`**(부르는 쪽 파일 이름)을 적어요. `publish.yml`이 아니에요. npm은 실제로 배포 명령을 돌린 파일이 아니라 맨 처음 불린 워크플로를 확인해요.
   패키지 `package.json`의 `repository.url`도 이 저장소 주소여야 해요.
3. 바로 배포(publish)를 허용해요. 스테이징만 허용하면 배포가 안 돼요.
4. 등록하고 2일 안에 한 번도 배포하지 않으면 등록이 만료돼요. 다음 배포 직전에 등록해요.

npm에 아직 없는 새 패키지는 trusted publisher를 등록할 수 없어서, 첫 버전은 다른 방법으로 올려야 해요.

- **직접 올리기**: 메인테이너가 자기 컴퓨터에서 2단계 인증을 거쳐 `pnpm --filter <패키지> publish`로 올려요. 이 버전에는 provenance가 붙지 않아요.
- **토큰으로 올리기**: 2단계 인증을 건너뛰는 토큰을 `gh secret set NPM_TOKEN`으로 넣고 `jobs.publish`에 아래 두 줄을 더해요. npm은 2027년 1월에 이런 토큰으로 바로 배포하는 것을 막을 예정이라, 그 뒤에는 직접 올리기만 남아요.

  ```yaml
      secrets:
        NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
  ```

어느 쪽이든 trusted publisher는 그 패키지의 다음 배포 직전에 등록해요(2일 만료). 등록한 뒤 토큰과 위 두 줄을 지워요.

- main에 아직 반영하지 않은 changeset이 있으면 버전을 올리는 PR을 만들어요. 이 PR을 만들려면 저장소 Settings > Actions > General에서 "Allow GitHub Actions to create and approve pull requests"를 켜요.
- main의 버전이 npm에 아직 없으면 그 버전을 배포해요. provenance가 자동으로 붙어서 npm 페이지에 어느 커밋과 워크플로에서 만들었는지 표시돼요.
- 버전 올리기와 배포 명령은 `version-script`, `publish-script`로 바꿀 수 있어요. 기본은 `pnpm exec changeset version`, `pnpm exec changeset publish`예요.

## 버전 고르기

- **`@v0`**: v0 안에서 가장 최근 고정 태그를 따라가요. 지금은 v0.3.0과 같아요. 보통은 이걸 써요.
- **`@v0.3.0`**: 언제나 같은 코드예요. 워크플로가 바뀌는 게 싫을 때 써요. v0.2.0의 `publish.yml`은 npm 토큰이 꼭 있어야 하고, v0.1.0에는 `ci.yml`만 있어요.

태그를 언제, 어떻게 옮기는지는 [RELEASING.md](./RELEASING.md)에 있어요.

<details>
<summary>의존성 업데이트 공용 설정 (Renovate)</summary>

[Renovate](https://github.com/apps/renovate) 앱을 설치하고 저장소에 `renovate.json`을 만들어요.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>parksubeom/bumpist-ship//renovate/default"]
}
```

- 업데이트 제안은 매주 월요일 오전 9시 전(한국 시간)에 와요.
- `@bumpist/*`, `bumpist-code`, `claude-distill`은 한 묶음으로, 요일과 상관없이 와요.
- 이 설정은 태그가 아니라 이 저장소의 main에서 읽혀요. 여기를 고치면 쓰는 저장소 모두에 바로 적용돼요.

</details>

<details>
<summary>Bumpist 저장소 다섯 개를 한 폴더에서 고치기</summary>

```bash
git clone https://github.com/parksubeom/bumpist-ship.git
bash bumpist-ship/scripts/dev-workspace.sh ~/code/bumpist
cd ~/code/bumpist && pnpm install
```

bumpist-design, bumpist-agents, bumpist-code, bumpist-ship, claude-distill을 나란히 받고, 하나의 pnpm 작업 공간으로 묶어요. npm에 배포하기 전에 다른 저장소의 바뀐 패키지를 바로 써 볼 수 있어요. Windows에서는 Git Bash로 실행해요.

</details>

## 아직 없는 것

- 미리보기 주소에서 화면, 접근성, 성능을 자동으로 점검하는 검사
- CI 안에서 데이터베이스 권한을 확인하는 검사
- GitHub Actions가 아닌 CI(GitLab, Jenkins)와 npm·yarn 저장소 지원

<details>
<summary>다른 도구와 주고받는 파일 형식</summary>

- C5 품질 보고서: 검사 항목별 결과, 실패한 규칙 번호, 미리보기 주소 ([스키마](https://parksubeom.github.io/bumpist-ship/schemas/quality/v0.json))

</details>

## Bumpist 저장소

따로 써도 되고, 함께 쓰면 위의 파일 형식으로 서로 이어져요.

| 저장소 | 들어 있는 것 |
| --- | --- |
| [bumpist-code](https://github.com/parksubeom/bumpist-code) | Claude Code가 작업 전에 읽는 프론트엔드 규칙과 스킬 (Vue, React, Next.js) |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | 디자인 토큰과 React 부품 (`@bumpist/tokens`, `@bumpist/ui`) |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | 아이디어를 Next.js 서비스로 만드는 Claude Code 플러그인 |
| **bumpist-ship** (여기) | GitHub Actions 재사용 워크플로: 검사, Vercel 배포, npm 배포 |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Claude Code 세션에서 알게 된 것과 함정을 기록하는 훅 |

## 라이선스

MIT
