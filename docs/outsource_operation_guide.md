# 외주 개발 운용 가이드 — ATG-T120-CM4

- **작성일**: 2026-06-11  
- **최종 수정**: 2026-06-18  
- **대상 저장소**: `YoungSaengKim/ATG-T120-CM4`  
- **외주 범위**: CM4 Linux SW (UART 수신 + 네트워크 전송 + OTA + 시스템 관리)

---

## 1. 운용 방식 결정 요약

### 개인 저장소 (github.com/YoungSaengKim) 방식 채택 배경

ATsens 조직 저장소(`ATsens-Repo-SW`)는 GitHub Enterprise Cloud 정책상 조직 오너만 Outside Collaborator를 초대할 수 있어 외주업체 계정 초대가 차단되었다.  
이에 따라 개인 계정(`YoungSaengKim`)에 별도 저장소를 생성하여 운용한다.

| 비교 항목 | 조직 저장소 (`ATsens-Repo-SW`) | 개인 저장소 (`YoungSaengKim`) |
|-----------|-------------------------------|-------------------------------|
| Outside Collaborator 초대 | ❌ 조직 오너만 가능 (정책 차단) | ✅ 저장소 오너가 직접 초대 |
| 다른 사내 저장소 노출 | Outside Collaborator로 차단 | 별도 저장소이므로 해당 없음 |
| 브랜치 보호 | 조직 정책 + 저장소 설정 | 저장소 설정으로 동일하게 구성 |
| 계약 종료 후 차단 | 즉시 제거 가능 | 즉시 제거 가능 |
| 코드 소유권 | 조직 명의 | 개인 계정 명의 → 계약서에 IP 소유권 명시 필수 |

**결론: 개인 저장소 + Outside Collaborator 방식으로 운용한다.**  
> 코드 소유권은 계약서(IP 이전 조항)로 ATsens 귀속을 명시적으로 보장한다.

---

## 2. 저장소 구조

```
YoungSaengKim/ATG-T120-CM4   ← 외주 협업 전용 저장소
│
├── .github/
│   ├── CODEOWNERS             ← 핵심 파일 변경 시 내부 담당자 자동 지정
│   └── pull_request_template.md ← PR 작성 체크리스트
│
├── docs/
│   ├── ICD/
│   │   ├── UART_ICD.md        ← CM4 ↔ nRF54L15 인터페이스 정의 (착수 전 필수)
│   │   └── SERVER_ICD.md      ← CM4 ↔ Server TCP/IP 프로토콜
│   ├── Meeting minutes/       ← 회의록 및 WBS 일정
│   └── outsource_operation_guide.md  ← 본 문서
│
├── src/                       ← 외주 개발 소스
├── tests/                     ← 테스트 코드
├── scripts/                   ← 빌드/배포 스크립트
├── CONTRIBUTING.md            ← 외주 참여자 협업 규칙 (필독)
└── README.md
```

---

## 3. 브랜치 전략

```
master          ─── 릴리즈 브랜치
│                   - 직접 푸시 금지 (내부 PR + 1인 승인 필수)
│                   - CODEOWNERS 리뷰 필수
│
└── develop     ─── 통합 기준 브랜치
    │               - 직접 푸시 금지 (PR + 1인 승인 필수)
    │               - 외주업체 작업의 최종 머지 대상
    │
    └── outsource/feature-xxx  ─── 외주 작업 브랜치
                                   - 외주업체가 자유롭게 푸시 가능
                                   - develop으로 PR → 내부 리뷰 → 머지
```

### 브랜치 명명 규칙

| 작업 유형 | 형식 | 예시 |
|-----------|------|------|
| 기능 개발 | `outsource/cm4-{기능명}` | `outsource/cm4-uart-protocol` |
| 버그 수정 | `outsource/fix-{설명}` | `outsource/fix-uart-crc-error` |
| 문서 작성 | `outsource/docs-{설명}` | `outsource/docs-build-guide` |

### 브랜치 보호 설정 현황

| 브랜치 | PR 필수 | 승인 인원 | CODEOWNERS 리뷰 | 강제 푸시 금지 | 삭제 금지 |
|--------|---------|-----------|-----------------|----------------|-----------|
| `master` | ✅ | 1인 이상 | ✅ | ✅ | ✅ |
| `develop` | ✅ | 1인 이상 | ✅ | ✅ | ✅ |
| `outsource/*` | — | — | — | — | — |

---

## 4. 접근 권한 관리

### Outside Collaborator 방식

외주업체 담당자를 **조직 멤버가 아닌 Outside Collaborator**로 추가한다.

