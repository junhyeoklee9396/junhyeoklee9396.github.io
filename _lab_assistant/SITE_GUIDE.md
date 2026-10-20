# 이 사이트의 관례 (Lab Assistant)

- 템플릿: academicpages (Minimal Mistakes 기반). 배포는 `.github/workflows/jekyll.yml` (master 에 push → GitHub Actions → Pages).
- **CV 가 단일 원본**: `_data/cv.json` (앱의 🧑‍🎓 CV 빌더). [🌐 사이트에 반영] 이 아래 파일을 CV 기준으로 다시 만든다:
  - `_config.yml` 의 title·name·description·author(사이드바 프로필)
  - `_pages/about.md` 의 표시된 블록 (블록 밖의 글은 그대로 둔다)
  - `_pages/cv.md` (전체), `_publications/`·`_talks/`·`_portfolio/` 의 `generated: lab-assistant-cv` 파일, `_data/navigation.yml`
  - 그래서 위 파일을 직접 고치면 다음 반영 때 덮어써진다 → **내용은 CV 빌더에서**, 모양(레이아웃·스타일)은 `_sass`·`_includes`·`_layouts` 에서 고친다.
  - 자동 생성이 아닌 논문·발표 파일(직접 만든 .md, `generated` 없음)은 건드리지 않는다.
- 프로필 사진: `images/profile.png` 를 바꾼다 (`_config.yml` author.avatar).
- PDF CV: CV 빌더의 📄 PDF 만들기 → `cv/cv.pdf` → 반영할 때 `files/cv.pdf` 로 복사, CV 페이지에 링크.
- 이 폴더(`_lab_assistant/`)·`cv/` 는 사이트에 올라가지 않는다 (`_config.yml` exclude).
