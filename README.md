# Dream Archive — 깃허브 업로드 & 관리자 연결 방법

모바일용 드림 아카이브 사이트입니다. `index.html` 파일 하나로 동작하고, 관리자가 고친 내용은 Firebase(무료 요금제)에 저장되어 방문자 모두에게 보입니다.

## 파일 구성
- `index.html` — 사이트 전체 (디자인·기능 포함)
- `firestore.rules` — Firebase 보안 규칙 (관리자만 수정 가능하게)
- `README.md` — 이 안내문

## 1. 깃허브에 올리기
1. GitHub에서 New repository 만들기 (예: `dream-archive`, Public)
2. Add file → Upload files로 `index.html`, `firestore.rules`, `README.md` 업로드 → Commit
3. Settings → Pages → Branch를 `main` / `/(root)`로 선택 → Save
4. 1~2분 뒤 `https://아이디.github.io/dream-archive/` 주소로 열립니다.

여기까지만 하면 "미리보기 모드"라서 관리자가 고친 내용이 그 브라우저에만 저장됩니다. 모두가 보게 하려면 아래 2번을 진행하세요.

## 2. Firebase 연결 (모두에게 보이게)
1. https://console.firebase.google.com → 프로젝트 추가 (Google 애널리틱스는 꺼도 됨)
2. 프로젝트 홈에서 웹 앱 추가(</> 아이콘) → 앱 이름 입력 → 나오는 `firebaseConfig` 값 복사
3. 깃허브에서 `index.html` 편집(연필 아이콘) → 스크립트 위쪽의
   `const FIREBASE_CONFIG = null;` 을 아래처럼 바꾸고 Commit
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```
4. Firebase 콘솔 → Authentication → 시작하기 → 로그인 방법에서 "이메일/비밀번호" 사용 설정
5. Authentication → 설정 → 승인된 도메인에 `아이디.github.io` 추가
6. Firestore Database → 데이터베이스 만들기 (프로덕션 모드, 서울 asia-northeast3 권장)
7. Firestore → 규칙 탭에 `firestore.rules` 내용을 그대로 붙여넣고 게시
8. 사이트를 열고 맨 아래 "관리자" → 아이디·비밀번호를 처음 설정 (이후 이 계정으로만 로그인 가능)

## 관리자로 할 수 있는 것
- HOME: 이름(영문·일본어), 두 번째 줄, 사진 아래 작은 글씨(커미션주 등) 수정
- HOME 폴라로이드: 여러 장 추가, 아래 칸 글씨, 순서(← →) 변경, 수정·삭제
- 외관 / 프리포토 백업 / 드림주 프카: 사진 여러 장 올리기, 링크로 추가, 순서 바꾸기, 삭제
- 캐릭터 설정: 캐릭터별 이름·이미지·설정 글 추가·수정
- 서사: 소제목과 글 추가·수정
- 영상: 유튜브 링크와 제목 추가 (썸네일은 자동, 원하면 직접 올린 이미지로 교체)
- 틀(디자인)은 바뀌지 않고 내용만 수정됩니다.

## 폰트
- 영문·한글: 그리운 묘은흘림체 (눈누, 제작 그리운 X 묘은) — 웹사이트 사용·웹폰트 임베딩 허용, 폰트 파일 개작·판매 금지
- 일본어: M PLUS Rounded 1c (Google Fonts, 묘은흘림체에 일본어 글자가 없어서 대신 표시)

## 알아두면 좋은 점
- 사진은 Firebase Storage(유료 전환 필요) 대신 Firestore에 자동 압축(최대 2000px, 장당 약 0.9MB 이하)해서 저장합니다. 무료 요금제로 충분합니다.
- 무료 한도: 하루 읽기 5만 회. 방문 1번에 "내용 1회 + 보이는 사진 수"만큼 읽습니다.
- `apiKey`는 공개되어도 괜찮은 값입니다. 수정 권한은 보안 규칙으로 관리자만 갖습니다.
- 관리자 아이디/비밀번호를 잊었을 때: Firebase 콘솔 Authentication에서 해당 사용자를 삭제하고, Firestore의 `archive/config` 문서를 삭제한 뒤 사이트에서 다시 설정하세요. 올린 내용은 그대로 남습니다.
- 아티팩트(미리보기)에서 넣은 내용은 그 브라우저에만 저장되어 있어서 깃허브 사이트로 옮겨지지 않습니다. 깃허브 사이트에서 관리자로 로그인해 다시 넣어 주세요.
