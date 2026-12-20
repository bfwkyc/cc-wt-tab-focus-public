[English](README.en.md)

# cc-wt-tab-focus

Claude Code 응답 알림을 눌렀을 때 Windows Terminal의 해당 탭을 고르는 방법과 함정 정리. 개인 Windows 11 PC에서 검증한 기록이며, 도구가 아니라 노트다.

## 요약
- 탭 이름을 `cc-<이름>`으로 고정한다(`wt new-tab --title`, 프로필 `suppressApplicationTitle: true`로 앱이 제목을 못 바꾸게 함).
- 응답이 끝나면 토스트 링크에 `창 번호|탭 이름`을 넣는다. 창 번호와 탭 이름이 모두 없고 데스크톱 앱 창도 없을 때만 `sess-<세션 ID>`를 넣고, 클릭할 때 탭 기록(`tab-records`)과 `list-tab.txt`로 탭을 찾는다. 창 번호만 있으면 `claudefocus:<창 번호>`만 넣는다(최신 코드 기준, 이 PC에서 2026-12-19 두 번 시험 확인(사용자)).
- 클릭하면 UI Automation으로 탭 이름→번호를 찾고, `wt -w 0 focus-tab -t N`을 직접 호출한다.
- Windows Terminal 조상이 없고 데스크톱 앱 창이 있으면(예: Claude 데스크톱 앱) `WindowsApps\Claude_*` 프로세스의 창을 앞으로 올린다. 둘 다 없으면 `sess-<id>` 링크로 탭을 찾는다.
- 런처 `open-cc-tab.ps1`이 `-Shell`(Git Bash, PowerShell, cmd, WSL)과 `-Dir`(Windows 경로)로 고른 곳에 `cc-` 탭을 연다. `-Dir`에 WSL 경로(`~/example`)를 주면 `folder not found`로 끝난다(`Test-Path` 검사, 코드 확인). WSL 폴더는 `open-git-tab.ps1`이 `\\wsl$` 경로로 연다.

## 셸별 열기 방법
- Windows 셸: `wt -w new new-tab --title cc-<이름> -d "<폴더>" cmd /k "set CC_TAB_TITLE=cc-<이름>&& <실행>"`
- WSL: 같은 `cmd /k` 안에 `set WSLENV=CC_TAB_TITLE/u&& wsl.exe -d <배포판> --cd <경로>`를 넣는다. 이름은 Windows 쪽 `cmd`에서 설정해야 WSL을 거쳐 훅까지 전달된다. WSL 안에서만 설정하면 전달되지 않는다.
- WSL 안의 Claude Code는 Claude Code 설정 파일(`.claude/settings.json`)에 Stop 훅을 추가해야 토스트가 뜬다. 훅 명령은 Windows의 `toast-stop.ps1`을 `powershell.exe`로 호출한다.

## 함정
1. `cmd`의 `set X=val && ...`은 `&&` 앞 공백을 값에 넣는다. `set X=val&& ...`로 쓴다.
2. `wt`에 bash 옵션(`-lc`, `--login`)을 직접 넘기면 탭 제목이 붙지 않았다. `cmd /k`를 거친다.
3. `wt` 인자 안의 `;`는 명령 구분자다. `&&`를 쓴다.
4. `Start-Process`로 감싼 `wt -w 0 focus-tab`은 선택이 안 됐다. 직접 호출하면 됐다.
5. 콘솔 앱으로 빌드한 COM 서버는 Explorer 실행 때 콘솔 창을 띄운다. GUI 앱(winexe)으로 빌드한다.
6. `Get-Process`는 프로세스당 창 하나만 준다. 창 개수를 셀 때 쓰면 틀린다(마지막 활성 창이 잡힌다). 이 때문에 "창이 하나일 때" 규칙은 잘못 잡았고 없앴다.
7. 토스트의 사용자 지정 프로토콜 클릭은 이 PC에서 여러 번 실패했다. Windows 기본 `ms-settings:`는 열렸다. 직접 실행(`Start-Process`)은 된다. 현재는 `claudefocus` 프로토콜로 동작한다.
8. 같은 프로토콜 이름을 다른 도구의 설치 스크립트가 덮어쓰거나 지우면 토스트 클릭이 깨진다.
9. `Start-Process -ArgumentList`는 배열 항목을 따옴표 없이 공백으로 이어 붙인다. 공백이 있는 폴더 경로(예: `C:\example\sample folder`)가 쪼개져 `wt`가 공백 뒤 단어를 실행 파일로 받았다(0x80070002). `-d` 값은 따옴표로 감싼다.
10. 탭 이름 없이 연 세션(예: 기본 WSL 탭)은 옛 코드에서 토스트 클릭으로 탭을 고르지 못했고 창만 앞으로 올라왔다. 최신 코드는 `tag-tab.ps1`이 `cc-<세션 ID 앞 8자>`를 탭 이름으로 기록하고, Windows Terminal 창을 찾지 못하면 `sess-<id>` 링크로 클릭 때 탭을 찾는다(이 PC에서 2026-12-19 시험 확인).
11. 이름 없이 열린 세션의 답변을 다른 탭에서 한 경우 토스트는 그 세션의 탭을 가리킨다. 테스트할 때는 답변할 탭을 정확히 고른다.
12. 환경 변수 `CC_TAB_TITLE`이 상속돼 이미 닫힌 탭을 가리킬 수 있다. `tag-tab.ps1`은 그 이름의 탭이 실제로 있을 때만 기록하고, 없으면 아무것도 기록하지 않는다. `toast-stop.ps1`은 환경 변수를 읽지 않고 기록 파일만 읽는다. (근거: tag-tab.ps1 4~5행, toast-stop.ps1 100행)
13. 완료 알림은 토스트와 함께 세션 콘솔에 터미널 벨(BEL)을 보내 탭에 표시되게 한다. (근거: toast-stop.ps1 149행 이후)

