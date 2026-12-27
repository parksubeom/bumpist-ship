# Bumpist 저장소 다섯 개를 한 폴더에서 고치기

[README로 돌아가기](../README.md)

```bash
git clone https://github.com/parksubeom/bumpist-ship.git
bash bumpist-ship/scripts/dev-workspace.sh ~/code/bumpist
cd ~/code/bumpist && pnpm install
```

bumpist-design, bumpist-agents, bumpist-code, bumpist-ship, claude-distill을 나란히 받고, 하나의 pnpm 작업 공간으로 묶어요. npm에 배포하기 전에 다른 저장소의 바뀐 패키지를 바로 써 볼 수 있어요. Windows에서는 Git Bash로 실행해요.