| 구분 | 설명 |
|------|------|
| 초대 대상 저장소 | `YoungSaengKim/ATG-T120-CM4` 단일 저장소만 접근 |
| 부여 권한 | `write` (브랜치 생성/푸시 가능, 보호 브랜치 제외) |
| 계약 종료 시 | Collaborator 즉시 제거 |

### 초대 명령어

```bash
# write 권한으로 Outside Collaborator 초대
gh api repos/YoungSaengKim/ATG-T120-CM4/collaborators/{github-username} \
  --method PUT \
  --field permission=write
```

### 권한 레벨 선택 기준

| 권한 | 설명 | 외주 적합 여부 |
|------|------|----------------|
| `read` | 코드 조회만 가능 | 검토·산출물 확인 단계 |
| `write` | 브랜치 생성/푸시 가능 (보호 브랜치 제외) | **외주 개발 시 적용** |
| `maintain` | PR 머지, 이슈 관리 포함 | 불필요 |
| `admin` | 저장소 설정 변경 | 절대 부여 금지 |

### 계약 종료 시 접근 차단

```bash
gh api repos/YoungSaengKim/ATG-T120-CM4/collaborators/{github-username} \
  --method DELETE
```

---

## 5. 개발 흐름

### 외주업체 작업 흐름

```
1. 저장소 클론
   git clone https://github.com/YoungSaengKim/ATG-T120-CM4.git
   git checkout develop

2. 작업 브랜치 생성
   git checkout -b outsource/cm4-uart-protocol

3. 개발 및 커밋
   git add src/uart/
   git commit -m "feat: UART 3채널 DMA 수신 처리 구현 (#12)"

4. 원격 푸시
   git push origin outsource/cm4-uart-protocol

5. GitHub에서 PR 생성 (develop 대상)
   → PR 템플릿 작성 (WBS 항목, 테스트 환경, 체크리스트)
   → 내부 담당자(@YoungSaengKim) 리뷰 요청

6. 내부 리뷰 → 수정 반영 → 승인 → 머지
```

### 내부 리뷰 체크포인트

```
외주 PR 오픈
    │
    ├── CODEOWNERS 자동 리뷰어 지정 (@YoungSaengKim)
    │
    ├── 코드 리뷰
    │     - UART ICD / 서버 통신 ICD 준수 여부
    │     - 보안 항목 (키·자격증명 하드코딩 여부)
    │     - aarch64-linux-gnu 크로스컴파일 빌드 재현 가능 여부
    │     - 단위 테스트 결과 확인
    │
    ├── 수정 요청 or 승인
    │
    └── 승인 후 develop으로 머지
```

---

## 6. 보안 관리

### 저장소에 절대 포함하지 않을 항목

| 항목 | 대안 |
|------|------|
| AES-128 암호화 키 | CM4 Linux keyring 또는 Secure Storage |
| TLS/mTLS 인증서 및 개인키 | 제조 라인 주입 또는 서버 배포 |
| Wi-Fi EAP 자격증명 (SSID, ID, PW) | BLE Provisioning(Web UI)으로 런타임 주입 |
| 서버 IP / URL / Port | 환경변수 또는 설정 파일 (`.gitignore` 등록) |
| CM4 debug UART 접근 자격증명 | 서비스 모드 별도 관리 |

### `.gitignore` 필수 항목

```gitignore
# 인증서 및 키
*.pem
*.key
*.crt
*.p12

# 환경 설정 (서버 주소, 자격증명 등)
config.local.*
.env
*.secret

# 빌드 산출물
build/
*.o
*.a
*.so
```

### 코드 리뷰 보안 체크리스트

- [ ] 키·패스워드·토큰이 소스코드 내 문자열로 존재하지 않음
- [ ] 설정 파일이 `.gitignore`에 올바르게 등록되어 있음
- [ ] 외부 라이브러리 출처가 명확함 (공개 패키지 관리자 또는 출처 명시)
- [ ] 로그에 민감 정보(키, 페이로드 원문)가 출력되지 않음

---

## 7. 산출물 관리

### 납품 필수 산출물

| 산출물 | 저장 위치 | 형식 | 검수 기준 |
|--------|-----------|------|-----------|
| CM4 Linux SW 소스코드 | `src/` (저장소 내) | C, CMake | 빌드 재현 가능 |
| 빌드 환경 안내서 | `docs/` 또는 `README.md` | Markdown | 신규 환경에서 재현 가능 |
| 단위 테스트 코드 | `tests/` | C (CUnit 등) | 핵심 모듈 커버 |
| 통합 테스트 결과 보고서 | PR 첨부 또는 `docs/` | Markdown / PDF | 전 항목 Pass |
| 24시간 안정성 테스트 보고서 | `docs/` 또는 별도 납품 | PDF | 크래시·데이터 유실 없음 |
| IEC 62304 SW 설계 문서 | 별도 PDF 납품 | PDF | 요구사항 추적 매트릭스 포함 |