## 관련 파일
아래 스크립트는 이 저장소에 없다.
- `toast-stop.ps1`: Stop 훅. 토스트를 만든다. Windows와 WSL의 `settings.json`이 이 파일을 호출한다.
- `register-focus-protocol.ps1`: `claudefocus:` 프로토콜을 HKCU에 등록한다.
- `focus-window.ps1`: 프로토콜 클릭을 받아 창을 앞으로 올린다. `sess-<id>` 링크는 클릭 때 `tab-records\<id>.front.txt`, `%USERPROFILE%\.claude\daemon\attach-journal`, `list-tab.txt` 순으로 탭 이름을 찾는다.
- `focus-tab.ps1`: UI Automation으로 탭 이름을 찾아 `wt focus-tab`을 호출한다.
- `open-cc-tab.ps1`: `cc-` 탭을 여는 런처.
- `tag-tab.ps1`: SessionStart 훅. 세션의 탭 이름을 `tab-records\<id>.txt`에, 시작 때 맨 앞 탭을 `<id>.front.txt`에 기록한다. 탭을 찾는 핵심 훅이다.
- `new-claude-tab.ps1`, `open-git-tab.ps1`: 탭을 여는 보조 스크립트. `open-git-tab.ps1`은 WSL `\\wsl$` 경로도 연다.
- `list-tab.txt`: 목록 창 탭 이름(마지막 대비값). `%USERPROFILE%\.claude\sessions`, `%USERPROFILE%\.claude\daemon\attach-journal`: 세션과 탭을 대응시키는 대비 기록.

문제가 생기면 스크립트와 같은 폴더의 `toast-stop.log`, `tag-tab.log`, `focus-window.log`, `focus-tab.log`를 본다.

## 이 PC에서 확인된 것
- 탭 이름 고정 + `focus-tab`으로 토스트 클릭 시 해당 탭 선택(사용자 확인).
- 데스크톱 앱 세션 토스트 클릭 시 데스크톱 창 전면(사용자 확인).
- 우클릭 메뉴 패키지(희소 패키지 + COM EXE)로 "폴더 우클릭 → 이름 붙은 Git Bash 탭 새 창" 동작.
- `C:\example` 폴더에서 Git Bash, PowerShell, cmd, WSL 탭을 모두 `cc-` 이름으로 열고, 토스트 클릭으로 맞는 탭 선택(사용자 확인).
- WSL 경로(`~/example/sample-repo`)를 `cc-` 탭으로 열고 토스트 클릭으로 맞는 탭 선택(사용자 확인).

## 아직 확인하지 못한 것
- 다른 PC, 다른 Windows 버전, 관리자 권한 터미널.
- 토스트 프로토콜 클릭 실패의 정확한 원인: 확정하지 못했다. 현재 `claudefocus`로 동작하므로 기능에는 필요 없다. 이름을 바꾸거나 다른 PC에 옮길 때만 조사한다.
- WSL 설정(훅, PATH)을 다른 배포판이나 다른 사용자에게 옮기는 경우.
