# VSCode에서 Preview Mode 설명 및 해제 방법

## 🧐 Preview Mode란?

VSCode에서 파일을 클릭했을 때, 일반적으로 **"Preview Mode (미리보기 모드)"** 로 열립니다.  
이 모드는 **탭을 임시로 여는 기능**으로, 다른 파일을 클릭하면 기존 파일 탭이 덮어쓰기 됩니다.

### 🔒 Preview Mode의 특징

- **탭 제목이 기울임꼴(Italic)** 로 표시됩니다.
- 탭 제목 오른쪽에 **자물쇠 아이콘(🔒)** 이 나타납니다.
- 파일 편집이 제한되는 것처럼 느껴질 수 있습니다.
- 저장이 되지 않거나, 수정이 막힌 것처럼 보일 수 있습니다.

예시:
```
📄 *keybindings.json 🔒
```

> 이 상태에서는 파일을 직접 수정하려고 해도 **입력이 되지 않거나**, 입력해도 저장이 되지 않을 수 있습니다.

---

## ✅ 해결 방법

### 📌 상황 1. 문서 탭에 자물쇠(🔒)만 보이고 편집이 안 될 때

1. 상단의 **문서 탭**에서 🔒 자물쇠가 있는 파일 탭을 **오른쪽 클릭**합니다.
2. **[편집기에서 다시 열기(Reopen Editor With)]** 또는 **[Keep Open]** 또는 **[고정(K)]** 와 같은 메뉴가 보일 수 있습니다.
3. **[Keep Open]** 또는 **다시 열기**를 선택하면 편집이 가능한 상태로 전환됩니다.

> 이 방법은 특히 `keybindings.json`, 설정 파일 등에서 자주 발생합니다.

---

### 📌 상황 2. 파일을 클릭만 해도 항상 Preview Mode로 열리는 것을 방지하고 싶다면?

#### 설정에서 Preview Mode 해제하기

1. `Ctrl + Shift + P` → `Preferences: Open Settings (UI)` 실행
2. 우측 상단 검색창에 `preview` 입력
3. **`Workbench > Editor: Enable Preview`** 항목을 찾습니다.
4. ✅ 체크를 **해제**합니다.

> 이제부터는 파일을 클릭할 때마다 항상 **고정 탭(Editable Tab)** 으로 열립니다.

---

## 💡 팁: 파일을 항상 편집 가능한 상태로 열고 싶다면?

- **더블 클릭**해서 파일을 열면 Preview Mode가 해제됩니다.
- 또는 탭 상단에서 우클릭 → **[Keep Open]** 선택

---

## 🔧 예시 문제: keybindings.json 파일이 읽기 전용처럼 보이는 경우

- VSCode에서는 Preview 모드로 파일이 열릴 때 탭에 자물쇠가 뜨고, 수정이 안 되는 것처럼 보일 수 있습니다.
- 실제로는 파일 권한 문제가 아니라 단순히 **Preview Mode의 편집 제한 때문**일 수 있습니다.
- 이 경우는 위에서 설명한 방법으로 쉽게 해결할 수 있습니다.

---

## 🧠 결론

| 문제 상황 | 원인 | 해결 방법 |
|-----------|------|-----------|
| 자물쇠 아이콘이 보이고 수정이 안 됨 | Preview Mode로 열린 파일 | 탭 우클릭 → `Keep Open` 또는 `Reopen Editor With` 선택 |
| 항상 Preview Mode로 열림 | 설정에 Preview Mode가 활성화됨 | Settings에서 `Enable Preview` 체크 해제 |

---

## 🎁 추가 팁: VSCode에서 유용한 단축키

| 기능 | Windows / Linux | macOS |
|------|------------------|--------|
| Organize Imports | `Ctrl + Shift + O` | `Cmd + Shift + O` |
| Format Document | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| Open Settings | `Ctrl + ,` | `Cmd + ,` |
| Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Toggle Terminal | `` Ctrl + ` `` | `` Cmd + ` `` |

> 자주 사용하는 단축키를 익혀두면 VSCode 활용도가 훨씬 높아집니다!







# VSCode에서 Preview Mode 설정 해제 및 설명

## 🔍 Preview Mode란?

VSCode에서 파일을 클릭해서 열면 기본적으로 **"Preview Mode (미리보기 모드)"** 로 열립니다.  
이 모드에서는 파일이 **탭에 잠깐 열리고**, 다시 다른 파일을 클릭하면 기존 탭이 **덮어쓰기** 되며 사라집니다.

### 🔒 특징
- 파일 탭 이름이 *기울임꼴(Italic)* 로 표시됨
- 파일 탭 우측에 **자물쇠(🔒)** 아이콘이 보임
- 편집하려고 하면 저장이 안 되거나 제한될 수 있음
- 실수로 편집이 안 되는 것처럼 느껴질 수 있음

---

## ✅ Preview Mode 해제 방법

### 방법 1: 파일을 "고정"해서 열기

- **더블 클릭**해서 파일을 열면 Preview Mode가 해제됩니다.
- 혹은 열린 탭 위에서 **오른쪽 클릭 → Keep Open** 선택

---

### 방법 2: 설정에서 Preview Mode 완전히 끄기

1. `Ctrl + Shift + P` → `Preferences: Open Settings (UI)` 입력
2. 우측 상단 검색창에 `preview` 입력
3. `Workbench > Editor: Enable Preview` 항목 찾기
4. ✅ **체크 해제**

> 이렇게 설정하면 파일을 클릭할 때마다 항상 **새로운 고정 탭**으로 열립니다.

---

## 🛠 Preview Mode로 인해 발생할 수 있는 문제

- `keybindings.json` 파일 등 설정 파일이 **편집 불가능한 것처럼 보일 수 있음**
- 문서 탭에 자물쇠(🔒)가 표시되며, **내용 수정이 불가능**
- 실수로 파일이 **읽기 전용이라고 오해할 수 있음**

---

## 💡 참고

- Preview Mode는 **파일을 임시로 빠르게 열기 위한 기능**입니다.
- 코드를 본격적으로 수정하려면 **Preview 모드를 끄거나**, 파일을 **고정 탭**으로 열어야 합니다.

---