### 버전 관리 원칙

- 소스코드 버전은 Git 태그로 관리: `v0.1.0`, `v1.0.0`
- 태그는 내부 담당자가 `master` 머지 후 생성한다.
- 외주업체는 태그를 직접 생성하지 않는다.

---

## 8. 커뮤니케이션 채널

| 목적 | 채널 | 주기 |
|------|------|------|
| 기술 문의 (UART ICD, 프로토콜 합의) | GitHub Issue 또는 이메일 | 수시, 24시간 내 응답 |
| PR 리뷰 및 코드 피드백 | GitHub PR 코멘트 | PR 오픈 후 |
| 주간 진행 현황 공유 | 화상 회의 (매주 수요일) | 주 1회, 30분~1시간 |
| 격주 기술 검토 | 화상 회의 (격주 화요일) | 격주, 1시간 |
| 긴급 이슈 | 카카오톡 | 수시 |
| 저장소 접근/권한 문의 | 이메일 yskim@atsens.com | 수시 |

> **원칙**: 기술 논의는 GitHub Issue/PR에 남겨 이력을 보존한다. 메신저로 합의한 내용은 반드시 Issue로 재기록한다.

---

## 9. 개발 일정

상세 일정 및 WBS는 [docs/Meeting minutes/WBS-260617-1_schedule.md](Meeting%20minutes/WBS-260617-1_schedule.md) 참조.

| 단계 | 기간 | 주요 내용 | 마일스톤 |
|------|------|-----------|----------|
| **계약** | 2026-07-01 ~ 07-15 | 위시켓 계약 완료, 계약금 입금 | MS0: 정식 킥오프 (07-15) |
| **Phase 1** — 환경 + UART | 2026-07-15 ~ 08-15 | 개발 환경 셋업, UART 3ch 프로토콜 구현, 보드 브링업 | MS1: UART v1.0 (08-15) |
| **Phase 2** — 네트워크 + 서버 | 2026-08-15 ~ 10-01 | Wi-Fi 관리, TCP/TLS 서버 연동, 온사이트 통신 검증 | MS2: 통신 검증 완료 (09-10) |
| **Phase 3** — 기능 완료 | 2026-09-01 ~ 10-15 | Gateway Core, OTA, Web UI, 시스템 관리, 보안 | MS3: 기능 개발 완료 (10-15) |
| **QC + 통합 테스트** | 2026-10-15 ~ 11-15 | QC 검정, 온사이트 통합 테스트 (2~3주), 24h 안정성 | MS4: 릴리스 v1.0 (11-15) |
| **인허가** | 2026-11-15 ~ 2027-02-15 | MFDS 인허가 대응, IEC 62304 문서화 | MS5: 인허가 완료 (02-15) |
| **유지보수** | 2026-11-16 ~ 2027-06-01 | 하자보수 (무상 6개월), 월정 유지보수 계약 | — |

---

## 10. 운용 체크리스트 (내부용)

### 킥오프 전

- [ ] 외주업체 담당자 GitHub 계정 확인 (캔모어)
- [ ] Outside Collaborator 초대 — `write` 권한
- [ ] `docs/ICD/UART_ICD.md` 초안 작성 및 공유 (킥오프 시)
- [ ] `docs/ICD/SERVER_ICD.md` 초안 작성 및 공유 (8월 중순)
- [ ] CONTRIBUTING.md 숙지 확인 (외주업체)
- [ ] 계약서 내 IP 소유권 이전 조항 확인 (코드 소유권 ATsens 귀속 명시)

### 개발 진행 중

- [ ] PR마다 UART ICD / 서버 ICD 준수 여부 검토
- [ ] 보안 체크리스트 리뷰 (키·자격증명 노출 여부)
- [ ] 주간 수요일 정기 회의 진행
- [ ] GitHub 주 1회 이상 커밋 업데이트 확인

### 납품 및 계약 종료 시

- [ ] 최종 소스코드 태그 생성 (`v1.0.0`)
- [ ] 산출물 전체 수령 확인 (소스, 테스트 리포트, IEC 62304 문서)
- [ ] Outside Collaborator 접근 권한 즉시 제거
- [ ] 저장소 visibility 재검토 (Private 유지)
