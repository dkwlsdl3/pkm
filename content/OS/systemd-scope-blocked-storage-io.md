---
title: 스토리지 I/O가 멈췄을 때 systemd 서비스 재시작 분리
tags:
  - tech
  - troubleshooting
created: 2026-12-09 (수)
---

# 스토리지 I/O가 멈췄을 때 systemd 서비스 재시작 분리

> **요약** I/O(Input/Output, 입출력)를 기다리는 작업 자식을 별도 스코프에 두면 서비스 재시작과 작업 정리에 각각의 대기 경계를 둘 수 있다.

## 증상

원격 파일시스템이 응답하지 않을 때 디렉터리 사용량 조회나 파일 복사가 멈춘다. 서비스가 요청 시간 제한에 맞춰 응답했더라도, 같은 유닛에 속한 자식이 남아 서비스 재시작이 늦어질 수 있다.

## 원인

systemd는 Linux의 서비스 관리자다. 기본 `KillMode=control-group`에서 서비스를 중지할 때 유닛의 제어 그룹에 남아 있는 프로세스에 종료 신호를 보낸다. 커널이 중단할 수 없는 대기 중인 프로세스는 신호를 받아도 해당 대기에서 빠져나올 때까지 종료가 늦어질 수 있다. [systemd.kill 매뉴얼](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html) · [Linux 커널 대기 큐 문서](https://www.kernel.org/doc/html/latest/driver-api/basics.html)

## 해결

1. 멈출 수 있는 저장 작업을 서비스에서 꺼내 별도 systemd 스코프의 작업 프로세스에 맡긴다. 스코프는 systemd가 이미 만들어진 프로세스를 하나의 제어 그룹으로 관리하는 임시 유닛이다. [systemd.scope 매뉴얼](https://www.freedesktop.org/software/systemd/man/latest/systemd.scope.html)
2. 요청을 언제 접을지와 작업을 어떻게 중지할지를 각각 정한다. 서비스 종료 때는 자신이 만든 스코프에만 정리를 요청하고, 정리 완료를 동기적으로 기다려 서비스 재시작을 막는 경로를 피한다.
3. 작업 결과를 실제로 확인하기 전까지 성공으로 기록하지 않는다. 검증할 때는 저장 작업을 지연시킨 상태에서 새 서비스의 요청 처리, 중간 파일 노출 여부, 늦게 끝난 작업의 정리를 각각 확인한다.

## 관련

- [[os-overview]]
- [[systemd-service]]
- [[systemd-automount-watchdog]]
