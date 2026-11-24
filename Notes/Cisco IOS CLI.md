Cisco IOS
- Operating System used on Cisco devices
![](../Attachments/Pasted%20image%2020261116200823.png)

R1# - 장비의 현재 상태를 보고, 일회성 동작을 실행하는 곳이다.
- show ip interface brief(인터페이스 상태 보기)
- show running-config(현재 설정 보기)
- ping, reload(재부팅), copuy(설정 저장)

R1(config)# -  장비의 설정 자체를 바꾸는 곳
- hostname R1(이름 바꾸기)
- interface g0/0 (특정 인터페이스 설정하러 들어가기)
- ip route ... (경로 추가)


과제 1. 장비 hostname 변경하기
![](../Attachments/Pasted%20image%2020261116201306.png)


과제 2. Encrpyt 되지 않은 비밀번호 평문 암호화
![](../Attachments/Pasted%20image%2020261116202611.png)

---
## 모드 구조

접속하면 아래 순서로 모드가 한 단계씩 깊어진다. 프롬프트 모양으로 지금 어느 모드인지 구분한다.

**R1>** — User EXEC mode

- 로그인 직후의 기본 모드. 상태 확인용 명령어 일부만 쓸 수 있고 설정은 못 한다.
- `enable` → Privileged EXEC로 이동

**R1#** — Privileged EXEC mode

- 장비의 현재 상태를 보고, 일회성 동작을 실행하는 곳이다.
- `show ip interface brief` (인터페이스 상태 보기)
- `show running-config` (현재 설정 보기)
- `ping`, `reload`(재부팅), `copy`(설정 저장)
- `configure terminal` → Global config로 이동

**R1(config)#** — Global configuration mode

- 장비의 설정 자체를 바꾸는 곳
- `hostname R1` (이름 바꾸기)
- `interface g0/0` (특정 인터페이스 설정하러 들어가기)
- `ip route ...` (경로 추가)

**R1(config-if)#** — Interface configuration mode

- 인터페이스 하나에만 적용되는 설정
- `ip address 192.168.1.1 255.255.255.0`, `no shutdown`

빠져나올 때

- `exit` : 한 단계 위로
- `end` 또는 `Ctrl+Z` : 모드 상관없이 바로 Privileged EXEC로

---

## 설정이 저장되는 곳

- **running-config** : RAM에 있는, 지금 동작 중인 설정. 전원이 꺼지면 사라진다.
- **startup-config** : NVRAM에 있는 설정. 부팅할 때 이걸 읽어서 running-config로 올린다.
- 설정을 바꾸면 running-config에만 반영되므로, 유지하려면 저장해야 한다.
    - `copy running-config startup-config` (= `write`)

---

## 과제 1. 장비 hostname 변경하기

../Attachments/Pasted image 20261116201306.png

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

- hostname은 입력하는 즉시 프롬프트에 반영된다. 설정이 적용됐는지 눈으로 바로 확인할 수 있는 명령어.
- 장비 식별용 이름이라 네트워크 통신 자체에는 영향이 없다.

---

## 과제 2. Encrypt 되지 않은 비밀번호 평문 암호화

../Attachments/Pasted image 20261116202611.png

`enable password`나 `line` 아래에 설정한 password는 running-config에 **평문 그대로** 보인다. 즉 `show running-config`만 봐도 비밀번호가 노출된다.

```
R1(config)# service password-encryption
```

- 이 명령을 넣으면 running-config의 평문 password가 **Type 7** 로 바뀐다.
- 다만 Type 7은 암호화가 아니라 단순 인코딩이라 복호화가 가능하다. 어깨 너머로 보이는 것 정도만 막아주는 수준.
- 실제로 안전하게 하려면 해시를 쓰는 `enable secret`을 쓴다.
    - `enable password` : 평문 / Type 7
    - `enable secret` : 해시로 저장(복호화 불가). 둘 다 설정되어 있으면 secret이 우선한다.