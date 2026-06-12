# 눈깜이 (Sleep Light Off) 💡😴

> **폰 보다가 잠들면, 켜져 있던 불을 자동으로 꺼주는 장치**

밤에 침대에서 휴대폰을 보다가 그대로 잠들어 본 적, 다들 있죠.
문제는 **불이 켜진 채로 밤새 방치**된다는 것 — 잠도 방해받고, 전기도 새고, 전기세도 나갑니다.

이 프로젝트는 **노트북 웹캠으로 사용자의 눈을 지켜보다가, 일정 시간 이상 눈을 감으면
(= 잠들었다고 판단되면) 아두이노로 신호를 보내 자동으로 불을 끄는** 시스템입니다.

---

## 🎯 동작 원리

```
[웹캠] → [Python: 눈 감김 감지] → 시리얼 'T' → [아두이노] → [LED/조명 OFF]
```

1. **Python (노트북)**
   - 웹캠 영상에서 MediaPipe FaceMesh로 얼굴·눈 랜드마크를 찾는다.
   - **EAR(Eye Aspect Ratio)** 값으로 눈이 감겼는지 판정한다.
   - 눈을 **2초 이상** 계속 감고 있으면 → 아두이노로 `'T'` 신호 전송.

2. **아두이노**
   - 평소에는 LED(조명)를 켜 둔다.
   - `'T'` 신호를 받으면 **LED 전원을 끈다.**

---

## 🛠️ 구성

| 구분 | 파일 | 설명 |
|------|------|------|
| 감지 | [`sleep_light_off.py`](sleep_light_off.py) | 웹캠으로 눈 감김 감지 → 시리얼 신호 전송 |
| 펌웨어 | [`arduino_sleep_light.ino`](arduino_sleep_light.ino) | `'T'` 수신 시 LED 전원 OFF (전원 직접 제어) |
| 테스트 | [`arduino_led_test.ino`](arduino_led_test.ino) | (선택) 아두이노 단독으로 LED 동작 확인용 |
| 의존성 | [`requirements.txt`](requirements.txt) | Python 패키지 목록 |
| 실행 | [`run.bat`](run.bat) | 가상환경 Python으로 바로 실행 |
| 업로드 | [`flash_arduino.ps1`](flash_arduino.ps1) | 아두이노 IDE 없이 펌웨어 업로드 (arduino-cli) |

---

## 📦 준비물 (하드웨어)

- 노트북 (웹캠 내장)
- 아두이노 (Uno / Nano 등)
- LED 또는 끄고 싶은 조명 회로
- (조명이 자체 전원으로 켜진 경우) **릴레이 모듈** 또는 트랜지스터
- USB 케이블

### 배선

**(A) 작은 LED 1개를 직접 제어** — 가장 간단
```
9번 핀 ── 220Ω 저항 ── LED(+, 긴 다리) ── LED(−, 짧은 다리) ── GND
```

**(B) 자체 전원으로 켜진 조명의 전원을 끊기** — 릴레이 사용
```
9번 핀 ── 릴레이 IN,   릴레이 VCC/GND ── 아두이노 5V/GND
조명 전선을 릴레이 COM/NO 에 통과시킴
```
> ⚠️ 아두이노 핀은 약 20mA까지만 안전합니다. 전류가 큰 조명은 반드시 (B) 릴레이/트랜지스터로 제어하세요.
> 릴레이 모듈이 LOW에서 켜지는 방식이면 `.ino`의 `LED_ACTIVE_LOW = true`로 바꾸세요.

---

## 🚀 설치 & 실행

### 1. 저장소 받기
```bash
git clone https://github.com/hufsaim/project_name.git
cd project_name
```

### 2. Python 환경 준비 (Windows)
```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

### 3. 아두이노 펌웨어 업로드
- 아두이노 IDE로 [`arduino_sleep_light.ino`](arduino_sleep_light.ino)를 열어 업로드, 또는
- PowerShell에서 자동 업로드 스크립트 실행:
  ```powershell
  .\flash_arduino.ps1
  ```

### 4. 포트 설정
[`sleep_light_off.py`](sleep_light_off.py) 상단의 `SERIAL_PORT` 값을
장치 관리자에서 확인한 아두이노 포트(예: `COM3`)로 맞춥니다.

### 5. 실행
```powershell
python sleep_light_off.py
```
또는 [`run.bat`](run.bat) 더블클릭. 종료는 화면에서 **`q`** 키.

---

## ⚙️ 설정값 (sleep_light_off.py 상단)

| 변수 | 기본값 | 설명 |
|------|--------|------|
| `SERIAL_PORT` | `COM3` | 아두이노 포트 |
| `SERIAL_BAUD` | `9600` | 시리얼 속도 (아두이노와 동일하게) |
| `EYES_CLOSED_SECONDS` | `2.0` | 이 시간 이상 눈 감으면 신호 전송 |
| `EAR_THRESHOLD` | `0.21` | 눈 감김 판정 기준 (작을수록 더 확실히 감아야 인식) |
| `SEND_COOLDOWN` | `5.0` | 신호 재전송 최소 대기(초) |
| `CAMERA_INDEX` | `0` | 웹캠 번호 (외장 캠이면 1 등) |

---

## ❓ 자주 겪는 문제

- **`mediapipe has no attribute 'solutions'`**
  → 손상된 mediapipe 설치 문제. `pip install -r requirements.txt`로 정상 버전을 다시 설치하세요.
- **`COM3 연결 실패 / 세마포 제한 시간 만료`**
  → 포트 번호가 틀렸거나, 다른 프로그램(아두이노 IDE 시리얼 모니터 등)이 포트를 점유 중.
  포트를 확인하고 다른 프로그램을 닫으세요. (아두이노 미연결 시에도 감지 화면은 동작)
- **눈을 떴는데 감은 걸로 인식** → `EAR_THRESHOLD` 값을 낮춰보세요.

---

## 📝 라이선스

학습·개인용 프로젝트. 자유롭게 사용/수정하세요.
