# AT-GateAP V2.0 외주 개발 시스템 흐름도 설명

| 항목                | 내용               |
| :------------------ | :----------------- |
| **문서 버전** | v0.1 (초안)        |
| **작성일**    | 2026-06-16         |
| **최종 수정** | 2026-06-16         |
| **작성자**    | ATsens 장요창 선임 |
| **수신**      | (주)캔모어         |
| **기밀등급**  | 대외비             |

---

## 개정 이력

| 버전 |    날짜    | 내용      | 작성자 |
| :--: | :--------: | :-------- | :----: |
| v0.1 | 2026-06-16 | 초안 작성 |   -   |

---

---

# 1. 프로젝트 개요

## 1.1 배경 및 목적

AT-GateAP는 병원/요양 환경에서 BLE 의료 센서 디바이스(AT-Patch, 산소포화도계, 혈압계 등)의 데이터를 수집하여 Wi-Fi 경유로 중앙 서버에 전송하는 BLE-to-Wi-Fi Gateway 제품

현행 V1.x은 BLE 연결 수 제한(8대), Flash/RAM 용량 부족으로 기능 확장이 불가하여 V2.0은 이를 극복하고 연결 가능 디바이스 수를 대폭 확장하기 위해 고성능 Linux 호스트 플랫폼으로 전환.

---

# 2. 시스템 아키텍처

## 2.1 전체 시스템 구성도

```mermaid
graph TB
    subgraph BLE_Sensors["BLE 센서 디바이스 (외부)"]
      	S0[AT-Patch<br/>ECG]
	S1[Nonin 3150<br/>SpO2]
        SN[3rd Party<br/>]
    end

    subgraph GateAP_V2["AT-GateAP V2.0 (개발 대상)"]
        subgraph RPi_CM4["Raspberry Pi CM4"]
            APP[Gateway Application<br/>★ 외주 개발 대상]
            CYW[CYW43455<br/>Wi-Fi 5]
	    ETH[Ethernet<br/>1Gbps]
        end
        subgraph BLE_Radio["BLE Sub-MCU (ATsens 개발)"]
            NRF1[nRF54L15 #1]
            NRF2[nRF54L15 #2]
            NRF3[nRF54L15 #3]
        end
	CYW2[CYW55573<br/>Wi-Fi6E]
    end



    subgraph Cloud["서버 인프라"]
        SRV["AT-GateAP Server<br/>(HTTPS or TCP/IP+TLS)"]
    end

    subgraph Tablet["태블릿"]
        RM["AT-GateRM<br/>(BLE)"]
    end

    S0 <-->|BLE| NRF1
    S1 <-->|BLE| NRF2
    SN <-->|BLE| NRF3
    NRF1 & NRF2 & NRF3 <-->|UART| APP
    APP --> CYW
    CYW & CYW2 & ETH --> SRV
    RM <--> | BLE | NRF1
```

## 2.2 하드웨어 플랫폼 (외주 개발사 참고)

| 컴포넌트              | 사양                   | 비고                      |
| :-------------------- | :--------------------- | :------------------------ |
| **호스트 SoC**  | Raspberry Pi CM4       | RAM 1GB, eMMC 8GB         |
| **Ethernet**    | 1000Mbps               | CM4 내장                  |
| **Wi-Fi (opt)** | CYW43455               | CM4 내장, Debugging       |
| **Wi-Fi**       | CYW55573               | Wi-Fi 6E, PCIe 연결      |
| **BLE Sub-MCU** | Nordic nRF54L15 × 3   | UART 연결, 발주사 FW 탑재 |
| **OS**          | Raspberry Pi OS 64-bit |                           |

## 2.3 인터페이스 경계 정의

| 인터페이스              | 발주사 제공      | 외주 개발사 구현           |
| :---------------------- | :--------------- | :------------------------- |
| UART 프로토콜 명세      | 명세서 제공 예정 | 명세 기반 UART Driver 구현 |
| 서버 통신 프로토콜 명세 | 명세서 제공 예정 | 명세 기반 Client 구현      |
| nRF54L15 FW             | 발주사 개발      | -                          |
| HW 보드                 | 시제품 제공      | 개발 환경으로 활용         |

---

---

# 3. 시스템 동작 시나리오

## 3.0 제품군 시나리오 개요

| 시나리오                                        | V1.0 | V1.5 | V2.0 (신규개발) |
| :---------------------------------------------- | :--: | :--: | :-------------: |
| 생산 공정 (공장에서 생산시 시리얼 넘버 등 부여) |  O  |  O  |        O        |
| 최초 등록 (GateRM 통한 Wi-Fi 설정)              |  O  |  O  |        O        |
| AT-Patch (ECG) 연결 및 실시간 데이터 전송       |  O  |  -  |        O        |
| Handover (AP 간 기기 이동)                      |  O  |  -  |       TBD       |
| 3rd Party 기기 등록 및 데이터 전송              |  -  |  O  |        O        |
| 기기 삭제 / 퇴실 처리                           |  O  |  O  |        O        |
| 다중 기기 타입 동시 운용                        |  -  |  -  |        O        |

