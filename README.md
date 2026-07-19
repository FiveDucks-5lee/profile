# 이유찬 | Profile Site

노션 프로필(CV 버전 + 대외활동 버전)을 바탕으로 만든 개인 프로필 웹사이트입니다.
`index.html` 파일 하나로 동작하는 정적 사이트라 별도 설치·빌드가 필요 없습니다.

## 구성

- **랜딩**: 이름 + 소개 문구, CV / 대외활동 두 카드 중 선택
- **📄 CV 버전** (`#cv`): 학력·연구·경력 중심의 정식 이력. 상단 "PDF로 저장" 버튼으로 인쇄/PDF 저장 가능
- **🌱 대외활동 버전** (`#about`): 활동·프로젝트 중심 소개 (타임라인 형식)
- 다크/라이트 테마 토글 (우측 상단 🌙 버튼, 선택 기억됨)

## 로컬에서 미리보기

`index.html` 파일을 더블클릭하면 브라우저에서 바로 열립니다.

## GitHub Pages로 배포하기

### 방법 A — 웹에서 업로드 (가장 쉬움)

1. [github.com/new](https://github.com/new) 에서 새 저장소 생성 (예: `profile`) — **Public** 선택
2. 저장소 페이지에서 **uploading an existing file** 링크 클릭 → `index.html`과 `README.md`를 드래그해서 업로드 → **Commit changes**
3. 저장소의 **Settings → Pages** 메뉴로 이동
4. "Build and deployment" 에서 Branch를 **main**, 폴더를 **/ (root)** 로 선택 → **Save**
5. 1~2분 후 `https://<깃허브아이디>.github.io/profile/` 주소로 접속 가능

### 방법 B — 터미널에서 (git 사용)

```bash
cd /mnt/d/yuchan-profile
git init
git add .
git commit -m "프로필 사이트 첫 배포"
git branch -M main
git remote add origin https://github.com/<깃허브아이디>/<저장소이름>.git
git push -u origin main
```

이후 위 방법 A의 3~5단계(Settings → Pages 설정)를 진행하면 됩니다.

> 💡 저장소 이름을 `<깃허브아이디>.github.io` 로 만들면
> `https://<깃허브아이디>.github.io/` 처럼 더 짧은 주소를 쓸 수 있습니다.

## 내용 수정

모든 내용(경력, 활동, 연락처 등)은 `index.html` 안에 직접 들어 있습니다.
노션 프로필을 수정한 뒤 사이트에도 반영하고 싶으면, Claude에게 "노션 내용 반영해서 업데이트해줘"라고 요청하면 됩니다.
