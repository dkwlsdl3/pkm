---
title: LNet 망 이름이 겹치는 다른 PC는 피어 건강값 경보를 매일 띄운다
tags:
  - tech
  - lustre
  - troubleshooting
created: 2026-12-01 (화)
---

# LNet 망 이름이 겹치는 다른 PC는 피어 건강값 경보를 매일 띄운다

> **TL;DR**: 서버 VM들이 「LNet 전송 실패」 경보를 매일 냈다. 원인은 서버가 아니었다. 사내망 `tcp1`로 붙었던 개발 PC에 **자기 시험 환경용 LNet 망 `tcp`** 가 따로 있었고, 이름과 대역이 서버 내부망 `tcp`와 같았다. Multi-Rail 피어 탐색이 그 PC의 `…@tcp` 주소까지 알려 주자, 서버는 같은 망이라 여기고 그 주소로 보냈다가 실패해 건강값을 깎았다. 남은 피어는 `lnetctl peer del --prim_nid <NID> --force`로 지운다. 근본 해결은 망 이름을 겹치지 않게 하는 것이다.

| 표기 | 원어 | 뜻 |
|---|---|---|
| LNet | Lustre Networking | Lustre 전용 네트워크 계층. IP 위에 자기 망 이름(`tcp`, `tcp1`…)을 따로 둔다 |
| NID | Network Identifier | LNet 주소. `IP@망이름` 형식 |
| Multi-Rail | — | 한 노드가 여러 NID를 가지는 LNet 기능. 피어 탐색(discovery)으로 상대의 NID 목록 전체를 주고받는다 |
| health value | — | LNet이 NI(Network Interface)·피어마다 매기는 건강값. 1000이 정상이고 전송 실패마다 깎이며, 회복되면 다시 오른다 |

## 증상

- 서버 VM 여러 대가 같은 대상 NID 하나를 두고 「LNet 전송 실패, 건강값 900/1000」 경보를 낸다.
- 경보가 매일 비슷한 시각에 다시 뜬다(경보 쪽에 24시간 중복 억제가 있으면 하루 한 번씩).
- 대상 NID의 IP가 서버 내부망 대역에 들어 있다. 그런데 그 IP를 가진 장비가 내부망에 없거나, 있어도 Lustre 노드가 아니다.

## 원인

LNet은 **망 이름이 같으면 같은 물리망**이라고 가정하고 경로를 고른다([[lustre-second-lnet-for-external-clients]]와 같은 원리를 뒤집은 경우다).

```text
서버 VM          : <INTERNAL_IP>@tcp (내부 브리지)   + <LAN_IP>@tcp1 (사내망)
개발 PC          : <PC_LOCAL_IP>@tcp (PC 안 시험 VM용 브리지) + <PC_LAN_IP>@tcp1
                    ↑ 서버 내부망과 이름·대역이 같다
```

1. 개발 PC가 `tcp1`로 서버에 붙는다.
2. Multi-Rail 피어 탐색이 PC의 NID 목록 전체를 서버에 알린다. 여기에 `<PC_LOCAL_IP>@tcp`도 들어 있다.
3. 서버에도 `tcp` NI가 있으므로, 서버는 그 NID로 직접 보낼 수 있다고 판단한다. 실제로는 서버 내부 브리지에 그런 피어가 없어서 전송이 실패한다.
4. 실패할 때마다 그 피어의 건강값이 깎인다. PC가 연결을 끊은 뒤에도 서버에 피어 항목이 남아 있어서 경보가 계속 뜬다.

같은 시기에 OSS VM을 일부러 멈추는 시험(`virsh suspend`)을 돌렸다면, 그 VM에서 나온 값은 이 원인과 별개다. 경보마다 대상 NID를 보고 갈라야 한다.

## 해결

```bash
# 1) 어느 피어가 깎였는지 확인 (각 서버 VM)
lnetctl net show
lnetctl peer show -v 2 | grep -B2 -A8 '<PC_LOCAL_IP>@tcp'

# 2) 남은 피어 지우기 — Lustre가 쥔 primary NID는 --force 없이 지워지지 않는다
lnetctl peer del --prim_nid <PC_LOCAL_IP>@tcp --force
```

- 지워도 그 PC가 다시 붙으면 같은 증상이 돌아온다.
- **근본 해결(추천)**: PC 안 시험 환경의 LNet 망 이름을 서버와 겹치지 않게 바꾼다(예: `tcp9`). 대역도 서버 내부망과 다른 것으로 둔다. 망 이름이 다르면 서버는 그 NID로 보낼 경로가 없다고 보고 시도하지 않는다.
- 경보를 볼 때는 「서버 장애」로 바로 읽지 말고 대상 NID가 누구인지부터 본다. 서버끼리의 NID가 아니라면 외부 클라이언트의 흔적일 가능성이 높다.

---

## 관련

- [[lustre-overview]]
- [[lustre-second-lnet-for-external-clients]] — 다른 IP망 클라이언트는 별도 LNet 망으로 붙인다(같은 원리의 반대쪽)
- [[lustre-lnet-nic-misdetection]] — LNet NIC 오설정
- [[lustre-client-eviction-under-load]] — 건강값이 아니라 실제 축출이 나는 경우
