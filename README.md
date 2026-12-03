# AI Melody Studio PWA

## 배포
1. 압축을 풀고 파일을 GitHub 저장소 루트에 업로드합니다.
2. GitHub 저장소 Settings → Pages에서 배포 브랜치와 폴더를 지정합니다.
3. 생성된 HTTPS 주소로 접속합니다.
4. Android Chrome: 메뉴 → 앱 설치 또는 홈 화면에 추가.
5. Windows/Mac Chrome 또는 Edge: 주소창 설치 아이콘 또는 브라우저 메뉴의 앱 설치.
6. iPhone/iPad: Safari 공유 메뉴 → 홈 화면에 추가.

`index.html`을 파일로 직접 열면 기본 UI는 볼 수 있지만 서비스워커와 PWA 설치는 작동하지 않습니다. HTTPS 또는 localhost에서 실행해야 합니다.

## 현재 범위
- 로컬 규칙 기반 멜로디 생성 및 Web Audio 합성
- 악기 선택, 합주/솔로, 음량 조절, BPM 메트로놈
- 서비스워커 오프라인 캐시
- 실제 생성형 AI 서버 연결, 프로젝트 클라우드 동기화, WAV/MIDI 내보내기는 아직 포함되지 않았습니다.
