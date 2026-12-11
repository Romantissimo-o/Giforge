# Romantissimo Giforge

게임과 앱 홍보에 쓸 GIF와 짧은 영상을 만드는 Windows용 무료 편집기입니다. 직접 편집해도 되고, Claude Code나 Cursor 같은 AI 도구에 말로 시켜도 됩니다.

- **AI 도구에 시켜서 편집합니다.** 오른쪽 위 **AI 연결**을 누르면 AI 도구가 열려 있는 Giforge 창을 직접 편집합니다. "영상 위에 제목을 넣고 3초 동안 페이드 인 해 줘", "X·레딧·스팀용으로 한국어판과 영어판을 내보내 줘"처럼 말하면, 바뀌는 모습이 창에 바로 보이고 모두 Ctrl+Z로 되돌릴 수 있습니다. 창을 열지 않고 명령줄에서 내보낼 수도 있어서, 새 버전을 낼 때마다 홍보 소재를 다시 만드는 일을 자동화할 수 있습니다. 자세한 방법은 아래 "AI 도구·스크립트로 편집하기"에 있습니다.
- **GIF 모드**: 프레임 단위로 GIF를 다듬습니다. 프레임 삭제, 순서 뒤집기, 프레임 시간 조절을 할 수 있습니다.
- **영상 모드**: 트랙에 클립을 놓고 자르고 겹쳐서 편집합니다. 키프레임, 전환, 소리도 다룹니다.
- 트위터(X)·레딧·스팀 상점 사이즈 프리셋, 들어오기·나가기·반복 애니메이션 프리셋, 스프라이트 시트와 PNG 시퀀스 가져오기, 다국어 텍스트를 지원합니다.
- **GIF·MP4·WebM·PNG로 내보냅니다.** 내보내기 전에 플랫폼별 용량 한도를 미리 확인할 수 있고, 플랫폼 × 언어 조합을 한 번에 여러 개 내보낼 수 있습니다.
- 계정, 서버, 광고가 없습니다. 작업 파일은 내 PC에만 저장됩니다.

## 설치

