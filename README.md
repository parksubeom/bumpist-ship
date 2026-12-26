<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-ship" width="100%"></h1>

<p align="center">
  <img alt="최신 태그" src="https://img.shields.io/github/v/tag/parksubeom/bumpist-ship?style=flat-square&color=4F46E5&label=tag">
  <img alt="라이선스: MIT" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square">
</p>

GitHub 저장소에 자동 검사와 배포를 붙이는 설정이에요. 설정 파일에 이 저장소를 한 줄로 불러 두면, PR을 올릴 때마다 테스트와 빌드를 돌려요.

| 하고 싶은 일 | 쓰는 파일 |
| --- | --- |
| PR마다 타입, 린트, 테스트, 빌드 검사 | `ci.yml` |
| PR마다 Vercel 미리보기 주소 만들기, main은 운영 배포 | `deploy.yml` |
| npm 패키지 버전 올리기와 배포 | `publish.yml` |

> [!NOTE]
> v0.3.0이에요. 검사(`ci.yml`)와 npm 배포(`publish.yml`)는 Bumpist 저장소에서 쓰고 있어요. 미리보기 배포(`deploy.yml`)는 아직 실제 프로젝트에서 돌려 본 적이 없어요.

## 어떻게 쓰나요

[bumpist-agents](https://github.com/parksubeom/bumpist-agents)로 서비스를 만들면 세팅 단계에서 검사를 붙여 줘요. 따로 붙일 일이 없어요.

다른 저장소에 붙이려면 Claude Code에 이렇게 말해요.

```
https://github.com/parksubeom/bumpist-ship/blob/main/docs/ci.md 를 읽고 이 저장소에 자동 검사를 붙여 줘
```

배포를 붙일 때는 주소의 `ci.md`를 `deploy.md`(Vercel 미리보기와 운영 배포)나 `publish.md`(npm 배포)로 바꿔요.

직접 붙이려면 저장소에 `.github/workflows/ci.yml` 파일을 만들고 아래를 붙여 넣어요. 다음 PR부터 검사가 돌아요.

```yaml
name: ci
on: [pull_request, push]
jobs:
  ci:
    uses: parksubeom/bumpist-ship/.github/workflows/ci.yml@v0
```

세 워크플로 모두 pnpm을 쓰는 저장소용이에요.

## 아직 없는 것

- 미리보기 주소에서 화면, 접근성, 성능을 자동으로 점검하는 검사
- CI 안에서 데이터베이스 권한을 확인하는 검사
- GitHub Actions가 아닌 CI(GitLab, Jenkins)와 npm·yarn 저장소 지원

## 더 알아보기

- [검사 붙이기](docs/ci.md): 검사 순서, 결과 파일, Node 버전과 하위 폴더 설정
- [미리보기와 운영 배포](docs/deploy.md): Vercel 비밀값 세 개 넣는 법
- [npm 배포](docs/publish.md): 토큰 없이 배포하는 trusted publishing 등록 방법
- [버전 고르기](docs/versions.md): `@v0`와 `@v0.3.0`의 차이
- [의존성 업데이트 공용 설정](docs/renovate.md): Renovate
- [Bumpist 저장소 다섯 개를 한 폴더에서 고치기](docs/dev-workspace.md)

| 다른 Bumpist 저장소 | 들어 있는 것 |
| --- | --- |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | 아이디어 한 줄을 Next.js 서비스로 만드는 Claude Code 플러그인 |
| [bumpist-code](https://github.com/parksubeom/bumpist-code) | Claude Code가 작업 전에 읽는 프론트엔드 규칙 |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | 색, 간격 같은 디자인 값과 버튼 같은 부품 |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Claude Code가 작업하며 알게 된 것과 함정을 기록하는 훅 |

## 라이선스

MIT
