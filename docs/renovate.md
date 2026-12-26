# 의존성 업데이트 공용 설정 (Renovate)

[README로 돌아가기](../README.md)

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
