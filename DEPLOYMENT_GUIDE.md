# 🚀 GitHub Pages 배포 가이드

이 문서는 식물 관리 사이트를 GitHub Pages로 배포하는 방법을 안내합니다.

## 📋 준비물

- GitHub 계정
- 이 폴더의 모든 파일

## 🛠️ 배포 단계

### 1단계: GitHub 저장소 생성

1. GitHub (https://github.com)에 로그인
2. 우측 상단의 `+` 버튼 클릭 → `New repository` 선택
3. 저장소 이름 입력 (예: `plant-care`)
4. Public 선택 (무료 GitHub Pages를 사용하려면 필수)
5. `Create repository` 클릭

### 2단계: 파일 업로드

**방법 A: 웹 인터페이스 사용 (초보자 추천)**

1. 생성된 저장소 페이지에서 `uploading an existing file` 링크 클릭
2. 다음 파일들을 드래그 앤 드롭:
   - `index.html`
   - `README.md`
   - `.gitignore` (선택사항)
3. 하단의 `Commit changes` 클릭

**방법 B: Git 사용 (개발자용)**

```bash
# 터미널에서 실행
cd plant-care-site
git init
git add .
git commit -m "Initial commit: 식물 관리 사이트"
git branch -M main
git remote add origin https://github.com/[사용자명]/[저장소명].git
git push -u origin main
```

### 3단계: GitHub Pages 활성화

1. 저장소 페이지에서 `Settings` 탭 클릭
2. 왼쪽 메뉴에서 `Pages` 클릭
3. Source 섹션에서:
   - Branch: `main` 선택
   - Folder: `/ (root)` 선택
4. `Save` 클릭

### 4단계: 배포 확인

- 1-2분 후 페이지 상단에 배포 URL이 표시됩니다
- URL 형식: `https://[사용자명].github.io/[저장소명]/`
- 이 URL을 스마트폰 홈화면에 추가하여 앱처럼 사용 가능!

## 📱 스마트폰 홈화면에 추가하기

### iOS (Safari)

1. Safari에서 사이트 접속
2. 하단의 공유 버튼 (▢↑) 탭
3. "홈 화면에 추가" 선택
4. 이름 입력 후 "추가" 탭

### Android (Chrome)

1. Chrome에서 사이트 접속
2. 우측 상단 메뉴 (⋮) 탭
3. "홈 화면에 추가" 선택
4. 이름 입력 후 "추가" 탭

## 🔄 사이트 업데이트하기

1. 저장소 페이지에서 `index.html` 클릭
2. 연필 아이콘 (Edit) 클릭
3. 내용 수정
4. 하단의 `Commit changes` 클릭
5. 1-2분 후 자동으로 사이트에 반영됨

## ⚠️ 주의사항

- 저장소는 반드시 **Public**이어야 무료 GitHub Pages 사용 가능
- 배포 후 변경사항이 반영되기까지 1-2분 소요
- 브라우저 캐시 때문에 업데이트가 안 보이면 페이지 새로고침 (Ctrl+F5 또는 Cmd+Shift+R)

## 🆘 문제 해결

### 사이트가 안 열려요
- Settings → Pages에서 배포 상태 확인
- 초록색 체크 표시가 나올 때까지 대기

### 404 에러가 나요
- 파일 이름이 정확히 `index.html`인지 확인
- 저장소가 Public인지 확인

### 스타일이 안 나와요
- 브라우저 캐시 삭제 후 재접속
- 시크릿 모드에서 테스트

## 💡 추가 팁

- **커스텀 도메인**: Settings → Pages에서 자신의 도메인 연결 가능
- **HTTPS**: GitHub Pages는 자동으로 HTTPS 제공
- **무료**: 트래픽 제한 없이 완전 무료!

---

문제가 있으면 GitHub 저장소의 Issues 탭에 문의하세요! 💚
