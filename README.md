# MaruNote · 마루 메모장

Windows와 WSL의 문서를 한 창에서 읽고 편집하는 한국어 메모장입니다. Markdown 파일을 열면 Mermaid 다이어그램과 표가 바로 표시됩니다.

## Windows x64에서 실행하기

1. [Windows용 MaruNote 1.0.0 ZIP 다운로드](https://github.com/moonpina2-dot/MaruNote/releases/download/v1.0.0/MaruNote-1.0.0-win-x64.zip)를 눌러 저장하세요.
2. ZIP의 모든 파일을 한 폴더에 풀고 **MaruNote.exe**를 실행하세요. 실행에 필요한 Electron과 글꼴이 포함되어 있습니다.
3. 왼쪽 탐색기에서 Windows 드라이브나 WSL 배포판을 선택하세요. WSL을 설치하지 않은 PC에서도 Windows 파일을 열 수 있습니다.

![마루 메모장에서 Markdown 표와 Mermaid 흐름도를 읽는 화면](preview.png)

## 문서 다루기

- **편집과 읽기** · 분할 화면에서는 원문과 미리보기가 함께 스크롤됩니다. 미리보기에서 문단을 두 번 클릭하면 원문의 해당 줄로 이동합니다.
- **표** · 열 제목을 눌러 정렬하고, 표에 마우스를 올려 원하는 행을 검색하거나 스프레드시트용으로 복사할 수 있습니다. 검색과 정렬은 원문을 바꾸지 않습니다.
- **Mermaid** · 다이어그램을 확대하고 드래그해 살펴보거나 SVG 파일로 저장할 수 있습니다.
- **WSL** · 탐색기에서 배포판을 선택하면 홈 아래의 `workspace` 폴더를 우선 열고, 없으면 홈을 엽니다. 파일이 외부에서 바뀌면 감지하고 편집 내용과 충돌하는지 확인합니다.
- **텍스트** · UTF-8, UTF-16 BOM, CP949, LF와 CRLF를 지원합니다. 글자 크기, 줄 바꿈, 읽기 너비와 화면 테마를 조절할 수 있습니다.

| 작업 | 단축키 |
| --- | --- |
| 편집 · 분할 · 읽기 | `Alt+1` · `Alt+2` · `Alt+3` |
| 파일 · 폴더 열기 | `Ctrl+O` · `Ctrl+Shift+O` |
| 찾기 · 바꾸기 | `Ctrl+F` · `Ctrl+H` |
| 저장 · 다른 이름으로 저장 | `Ctrl+S` · `Ctrl+Shift+S` |
| 사용 가이드 | `F1` |
