# 미리보기와 운영 배포 (deploy.yml)

[README로 돌아가기](../README.md)

이 워크플로는 pnpm을 쓰는 저장소용이에요. `pnpm-lock.yaml`이 있어야 해요.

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
