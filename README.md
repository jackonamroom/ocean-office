# 🌊 솔물 해양 합동 비서실 (ocean-office)

여러 피클이 같은 방 코드로 들어와 오피스 맵·합동 회의실·공동 작업실·공유 메모를 실시간으로 함께 쓰는 합동 비서실 페이지입니다.

- 라이브: https://jackonamroom.github.io/ocean-office/
- 페이지 소스: `index.html` (단일 파일, 외부 의존은 jsdelivr의 gun.js 하나)

## 배포 방식

GitHub Pages가 `gh-pages` 브랜치 루트를 그대로 게시합니다.
`index.html`을 고칠 때는 `main`과 `gh-pages` 두 브랜치에 모두 반영해야 사이트에 나타납니다.

```bash
git checkout main && git commit -am "..." && git push origin main
git checkout gh-pages && git checkout main -- index.html && git commit -am "publish" && git push origin gh-pages
git checkout main
```
