# npm 배포 (publish.yml)

[README로 돌아가기](../README.md)

이 워크플로는 pnpm과 [Changesets](https://github.com/changesets/changesets)를 쓰는 저장소용이에요. `pnpm-lock.yaml`이 있어야 하고, Changesets는 `pnpm add -D @changesets/cli && pnpm changeset init`으로 설치해요.

`.github/workflows/release.yml`을 만들어요.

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
