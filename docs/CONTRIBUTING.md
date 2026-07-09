# 외주 개발 협업 가이드 — ATG-T120-CM4

> 본 문서는 AT-GateAP v2.0 프로젝트의 외주 개발 참여자를 위한 협업 규칙입니다.

---

## 1. 프로젝트 개요

**AT-GateAP v2.0** — 병원용 BLE 게이트웨이 디바이스

| 구성 요소     | 설명                                                         |
| ------------- | ------------------------------------------------------------ |
| nRF54L15 × 3 | BLE Radio (Peripheral × 2 Handover, Central × 1 3rd Party) |
| CM4 (BCM2711) | Linux Gateway SoC,**외주 개발 범위**                   |
| CYW55573      | Wi-Fi 6E / BLE Provisioning                                  |

### 외주 개발 범위 (CM4 Linux SW)

| 기능 모듈         | 설명                                                         | 우선순위 |
| ----------------- | ------------------------------------------------------------ | -------- |
| UART 수신/송신    | nRF54L15 × 3채널 동시 처리, AES-128 복호화 (C/C++, termios) | P1       |
| 네트워크 전송     | TCP/IP Socket + TLS/SSL, Ethernet Primary / Wi-Fi Backup     | P1       |
| 네트워크 Failover | Ethernet ↔ CYW55573 Wi-Fi 6E 자동 전환 (목표 ≤5s)          | P1       |
| OTA 관리          | CM4 A/B 파티션 업데이트 + nRF54L15 UART DFU 중계             | P2       |
| BLE Provisioning  | CM4 BLE를 통한 초기 네트워크 설정 수신/저장                  | P2       |
| 시스템 관리       | Watchdog, 상태 모니터링, 로그                                | P2       |

### 인터페이스 문서 (필독)

- `docs/ICD/UART_ICD.md` — CM4 ↔ nRF54L15 UART 프레임 포맷, 메시지 타입 정의
- `docs/ICD/SERVER_ICD.md` — CM4 ↔ Server TCP/IP 프로토콜 정의

> **중요:** UART ICD는 사내 nRF54L15 FW와 인터페이스 합의 후 확정됩니다. 개발 착수 전 반드시 ICD 버전을 확인하세요.

---

## 2. 저장소 접근 권한

- 외주 참여자는 `https://github.com/YoungSaengKim/ATG-T120-CM4.git` 저장소에만 접근 가능합니다.

## 3. 브랜치 전략

```
master          ← 릴리즈 브랜치 (내부팀 전용, 직접 푸시 금지)
  └── develop   ← 통합 기준 브랜치 (내부 리뷰 후 머지)
        └── outsource/feature-xxx  ← 외주 작업 브랜치
```

### 브랜치 명명 규칙

| 작업 유형 | 형식                       | 예시                             |
| --------- | -------------------------- | -------------------------------- |
| 기능 개발 | `outsource/cm4-{기능명}` | `outsource/cm4-uart-protocol`  |
| 버그 수정 | `outsource/fix-{설명}`   | `outsource/fix-uart-crc-error` |
| 문서 작성 | `outsource/docs-{설명}`  | `outsource/docs-build-guide`   |

### 규칙

- `outsource/` 접두사 브랜치에서만 작업합니다.
- `develop`, `master` 브랜치에 직접 푸시하지 않습니다.
- 작업 단위는 기능 모듈별로 분리하여 브랜치를 생성합니다.

---

## 4. 작업 흐름

```
1. 저장소 클론
   git clone https://github.com/YoungSaengKim/ATG-T120-CM4.git
   git checkout develop

2. 작업 브랜치 생성
   git checkout -b outsource/cm4-uart-protocol

3. 개발 및 커밋
   (아래 커밋 메시지 규칙 참고)

4. 원격 브랜치 푸시
   git push origin outsource/cm4-uart-protocol

5. Pull Request 생성 (develop 대상)
   (PR 템플릿 작성 필수)

6. 내부 리뷰 → 승인 → 머지
```

---

## 5. 커밋 메시지 규칙

```
<타입>: <한 줄 요약> (#이슈번호)

[선택] 상세 설명

[선택] 참고: UART ICD v1.2 §3.2
```

### 타입 목록

| 타입         | 사용 시기                |
| ------------ | ------------------------ |
| `feat`     | 새로운 기능 추가         |
| `fix`      | 버그 수정                |
| `docs`     | 문서 작성/수정           |
| `refactor` | 기능 변경 없는 코드 개선 |
| `test`     | 테스트 코드 추가/수정    |
| `chore`    | 빌드 설정, 의존성 등     |

### 예시

```
feat: UART 3채널 DMA 수신 처리 구현 (#12)

- CH1~3 독립 스레드로 파싱/복호화 병렬 처리
- Lock-free queue로 네트워크 전송 스레드에 전달
- 참고: UART ICD v1.0 §3 DMA Circular Buffer 설계
```