> V2.0은 V1.0과 V1.5의 기능을 단일 Gateway에서 통합 처리한다.
> nRF54L15 × 3이 BLE를 각각 담당하고, RPi CM4 애플리케이션이 전체를 조율한다.

---

## 3.1 생산 공정 시나리오

AT-GateAP가 공장에서 생산되면서 시리얼 넘버 등 정보 입력 및 시스템 기기에 대한 체크를 BLE 통신으로 진행

```mermaid
sequenceDiagram
    participant S as 공정 프로그램
    participant AP as AT-GateAP

    S->>AP: FW Download
    S->>AP: MAC Address 입력
    S->>AP: [CMD] Factory Mode Start  
    S->>AP: BLE RSSI Check
    S->>AP: BSN Write
    S->>AP: BSN Read
    AP-->>S: BSN Ack
    S->>AP: FW Ver Read
    AP-->>S: FW Ver Ack
    S->>AP: PSN Read
    AP-->>S: PSN Ack

    S->>AP: MAC Address Check
    S->>AP: LED Check
    S->>AP: Wi-Fi Test
   


```

## 3.2 최초 시스템 등록 시나리오

AT-GateAP가 현장에 처음 설치될 때 AT-GateRM을 통해 Wi-Fi 자격증명을 전달받고 서버에 로그인하는 절차.

```mermaid
sequenceDiagram
    participant S as Server
    participant RM as AT-GateRM
    participant AP as AT-GateAP
    Note over S,AP: AP 현장 설치 후 최초 등록

    RM-->>S: TCP Connect
    RM->>S: RM 로그인

    AP->>AP: BLE Advertising 
    RM-->>AP: BLE Connect
    RM->>AP: Wi-Fi SSID / Password / Server IP 전달
    AP->>AP: Wi-Fi 연결 시도
    AP-->>S: TCP Connect (Wi-Fi 경유)
    AP->>S: AP 로그인
    S->>AP: 로그인 응답 Ack
    AP->>RM: 로그인 성공 Ack (BLE)
    AP-->>RM: BLE Disconnect

    S->>AP: 등록된 디바이스 목록 전달
    AP->>AP: 디바이스 목록 저장
```

**전제 조건**

- RM이 이미 서버에 로그인된 상태
- AP는 BLE Advertising 중 (RM이 BLE로 AP를 탐색하여 연결)

---

## 3.3 AT-Patch 연결 및 측정 시작 시나리오

V1.0에서AT-Patch의 경우 측정시작 전까지는 BLE Periphearl로 동작한다. AT-GateAP에 의해 측정 시작(Livestart)가 되면 BLE Role를 변경해 BLE Central로 되어 AT-GateAP를 Scan하고 연결하는 동작을 한다. 아래 플로우는 측정 시작(Livestart) 까지 플로우 이며 이후 측정 시작 후 동작은 다음절에서 설명한다.

```mermaid
sequenceDiagram
    participant PATCH as AT-Patch (ECG)
    participant AP as AT-GateAP
    participant S as Server
    participant RM as AT-GateRM

    Note over PATCH: AT-Patch: BLE Peripheral (Advertise)
    Note over AP: AP: BLE Central (Scan)

    RM->>S: AT-Patch PSN 등록
    S->>AP: AT-Patch PSN 등록
    AP->>AP: Scanlist 추가
    PATCH->>PATCH: Power On, Adv Start
    AP-->PATCH: BLE Connect
    AP->>S: Patch 상태 업데이트
    AP->>PATCH: Livestart 명령 전송
    PATCH->>AP: Livestart Ack 전송

    Note over PATCH: 측정 시작
    PATCH-->>AP: BLE Disconnect
    AP->>S: Patch 상태 업데이트

    AP->>AP: Adv 시작
    PATCH->>PATCH: Adv 중지, Scan 시작
    PATCH-->>AP:BLE Connect
    PATCH->>AP: 데이터 전송
    AP->>S: 데이터 전송
  
```

**AT-Patch의 BLE 역할 구분**

| 항목               | 내용           |
| :----------------- | :------------- |
| AT-GateAP BLE 역할 | Central (Scan) |
| AT-Patch BLE 역할  | Periphearl     |
| 연결 주체          | AT-GateAP      |

---

## 3.3 Handover 시나리오

환자가 병실을 이동하거나 RSSI 약화로 현재 AP가 부적합해질 때, Patch가 새로운 AP를 찾아 연결해 전송상태를 계속 유지하는 시나리오

