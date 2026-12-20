하루 플래너 PWA — Windows에서 무료 호스팅 후 iPhone 홈 화면에 설치

포함 파일
- index.html: 월간 플래너 앱
- manifest.webmanifest: 홈 화면 앱 설정
- sw.js: 오프라인 캐시
- icons/: 앱 아이콘

1) 무료 GitHub Pages 배포
1. https://github.com 에 로그인하고 New repository를 만듭니다. 예: haru-planner
2. 저장소를 Public으로 설정하면 GitHub Pages 무료 사용이 간단합니다.
3. 이 폴더 안의 파일/폴더 전체(index.html, manifest.webmanifest, sw.js, icons, README)를 저장소 루트에 업로드합니다.
4. 저장소 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택합니다.
5. Branch는 main, folder는 /(root)를 선택하고 Save를 누릅니다.
6. 배포가 끝나면 표시되는 주소(예: https://계정명.github.io/haru-planner/)를 iPhone으로 보냅니다.

2) iPhone 설치
1. iPhone의 Safari에서 GitHub Pages 주소를 엽니다.
2. 하단 공유 버튼을 누릅니다.
3. 홈 화면에 추가(Add to Home Screen)를 선택합니다.
4. 이름이 '하루 플래너'인지 확인하고 추가를 누릅니다.
5. 홈 화면의 아이콘으로 실행합니다.

사용/데이터 주의
- 할 일 데이터는 현재 브라우저의 localStorage에 저장됩니다. 같은 iPhone의 Safari에서 홈 화면 앱으로 사용해야 하며, 브라우저 데이터 삭제나 기기 변경 시 데이터가 사라질 수 있습니다.
- 이 패키지는 Mac/Xcode/Apple Developer 계정 없이 사용할 수 있습니다.
- HTTPS 주소가 필요하므로 GitHub Pages 같은 정적 호스팅에 게시해야 합니다.
- 앱 자체는 무료이며, GitHub Pages 사용 조건/정책은 GitHub 안내를 확인하세요.