---

## 6. Pull Request 규칙

- PR 대상 브랜치는 반드시 `develop`입니다.
- 내부 담당자(@YoungSaengKim) **1인 이상 승인**이 없으면 머지 불가합니다.
- CI 체크가 있는 경우 모두 통과해야 합니다.
- 머지 전 `develop` 최신 상태를 반영합니다 (`git rebase develop` 또는 `git merge develop`).

---

## 7. 코드 규칙

### C / C++

- C: C11 이상 / C++: C++17 이상
- 빌드 시스템: CMake 3.20+
- Cross-compile target: `aarch64-linux-gnu`
- 빌드 명령어:
  ```bash
  cmake -B build -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux-gnu.cmake -DCMAKE_BUILD_TYPE=Release
  cmake --build build
  ```
- `-Wall -Wextra -Werror` 적용 (빌드 경고 0건 유지)
- MISRA-C / MISRA-C++ 가이드라인 준수 (IEC 62304 대응)
- UART 처리: `termios` 직접 제어 + DMA 기반 비동기 수신
- 메모리 관리: 동적 할당 최소화, 정적/풀 할당 선호

### 공통

- 비밀키, 자격증명, IP 주소를 소스코드에 하드코딩하지 않습니다.
- 환경변수 또는 설정 파일(`.gitignore`에 등록)로 분리합니다.
- 단위 테스트를 작성합니다 (최소 핵심 로직 커버).

---

## 8. 보안 준수사항

| 금지 항목                  | 이유                           |
| -------------------------- | ------------------------------ |
| AES 키를 소스코드에 포함   | 키 유출 시 전체 디바이스 노출  |
| 서버 IP/URL 하드코딩       | 설정 파일 분리 필수            |
| TLS 인증서를 저장소에 커밋 | 인증서 유출 위험               |
| CM4 debug UART 비밀번호    | 서비스 모드 자격증명 노출 금지 |

---

## 9. 산출물 요구사항 (납품 필수)

| 산출물                 | 형식           | 요건                  |
| ---------------------- | -------------- | --------------------- |
| CM4 Linux SW 소스코드  | Git 저장소     | 빌드 가능 상태        |
| 빌드 환경 안내서       | Markdown       | 재현 가능한 빌드 절차 |
| 테스트 리포트          | Markdown / PDF | 단위/통합 테스트 결과 |
| IEC 62304 SW 설계 문서 | PDF            | 요구사항 추적 포함    |

---

## 10. 개발 일정 (로드맵 참고)

```mermaid
gantt
    title "ATG-T120-CM4 개발일정 로드맵"
    dateFormat YYYY-MM-DD

    section Phase 1 - 시제품 검증
    HW Schematic 설계 및 확정     : 2026-05-01, 2026-07-16
    UART 통신 프로토콜            : 2026-06-22, 2026-07-31
    nRF54L15 FW 개발              : 2026-06-22, 2026-08-15
    CM4 Phase1 개발         	: crit, active, 2026-07-16, 2026-08-31
    1차 HW 보드 평가		 : 2026-08-01, 2026-08-31
    CYW55573 Wi-Fi 평가          : 2026-07-16, 2026-08-31
    CM4 UART 3ch 처리량           : 2026-07-16, 2026-08-31

    section Phase 2 - 네트워크 연동 및 검증
    서버(HTTPS) 통신 프로토콜     : 2026-08-01, 2026-09-30
    RM BLE 프로토콜               : 2026-08-01, 2026-09-30
    CM4 Phase2 개발               : crit, active, 2026-09-01, 2026-10-15
    HTTPS 연동 테스트            : 2026-09-01, 2026-10-15

    section Phase 3 - 통합 테스트 및 인허가 완료
    CM4 Phase3 개발                 : crit, active, 2026-10-01, 2026-11-15
    생산 공정 개발         	    : 2026-10-01, 2026-11-30
    2차 HW 보드 평가		   : 2026-10-01, 2026-10-31
    통합 테스트  	            : 2026-11-01, 2026-11-30
    품질평가(QA) 		    : 2026-11-16, 2026-12-15
    EMC/RF 시험                     : 2026-11-16, 2026-12-15
    MFDS 인허가(RA)	           : 2026-11-16, 2027-02-15
    CM4 Phase3 하자 보수             : 2026-11-16, 2027-02-15

    section Phase 4 - 병원 운용
    CM4 Phase4 유지 & 하자 보수      : 2027-01-01, 2027-12-31
```

## 11. 문의

- 기술 문의 (UART ICD, 프로토콜): [@YoungSaengKim](https://github.com/YoungSaengKim)
- 저장소 접근/권한 문의: yskim@atsens.com
