# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

"레몬탱"이라는 프로덕트 디자이너의 1페이지 포트폴리오 사이트. 빌드 도구나 패키지 매니저 없이 `index.html` 단일 파일로 구성된다.

## 실행

브라우저에서 직접 파일을 열면 된다. 별도 서버나 빌드 과정이 없다.

```bash
open index.html
```

라이브 리로드가 필요하면 Python이나 VS Code Live Server를 사용한다.

```bash
python3 -m http.server 8080
```

## 아키텍처

`index.html` 하나에 HTML/CSS/JS가 모두 인라인으로 작성되어 있다. 외부 의존성은 CDN으로 로드한 Tailwind CSS뿐이다.

### 스타일링 패턴

커스텀 CSS(`<style>` 8~145번째 줄)와 Tailwind 유틸리티 클래스를 혼용한다.

- **CSS 변수**: `:root`에 파스텔 컬러 팔레트 정의 (`--pastel-blue`, `--pastel-purple`, `--pastel-green`, `--light-bg`)
- **커스텀 클래스**: `.gradient-blue-purple`, `.gradient-purple-green`, `.gradient-blue-green` — 파스텔 컬러 변수 기반 그라디언트
- **다크모드**: Tailwind `dark:` 접두사 방식. `<html>` 요소에 `dark` 클래스를 토글해 활성화하며, 상태는 `localStorage('darkMode')`에 저장
- **애니메이션**: `.fade-in` 클래스 + `fadeInUp` 키프레임. IntersectionObserver가 요소가 뷰포트에 진입할 때 클래스를 부여함

### 섹션 구성

| 섹션 ID | 위치(줄) | 설명 |
|---------|----------|------|
| `#home` | 194~220 | 히어로: 아바타, 이름, 직함, CTA 버튼 |
| `#about` | 222~243 | 자기소개 텍스트 + 플레이스홀더 이미지 |
| `#skills` | 245~278 | 3개 스킬 카드 (`.skill-card`) |
| `#projects` | 280~349 | 3개 프로젝트 카드 (`.card-hover`) |
| `#contact` | 351~367 | 이메일 링크 |

### JavaScript 기능 (377~460번째 줄)

- 다크모드 토글 (localStorage 연동)
- 모바일 햄버거 메뉴 (`.active` 클래스 토글)
- 스크롤 시 네비게이션 그림자 추가
- IntersectionObserver 기반 `.fade-in` 애니메이션

## 콘텐츠 수정 시 주의사항

- 새 섹션을 추가할 때 네비게이션(`<nav>` 데스크탑 + `#mobileNav` 모바일 두 곳)에 링크를 모두 추가해야 한다.
- 섹션 제목에 그라디언트 밑줄을 넣으려면 `section-title` 클래스를 사용한다.
- 이미지/아이콘은 별도 파일 없이 이모지 또는 인라인 SVG로 처리한다.
- 다크모드 지원이 필요한 요소는 반드시 `dark:` 접두사 클래스를 함께 작성한다.
