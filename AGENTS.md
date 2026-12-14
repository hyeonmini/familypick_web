# FamilyPick 웹 — AGENTS.md

프로젝트 ID: `familypick-web`. 공개 저장소이고, `main` 브랜치의 파일이 웹에 공개된다. 내부 문서를 두지 않는다.
이 파일만 `_config.yml`에서 제외했다. `.nojekyll`을 다시 넣으면 제외가 풀린다.

## 빌드
```bash
python3 scripts/build_site.py --html-only  # 10개 언어 HTML만
python3 scripts/build_site.py              # 이미지 변환까지. macOS sips와 cwebp 필요
```

## 규칙
- 모든 언어의 `index.html`은 생성물이다. `scripts/template.html`과 `scripts/i18n_data.py`를 고치고 다시 빌드한다.
- 문구는 한국어를 먼저 확정하고, 각 언어로 직역하지 않고 자연스럽게 다시 쓴다.
- 특정 외부 앨범 앱 이름에 의존하는 문구를 쓰지 않는다.
- `main`에 push하면 바로 공개된다. 승인받고 한다.
