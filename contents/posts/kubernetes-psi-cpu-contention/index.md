---
title: "Kubernetes PSI로 CPU 경합 보기: 사용률 100%가 같은 뜻이 아니다"
description: "CPU 사용률만으로는 워크로드가 CPU를 기다리고 있는지 알 수 없다. Kubernetes v1.36에서 stable이 된 PSI 지표를 kubelet에서 읽는 방법과, 사용률과 압력을 같이 볼 때 갈리는 세 가지 경우를 Kubernetes 공식 블로그 글 기준으로 정리했다."
date: 2026-12-05T09:40:00
update: 2026-12-05T09:40:00
tags:
  - Kubernetes
  - DevOps
  - Performance
---

노드 CPU 사용률이 100%라는 숫자는 생각보다 많은 걸 숨긴다. 일이 딱 맞게 차 있는 상태일 수도 있고, 처리할 일이 CPU보다 훨씬 많아 작업들이 줄 서서 기다리는 상태일 수도 있다. 사용률로는 둘을 구분할 수 없다. 12월 1일 Kubernetes 공식 블로그에 올라온 글은 이 차이를 Linux의 **PSI(Pressure Stall Information)**로 구분하는 방법을 보여 준다. PSI 지표는 Kubernetes v1.36부터 stable이라 지금 쓰는 클러스터에서도 바로 꺼내 볼 수 있다.

> CPU 사용률이 높을 때, 그게 정상적인 포화인지 경합인지 어떻게 구분할까?

> 이 글은 Kubernetes 블로그의 "Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention" 글을 읽고 정리했다. 글의 수치는 kind 클러스터에서 만든 합성 부하 결과이고, 운영 환경 기준값이 아니다.

## 1. PSI가 재는 것

사용률은 CPU가 얼마나 바빴는지를 잰다. PSI는 작업이 CPU를 얼마나 기다렸는지를 잰다. CPU 압력에는 두 줄이 있다.

| 지표   | 의미                                      | 값                         |
| ------ | ----------------------------------------- | -------------------------- |
| `some` | 하나 이상의 작업이 CPU를 기다린 시간 비율 | `avg10`, `avg60`, `avg300` |
| `full` | 모든 작업이 동시에 기다린 시간 비율       | 원글에서는 쓰지 않았다     |

`avg10`은 최근 10초 평균이다. 원글은 주로 `some.avg10`을 본다.

## 2. kubelet에서 읽는 방법

PSI는 kubelet이 두 군데로 노출한다. Summary API에서는 노드는 `.node.cpu.psi`, 파드는 `.pods[].cpu.psi`에 있다.

```bash
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/stats/summary" \
  | jq '{cores: (.node.cpu.usageNanoCores / 1e9), psi: .node.cpu.psi}'
```

사용 코어 수와 압력을 한 번에 볼 수 있게 묶은 명령이다. 프로메테우스로 모으고 있다면 kubelet의 `/metrics/cadvisor`에 있는 `container_pressure_cpu_waiting_seconds_total`이 같은 정보를 누적 카운터로 준다.

노드가 cgroup v2여야 한다. 노드에서 확인하는 방법도 원글에 있다.

```bash
stat -fc %T /sys/fs/cgroup   # cgroup2fs 가 나와야 한다
cat /proc/pressure/cpu
```

## 3. 실험이 보여 준 세 가지 경우

원글은 kind v0.33.0, Kubernetes v1.36.1, metrics-server v0.8.0으로 CPU 2개짜리 워커 노드를 만들고, busybox 컨테이너 안에서 무한 루프를 돌려 부하를 줬다. 10초 간격으로 12번 읽은 평균이다.

| 실험                         | 노드 사용량 | CPU 압력 `some` |
| ---------------------------- | ----------- | --------------- |
| A: 파드 1개, 루프 2개        | `2001m`     | 0.33%           |
| B: 파드 3개, 루프 6개        | `2001m`     | 99.63%          |
| C: 파드 1개, `cpu=500m` 제한 | `517m`      | 75.23%          |

A와 B는 `kubectl top`으로 보면 똑같다. 둘 다 2코어를 꽉 쓰고 있다. 그런데 A는 일이 CPU에 맞게 들어간 상태이고, B는 CPU 2개에 루프 6개가 몰려 거의 항상 누군가 기다리는 상태다. B에서 파드별 사용량은 600m대로 나뉘었다. 사용률 대시보드만 보고 있었다면 이 둘을 같은 상태로 판단했을 것이다.

개인적으로는 C가 가장 쓸모 있어 보였다. 노드는 대부분 놀고 있는데 압력은 75%다. 원인은 파드 자신의 CPU limit이었다. 원글은 CFS 쓰로틀링 카운터로 이를 확인한다.

```bash
kubectl get --raw /api/v1/nodes/psi-demo-worker/proxy/metrics/cadvisor \
  | grep -E 'container_cpu_cfs_throttled_(periods|seconds)_total' \
  | grep 'container="spin"'
```

결과에서 `container_cpu_cfs_throttled_periods_total`이 1905였다. "노드는 한가한데 이 서비스만 느리다"는 상황에서 limit을 의심해 볼 근거가 숫자로 나오는 셈이다.

## 4. 읽는 법과 한계

원글의 해석을 표로 옮기면 이렇다.

| 사용률      | 압력        | 해석                          |
| ----------- | ----------- | ----------------------------- |
| 높음        | 낮음        | 일이 CPU에 맞게 들어가 있다   |
| 높음        | 높음        | 실행 대기 작업이 CPU보다 많다 |
| 노드는 여유 | 파드만 높음 | 파드의 limit을 먼저 의심한다  |

주의할 점도 원글에 적혀 있다. 이 실험은 2코어 kind 노드의 합성 부하다. kind 워커 자체가 컨테이너라서 노드 수준 `full`이 0이 아니게 나오기도 했다. 그리고 저자는 모든 워크로드에 통하는 PSI 임계값은 정하지 않겠다고 말한다. 워크로드 자신의 평소 값, 그리고 지연 시간이나 큐 길이와 같이 비교하라는 게 권고다. 알람 기준을 바로 하나 정해 쓰기보다는, 우선 대시보드에 사용률 옆에 압력 그래프를 붙여 평소 값을 쌓아 두는 것부터가 현실적이다.

`kubectl top`의 CPU(%)가 50%나 12%로 보였다는 점도 기억할 만하다. 실험 노드의 cpuset을 2개로 묶었어도 Kubernetes는 머신의 CPU 4개를 기준으로 퍼센트를 계산했다. 퍼센트 값만 보고 판단하면 여유가 있는 것처럼 착각하기 쉽다.

### 점검 목록

- [ ] 노드가 cgroup v2(`cgroup2fs`)인지 확인했는가
- [ ] Summary API나 cadvisor에서 PSI 값이 나오는지 봤는가
- [ ] 사용률 대시보드 옆에 `some.avg10` 그래프를 붙였는가
- [ ] 느린 서비스는 쓰로틀링 카운터를 같이 확인하는가
- [ ] 임계값 대신 서비스별 평소 값을 먼저 쌓고 있는가

## 참고 자료

- [Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)
