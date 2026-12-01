---
title: Ubuntu 의 userdel 은 zsysctl 을 불러 인증 창을 띄운다
tags:
  - tech
  - troubleshooting
created: 2026-12-01 (화)
---

# Ubuntu 의 userdel 은 zsysctl 을 불러 인증 창을 띄운다

> **TL;DR**: 시험을 돌릴 때마다 Ubuntu 데스크톱에 관리자 인증 창이 떴다. 시험이 격리된 사본 계정 파일로 `userdel`을 부르는데, Ubuntu의 `userdel`은 계정을 지울 때 `zsysctl userdata dissociate <user>`도 함께 부른다. 그 요청이 polkit 권한(`com.ubuntu.zsys.system-write`)을 요구해서 인증 창이 떴다. 시험 이름공간 안에서 `zsysctl`을 `/bin/true`로 가리면 사라진다.

zsys는 Ubuntu가 ZFS 루트 설치에서 쓰던 시스템·사용자 데이터셋 관리 도구다. polkit은 권한이 필요한 작업을 허락할지 정하는 데몬이고, 데스크톱 세션에서는 인증 창을 띄워 묻는다.

## 증상

- 계정을 다루는 시험이나 스크립트를 돌릴 때 데스크톱에 「인증이 필요합니다」 창이 반복해서 뜬다.
- 창을 닫아도 시험은 대개 통과한다. 그래서 무엇이 띄웠는지 알아채기 어렵다.
- 저널에 이런 줄이 남는다.

```text
polkitd(authority=local): Operator of unix-session:3 FAILED to authenticate to gain
authorization for action com.ubuntu.zsys.system-write for unix-process:… [zsysctl userdata dissociate <user>]
```

## 원인

- Ubuntu가 패치한 `userdel`은 `zsysctl`이 설치돼 있으면 지우는 계정의 ZFS 사용자 데이터 연결을 끊으려고 `zsysctl userdata dissociate <user>`를 부른다.
- 시험은 `/etc`를 사본으로 바꿔 끼운 격리 환경에서 `userdel`을 돌린다. 하지만 `zsysctl`은 호스트 데몬(zsysd)에 요청을 보내고, 그 요청이 호스트의 polkit 권한 검사를 거친다. 격리가 계정 파일까지만 미치고 이 호출은 막지 못한다.

## 해결

시험 격리 안에서만 `zsysctl`을 아무 일도 하지 않는 실행 파일로 가린다. 호스트 설정은 건드리지 않는다.

```bash
# bubblewrap 격리 예: zsysctl 이 있을 때만 /bin/true 로 덮는다
args=()
[ -e /usr/sbin/zsysctl ] && args+=(--ro-bind /bin/true /usr/sbin/zsysctl)

bwrap --bind / / "${args[@]}" \
      --bind "$TMP_ETC" /etc \
      --dev /dev --proc /proc \
      userdel -f testacct
```

- 원인을 찾을 때는 `journalctl -u polkit` 또는 `journalctl | grep 'FAILED to authenticate'`로 어떤 action과 명령이 권한을 요청했는지 본다.
- 운영 서버(EL 계열)의 `userdel`에는 이 호출이 없다. 개발 PC가 Ubuntu일 때만 나는 차이라서, 시험이 「호스트 배포판별 동작」을 함께 단언해야 하는 경우가 있다(예: `USERGROUPS_ENAB` 설정에 따라 개인 그룹이 지워지는지가 갈린다).

---

## 관련

- [[os-overview]]
- [[linux-permissions]]
