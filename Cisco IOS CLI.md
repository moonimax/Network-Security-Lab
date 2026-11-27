# Cisco IOS CLI

Cisco IOS는 Cisco 라우터/스위치 돌리는 운영체제다. 명령줄(CLI)로 장비를 만진다.

![](../Attachments/Pasted%20image%2020261116200823.png)

---

## 모드가 단계별로 깊어진다

접속하면 모드가 한 칸씩 깊어지는데, 프롬프트 모양 보면 지금 어느 모드인지 바로 안다.

R1> — User EXEC
로그인하면 처음 떨어지는 데. 할 수 있는 게 거의 없다. 상태 구경 정도. `enable` 치면 다음 단계로.

R1# — Privileged EXEC
여기선 상태 보고 일회성 동작 돌린다. `show ip interface brief`(인터페이스 상태), `show running-config`(현재 설정), `ping`, `reload`(재부팅), `copy`(저장) 이런 거. `configure terminal` 치면 설정 모드로.

R1(config)# — Global config
이제 설정을 진짜 바꾸는 데다. `hostname R1`(이름), `interface g0/0`(특정 포트 들어가기), `ip route ...`(경로 추가).

R1(config-if)# — Interface config
포트 하나한테만 먹히는 설정. `ip address 192.168.1.1 255.255.255.0`, `no shutdown`(포트 켜기).

나올 때는 `exit`가 한 칸 위로, `end`나 `Ctrl+Z`는 모드 상관없이 바로 Privileged(#)로 튕겨나온다.

---

## 설정 저장되는 데가 두 군데다

이게 좀 헷갈리는데 간단하다.

- running-config — RAM에 떠있는, 지금 돌고 있는 설정. 전원 꺼지면 날아간다.
- startup-config — NVRAM에 저장된 거. 부팅할 때 이걸 읽어서 running으로 올린다.

그래서 설정 바꾸면 running에만 반영됨. 유지하려면 꼭 저장해야 한다. `copy running-config startup-config` (= `write`). 이거 안 하고 재부팅하면 바꾼 거 다 날아감. 자주 까먹는 포인트.

---

## 과제 1. hostname 바꾸기

![](../Attachments/Pasted%20image%2020261116201306.png)

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

hostname은 치는 순간 프롬프트에 바로 바뀌어서 "아 적용됐네" 눈으로 확인된다. 그냥 장비 이름표라서 통신 자체엔 영향 없다.

---

## 과제 2. 평문 비밀번호 가리기

![](../Attachments/Pasted%20image%2020261116202611.png)

`enable password`나 `line` 밑에 건 비번은 running-config에 평문 그대로 보인다. 즉 `show running-config`만 때려도 비번이 다 보인다는 거. 이거 가리려고:

```
R1(config)# service password-encryption
```

이거 넣으면 평문이 Type 7로 바뀐다. 근데 Type 7은 암호화가 아니라 그냥 인코딩이라 맘먹으면 바로 풀린다. 어깨너머로 훔쳐보는 거나 막는 수준.

진짜 안전하게 하려면 해시로 저장하는 `enable secret`을 써야 한다.
- `enable password` → 평문 / Type 7 (약함)
- `enable secret` → 해시 저장, 복호화 불가. 둘 다 걸려있으면 secret이 이긴다.

(요즘 IOS는 secret에 Type 8/9 같은 센 해시도 지원한다. 비번은 웬만하면 이걸로.)
