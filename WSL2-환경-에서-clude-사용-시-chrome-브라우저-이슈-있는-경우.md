# WSL2에서 Chrome 브라우저 사용하기

> Windows 11 WSL2 환경에서 브라우저를 실행할 수 없는 문제 해결 가이드

---

## 방법 1: Windows 브라우저 위임 (추천)

WSL2에서 직접 브라우저를 실행하지 않고, Windows 쪽 브라우저를 열어주는 방식

```bash
# wslu 설치 (WSL ↔ Windows 브리지 유틸리티)
sudo apt install -y wslu

# 기본 브라우저를 Windows 쪽으로 설정
echo 'export BROWSER="wslview"' >> ~/.zshrc
source ~/.zshrc

# 테스트 — Windows 기본 브라우저가 열려야 함
wslview https://google.com
```

### Claude Code OAuth 로그인

```bash
# BROWSER 설정 후 claude login 실행하면 자동으로 Windows Chrome이 열림
claude login
```

자동으로 안 열릴 경우, 터미널에 출력되는 URL을 복사해서 Windows 브라우저에 직접 붙여넣으면 됨.

---

## 방법 2: WSLg로 Linux Chrome 직접 실행

Windows 11에는 WSLg(GUI 앱 지원)가 내장되어 있음.

### WSLg 동작 확인

```bash
echo $DISPLAY           # :0 이면 정상
echo $WAYLAND_DISPLAY   # wayland-0 이면 정상

# 간단한 GUI 앱으로 테스트
sudo apt install -y x11-apps
xclock  # 시계 창이 뜨면 WSLg 정상
```

### Chrome 설치 및 실행

```bash
# Google Chrome 설치
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb

# 실행 (--no-sandbox 필수)
google-chrome --no-sandbox
```

### WSLg가 동작하지 않을 때

```powershell
# PowerShell (관리자 권한)에서 실행
wsl --update
wsl --shutdown
# WSL 터미널을 다시 열기
```

WSLg 소켓 존재 확인:

```bash
ls -la /tmp/.X11-unix/
ls -la /mnt/wslg/
```

---

## 방법 3: API 키로 브라우저 우회

브라우저 자체가 필요 없는 방법임.

```bash
export ANTHROPIC_API_KEY="sk-ant-..."

# 영구 설정
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
source ~/.zshrc
```

---

## Playwright / Puppeteer 설정

### Playwright

```bash
# 브라우저 + 시스템 의존성 설치
npx playwright install --with-deps chromium

# headless — 별도 설정 없이 동작
npx playwright test

# headed — WSLg 필요
npx playwright test --headed
```

### 누락된 라이브러리 수동 설치

```bash
sudo apt install -y \
  libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 \
  libcups2 libdrm2 libxkbcommon0 libxcomposite1 \
  libxdamage1 libxfixes3 libxrandr2 libgbm1 \
  libpango-1.0-0 libcairo2 libasound2 libatspi2.0-0
```

### 자주 발생하는 에러

| 에러 | 해결 |
|------|------|
| Sandbox 관련 에러 | `--no-sandbox --disable-setuid-sandbox` 플래그 추가 |
| DBUS 연결 실패 | `sudo dbus-daemon --system --fork` |
| `unprivileged_userns_clone` | `echo 1 \| sudo tee /proc/sys/kernel/unprivileged_userns_clone` |

---

## Windows Chrome 직접 경로 지정

`wslview` 대신 Windows Chrome 경로를 직접 사용할 수도 있음.
```bash
# 경로 확인
ls "/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"

# BROWSER 환경변수 설정
export BROWSER="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"

# URL 열기
"$BROWSER" "https://example.com"
```

---

## 빠른 판단 가이드

| 상황 | 추천 방법 |
|------|-----------|
| Claude Code OAuth 로그인 | `export BROWSER="wslview"` + wslu 설치 |
| 브라우저 디버깅 (headed) | WSLg + `google-chrome --no-sandbox` |
| Playwright 테스트 (headless) | `npx playwright install --with-deps` |
| Playwright 테스트 (headed) | WSLg 선행 설정 필요 |
| URL만 열면 됨 | `wslview https://...` |
| 브라우저 완전 우회 | `ANTHROPIC_API_KEY` 환경변수 |
