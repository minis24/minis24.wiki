# ✅ VSCode Eclipse 스타일 단축키 설정 가이드

이 문서는 Visual Studio Code(VSCode)에서 Eclipse와 유사한 단축키 환경을 구성하는 방법을 설명합니다. 개발자들이 이클립스에 익숙한 단축키를 그대로 사용할 수 있도록 설정을 제공합니다.

---

## 🛠️ 설정 방법

### 🔹 방법 1: 키보드 단축키 수동 설정 (`keybindings.json`)

1. VSCode에서 단축키 설정 JSON 파일 열기  
   - **`Ctrl + Shift + P`** 또는 **`Cmd + Shift + P` (Mac)** → `Preferences: Open Keyboard Shortcuts (JSON)` 검색
   - 또는 **`Ctrl + K`, `Ctrl + S`** → 우측 상단 `{}` 아이콘 클릭

2. 아래 JSON 설정 추가:

```jsonc
[
  // Organize Imports - Eclipse 스타일
  {
    "key": "ctrl+shift+o",
    "command": "editor.action.organizeImports",
    "when": "editorTextFocus && !editorReadonly"
  },
  // Format Document - Eclipse 스타일
  {
    "key": "ctrl+shift+f",
    "command": "editor.action.formatDocument",
    "when": "editorHasDocumentFormattingProvider && editorTextFocus && !editorReadonly"
  },
  // Build (Maven install 또는 compile 등 명령 사용 시)
  {
    "key": "ctrl+b",
    "command": "workbench.action.tasks.build"
  },
  // Run Java 프로그램
  {
    "key": "ctrl+f11",
    "command": "java.debug.run"
  },
  // Debug Java 프로그램
  {
    "key": "f11",
    "command": "java.debug.debug"
  },
  // Rename symbol
  {
    "key": "alt+shift+r",
    "command": "editor.action.rename",
    "when": "editorHasRenameProvider && editorTextFocus && !editorReadonly"
  }
]
```

> 💡 Mac 사용자는 `ctrl`을 `cmd` 또는 `option`으로 적절히 변경하세요.

---

### 🔹 방법 2: Eclipse Keymap 확장 설치

1. 확장 탭 열기 `Ctrl + Shift + X` (Mac은 `Cmd + Shift + X`)
2. `Eclipse Keymap` 검색
3. 설치 후, VSCode 단축키 전체가 Eclipse 스타일로 자동 매핑됨

> ⚠️ 일부 기본 단축키와 충돌할 수 있으니 필요한 키만 바꾸고 싶은 경우 **방법 1**이 더 적합합니다.

---

## 📌 주요 단축키 비교

| 기능 | Eclipse 단축키 | VSCode 기본 단축키 | VSCode (Eclipse 스타일 적용 후) |
|------|------------------|--------------------|-----------------------------|
| Organize Imports | `Ctrl + Shift + O` | `Alt + Shift + O` | `Ctrl + Shift + O` |
| Format Code | `Ctrl + Shift + F` | `Shift + Alt + F` | `Ctrl + Shift + F` |
| Build | `Ctrl + B` | (없음) | `Ctrl + B` |
| Run | `Ctrl + F11` | (없음) | `Ctrl + F11` |
| Debug | `F11` | `F5` | `F11` |
| Rename Symbol | `Alt + Shift + R` | `F2` | `Alt + Shift + R` |

---

## ✅ 참고 사항

- 일부 기능은 Java 확장(Extension Pack for Java)이 설치되어 있어야 작동합니다.
- Maven 빌드 단축키는 `tasks.json`에 빌드 명령을 등록해야 정상 동작합니다.
- 단축키 충돌이 발생할 경우, VSCode에서 경고창이 뜨거나 이전 설정이 덮어씌워질 수 있습니다.

---
