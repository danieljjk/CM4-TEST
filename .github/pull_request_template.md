## 작업 요약

<!-- 이번 PR에서 구현/수정한 내용을 2~3줄로 설명하세요 -->

## 관련 WBS 항목

<!-- 해당되는 항목에 [x]를 표시하세요 (WBS-260617-1 기준) -->

- [ ] WBS-1 개발 환경 구축 (rootfs / config / 빌드)
- [ ] WBS-2 nRF 통신 Bring-up (UART 3ch, ICD, RX/TX queue)
- [ ] WBS-3 Gateway Core (channel multiplexer, device session, event)
- [ ] WBS-4 서버 연동 (TCP/TLS API, retry logic)
- [ ] WBS-5 네트워크 관리 (Wi-Fi Bring-up, WPA3, failover, Web UI)
- [ ] WBS-6 저장 / 재전송 (local queue, SQLite, 재부팅 복구)
- [ ] WBS-7 OTA / DFU (A/B partition, rollback, nRF DFU)
- [ ] WBS-8 시스템 관리 (watchdog, health monitor, 로그)
- [ ] WBS-9 통합 테스트 / 안정화
- [ ] 문서 / 빌드 설정
- [ ] 기타: ___________

## 참조 문서

<!-- 관련 ICD 버전이나 설계 문서를 명시하세요 -->

- UART ICD 버전: `<!-- 예: v1.0 -->`
- 서버 통신 프로토콜 버전: `<!-- 예: v0.1 -->`
- 참조 섹션: `<!-- 예: §3.2 DMA Circular Buffer -->`

## 테스트

<!-- 어떻게 테스트했는지 설명하세요 -->

- [ ] 단위 테스트 작성 및 통과
- [ ] 통합 테스트 (실제 nRF54L15 보드 또는 Mock)
- [ ] 빌드 성공 확인 (`cmake --build build` — aarch64-linux-gnu cross-compile)

### 테스트 환경

| 항목        | 내용                                                        |
| ----------- | ----------------------------------------------------------- |
| OS          | `<!-- 예: Raspberry Pi OS 64-bit (Bookworm) / CM4 -->` |
| 컴파일러    | `<!-- 예: GCC 12 aarch64-linux-gnu -->`        |
| 테스트 방법 | `<!-- 예: Mock UART / 실제 nRF54L15 보드 -->`              |

## 체크리스트

- [ ] `develop` 브랜치 기준으로 최신 상태 유지 (`git rebase develop`)
- [ ] 비밀키 / 자격증명 / 서버 IP가 소스코드에 하드코딩되어 있지 않음
- [ ] 빌드 경고 없음 (`-Wall -Wextra -Werror`)
- [ ] CONTRIBUTING.md의 코드 규칙 준수
- [ ] 관련 산출물 문서를 이번 PR 범위에 맞게 업데이트함

## 특이사항 / 내부 담당자 확인 요청

<!-- 리뷰어가 특별히 확인해주었으면 하는 부분, 또는 협의가 필요한 사항을 적어주세요 -->