```mermaid
sequenceDiagram
    participant PATCH as AT-Patch
    participant AP_1 as 1번 AT-GateAP
    participant AP_2 as 2번 AT-GateAP
    participant AP_3 as 3번 AT-GateAP
    participant S as Server


    Note over PATCH, S: 정상적 통신상태, RSSI 1번 AP > 2번 AP > 3번 AP
    PATCH --> AP_1: BLE Connection
    PATCH --> AP_2: BLE Connection
    PATCH ->> AP_1: ECG 데이터 전송
    AP_1 ->> S: ECG 데이터 전송

    Note over PATCH, S : 환자 이동, RSSI  2번 AP > 1번 AP > 3번 AP

    PATCH --> AP_1: BLE Connection
    PATCH --> AP_2: BLE Connection
    PATCH ->> AP_2: ECG 데이터 전송
    AP_2 ->> S: ECG 데이터 전송

    Note over PATCH, S : 환자 이동, RSSI  2번 AP > 3번 AP > 1번 AP

    PATCH ->> AP_1: BLE Disconnect
    PATCH --> AP_2: BLE Connection
    PATCH ->> AP_3: BLE Connect
    PATCH --> AP_3: BLE Connection
    PATCH ->> AP_2: ECG 데이터 전송
    AP_2 ->> S: ECG 데이터 전송
```

**Handover 트리거 조건**

| 트리거           | 감지 주체 | 설명                                                                                         |
| :--------------- | :-------: | :------------------------------------------------------------------------------------------- |
| RSSI 임계값 이하 |   Patch   | Patch가 각 AP의 RSSI를 지속 모니터링, 기준 미만 시 데이터 전송 채널 변경 및 Disconnect 판단 |

> **V1.5 / V2.0 참고**: 3rd Party 기기(SpO2, BP)는 기본적으로 Handover를 지원하지 않는다.
> GateAP가 Central로서 기기에 먼저 연결하는 구조이므로, 기기 이동 시에는 서버의 기기 삭제 → 신규 AP 재등록 절차로 대응한다.

---

## 3.4 3rd Party 기기 등록 및 데이터 전송

3rd Party 연결시에는 GateAP는 **BLE Central**로 동작한다. 서버가 기기의 MAC/Serial을 AP에 전달하면 AP가 직접 스캔하여 연결한다.

```mermaid
sequenceDiagram
    participant RM as AT-GateRM
    participant S as Server
    participant AP as AT-GateAP
    participant SPO2 as SpO2 기기 (Nonin 3150 등)

    Note over RM,S: 기기 등록 절차
    RM->>S: SpO2 기기 등록 요청 (Serial 또는 MAC)
    S->>AP: 기기 등록 명령
    AP->>AP: 기기 등록 및 Scan list 추가
    AP->>AP: BLE Scan 시작

    SPO2->>SPO2: 전원 ON, BLE Advertising
    AP->>SPO2: 기기 연결
    AP->>S: 기기 연결 상태 보고

    loop 실시간 측정 데이터
        SPO2->>AP: SpO2 / HR 데이터 (BLE Notify)
        AP->>AP: 모델별 드라이버 파싱
        AP->>S: 센서 데이터 전달 (TCP)
        S->>RM: 데이터 표시
    end
```

---

## 3.5 기기 삭제 / 퇴실 시나리오

```mermaid
sequenceDiagram
    participant RM as AT-GateRM
    participant S as Server
    participant AP as AT-GateAP
    participant dev as AT-Patch, 3rd Party

    Note over RM,dev: 퇴실 또는 기기 회수 시
    S->>AP: 기기 삭제 명
    AP-->>dev: BLE Disconnect
    AP->>AP: 내부 관리 항목에서 삭제
    AP->>S: 연결 해제 및 상태 업데이트 보고
    S->>RM: 상태 업데이트 전달
```

---

---

# 부록

## A. 용어 정의

| 용어      | 설명                                        |
| :-------- | :------------------------------------------ |
| AT-GateAP | BLE-to-Wi-Fi 게이트웨이 제품명              |
| CM4       | Raspberry Pi Compute Module 4               |
| CYW55573  | Infineon AIROC Wi-Fi 6E 콤보 칩             |
| nRF54L15  | Nordic Semiconductor BLE SoC                |
| UART      | Universal Asynchronous Receiver-Transmitter |
| TLS       | Transport Layer Security                    |
| OTA       | Over-The-Air 펌웨어 업데이트                |
| WBS       | Work Breakdown Structure (작업 분류 체계)   |
| MS        | 마일스톤 (Milestone)                        |

---

*본 문서는 AT-GateAP V2.0 외주 개발 계약의 기초 자료입니다. 최종 계약 내용과 다를 수 있으며, 계약 체결 시 확정된 내용으로 갱신됩니다.*