1. [최신 릴리스](https://github.com/Romantissimo-o/Giforge/releases/latest)에서 `Giforge_<버전>_x64-setup.exe`를 받아 실행합니다.
2. 처음 실행하면 Windows SmartScreen이 "Windows의 PC 보호" 창을 띄울 수 있습니다. 코드 서명 인증서가 없는 무료 배포판이라서 나오는 경고입니다. **추가 정보 → 실행**을 누르십시오.
3. 설치는 내 사용자 계정에만 되며(관리자 권한 필요 없음), 시작 메뉴와 바탕화면에 Giforge가 생깁니다.

**업데이트**: 새 버전이 나오면 앱 오른쪽 위에 **업데이트 <버전>** 버튼이 뜹니다. 누르면 받아서 설치하고 다시 시작하며, 열려 있던 프로젝트와 저장하지 않은 편집은 다시 시작한 뒤에도 그대로 남아 있습니다.
모든 업데이트 파일은 서명돼 있어서, 앱은 서명이 맞는 파일만 설치합니다.

**제거**: Windows 설정 → 앱 → 설치된 앱 → Giforge → 제거.

### 요구 사항

- Windows 10 또는 11 (64비트)
- Microsoft Edge WebView2 런타임. Windows 11에는 기본으로 들어 있고, 없으면 설치 파일이 받아서 설치합니다.

## AI 도구·스크립트로 편집하기 (AI 연결)

MCP를 지원하는 AI 도구나 직접 짠 스크립트가 열려 있는 Giforge 창을 편집하게 할 수 있습니다.
"이 영상 위에 제목 넣고 3초 동안 페이드 인 해 줘" 같은 요청을 AI가 직접 처리하고, 바뀌는 모습은 창에서 바로 보이며 모두 Ctrl+Z로 되돌릴 수 있습니다.

1. Giforge 오른쪽 위 **AI 연결**을 누릅니다. 이 PC에 설치된 AI 도구를 찾아, 하나면 바로 열고 여럿이면 고르게 합니다.
   고른 도구는 Giforge에 연결된 채로 열립니다(앞의 점이 초록색이 됩니다). 연결한 동안에만 이 PC 안에서 연결을 받습니다.
   지원: Claude Code, Claude 데스크톱, Cursor, VS Code, Windsurf, Codex CLI, Gemini CLI. 도구에 따라 처음 한 번 승인이나 다시 시작이 필요하면 패널에 안내가 나옵니다.
   Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI는 한 번 연결하면 다른 폴더에서 연 세션에서도 "Giforge에서 ○○ 해 줘"라고 하면 바로 편집합니다.
2. 다른 도구를 쓰거나 직접 설정하려면 **AI 연결 → 직접 설정 (고급)**을 여십시오.
   - Claude Code에 전역 등록: `claude mcp add giforge --scope user -- "%LOCALAPPDATA%\Giforge\giforge-cli.exe" mcp`
   - 다른 도구: 터미널에서 `"%LOCALAPPDATA%\Giforge\giforge-cli.exe" setup`을 실행하면 도구별 설정(MCP)을 보여 줍니다.
   - 스크립트만 쓸 때는 **연결만 켜기**를 누르십시오.
3. 셸 명령을 실행할 수 있는 도구나 스크립트는 `giforge-cli`를 바로 써도 됩니다. 결과는 JSON입니다.

```bat
set GF="%LOCALAPPDATA%\Giforge\giforge-cli.exe"
%GF% help                                   & rem 명령 목록
%GF% state                                  & rem 열린 프로젝트 요약
%GF% text "봄 세일" --at 0 --duration 3 --size 64
%GF% render preview.png --t 1               & rem 한 프레임을 PNG로
%GF% export-project promo.gifproj out --format gif --platforms twitter,reddit
```

`export-project`는 창을 열지 않고 저장된 프로젝트를 내보내므로, 연결하지 않아도 되고 배치 작업에도 쓸 수 있습니다.

## 알려진 한계

- **아이폰 기본 촬영 영상(HEVC)** 은 그래픽 장치가 HEVC를 지원하는 PC에서 바로 열립니다. 지원하지 않는 PC에서는 가져올 때 Windows가 H.264로 바꿔서 넣으며, 이때 Microsoft Store의 "HEVC 비디오 확장"이 설치돼 있어야 합니다. 확장을 설치할 수 없다면 아이폰에서 설정 → 카메라 → 포맷 → "높은 호환성"을 고르십시오. 처음부터 H.264로 찍힙니다.
- **ProRes 영상은 읽지 못합니다.** H.264로 변환해 가져오십시오.
- Windows N 에디션에서 MP4 내보내기와 소리 재생을 하려면 [미디어 기능 팩](https://support.microsoft.com/topic/media-feature-pack-list-for-windows-n-editions-c1c6fffa-d052-8338-7a79-a4bb980a700a)이 필요합니다.
- 큰 영상 여러 개를 한 프로젝트에 넣으면 메모리를 많이 씁니다.

## 버그 신고·건의

[Issues](https://github.com/Romantissimo-o/Giforge/issues)에 남겨 주십시오. 버전(앱 오른쪽 위 또는 설치된 앱 목록), Windows 버전, 재현 순서를 적어 주시면 도움이 됩니다.
무료로 배포하는 소프트웨어라 답변이나 수정 시점은 보장하지 않습니다.

## 라이선스

Giforge는 Romantissimo Inc.가 만든 **무료 소프트웨어(프리웨어)** 입니다. 소스 코드는 공개하지 않습니다.
개인 용도와 상업 용도 모두 무료로 쓸 수 있고, Giforge로 만든 결과물의 권리는 만든 사람에게 있습니다.
판매와 다른 곳에 올려 재배포하는 것은 허락하지 않습니다. 자세한 내용은 [EULA.txt](EULA.txt)를 보십시오.

Giforge에 들어 있는 오픈소스 구성 요소와 그 라이선스는 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다.

---

## English

Giforge is a free Windows editor for promotional GIFs and short videos for games and apps. Edit by hand, or let an AI tool such as Claude Code or Cursor drive the open window over MCP ("put a title over the video and fade it in over 3 seconds", "export Korean and English versions for X, Reddit and Steam"); every change shows live and undoes with Ctrl+Z. It has frame-by-frame GIF editing, a track-based video editor, size presets for X/Reddit/Steam, animation presets, sprite sheets, multilingual text, and GIF/MP4/WebM/PNG export with file-size prediction.

- **Install:** download `Giforge_<version>_x64-setup.exe` from the [latest release](https://github.com/Romantissimo-o/Giforge/releases/latest) and run it. If SmartScreen warns about an unknown publisher (the build is not code-signed), click **More info → Run anyway**.
- **Updates:** the app shows **업데이트 <version>** (update) when a release is out; updates are signature-checked.
- **Requirements:** Windows 10/11 x64, WebView2 runtime.
- **Limits:** HEVC (iPhone) video opens directly where the graphics hardware decodes HEVC; elsewhere Windows converts it to H.264 on import, which needs the "HEVC Video Extensions" from the Microsoft Store. ProRes can't be read; convert it to H.264.
- **License:** proprietary freeware by Romantissimo Inc., free for personal and commercial use; see [EULA.txt](EULA.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The UI follows the Windows display language (Korean, English, Japanese, Simplified and Traditional Chinese, Spanish, Brazilian Portuguese, German, French or Russian) and can be changed with the gear button.
- **AI agents & scripts:** press **AI 연결** (top right) to find and open your AI tool already connected, or use `%LOCALAPPDATA%\Giforge\giforge-cli.exe` — a CLI with JSON output and an MCP server (`giforge-cli mcp`; `giforge-cli setup` prints the MCP settings for common AI tools). `giforge-cli export-project <project> <folder>` exports without opening a window.
- **Issues:** [GitHub Issues](https://github.com/Romantissimo-o/Giforge/issues).
