
스위치 하나를 논리적으로 여러 개로 쪼개는 기술이다. 물리적으로는 같은 스위치에 꽂혀있어도, VLAN이 다르면 서로 말을 못 섞는다. 브로드캐스트가 VLAN 선을 못 넘거든.

그래서 VLAN 다른 애들끼리 통신하려면 3계층 장비(라우터나 L3 스위치)를 거쳐야 한다. 쓰는 이유는 뻔하다 — 브로드캐스트 범위 줄여서 성능 챙기고, 부서별로 갈라서 보안 챙기고, 물리 배치 신경 안 쓰고 묶고 싶은 대로 묶고.

알아둘 포트 두 종류:
- Access 포트 — VLAN 하나에만 속하는 포트. PC 같은 단말이 꽂힌다.
- Trunk 포트 — 여러 VLAN을 한 선으로 몰아서 보내는 포트. 스위치끼리, 스위치-라우터 사이. (이건 Trunk 노트에서 따로)

---

## 실습 영상 (전체 시연)

<video src="https://github.com/moonimax/Network-Security-Lab/raw/main/Attachments/XSS%20find1.mp4" controls width="640"></video>

안 돌아가면: [영상 1 보기](../Attachments/XSS%20find1.mp4)

(참고로 이 파일 이름이 `XSS find1.mp4`로 돼있는데 내용은 VLAN 실습이다. 정리할 때 `vlan_demo1.mp4` 같은 걸로 바꾸고 여기 참조도 같이 바꾸는 게 깔끔하다.)

![](../Attachments/Pasted%20image%2020261124183657.png)

---

## 1. PC마다 IP / 게이트웨이부터 깔기

순서가 중요하다. 먼저 각 PC에 어떤 IP를 줄지 다 그려놓고 → 게이트웨이로 쓸 서브넷 주소를 정하고 → 그 다음에 R1 주소를 정한다.

### PC1부터

![](../Attachments/Pasted%20image%2020261124184215.png)

![](../Attachments/Pasted%20image%2020261124184354.png)

### PC2

![](../Attachments/Pasted%20image%2020261124184525.png)

![](../Attachments/Pasted%20image%2020261124184704.png)

### PC3부터는 서브넷이 다름

PC3부터는 다른 서브넷을 쓰니까 게이트웨이도 다르게 잡아야 한다. 앞이랑 똑같이 브로드캐스트로 쓸 자리 빼고 `.126`을 게이트웨이로.

![](../Attachments/Pasted%20image%2020261124184902.png)

![](../Attachments/Pasted%20image%2020261124184948.png)

(왜 `.126`이냐면, `/25`(255.255.255.128) 서브넷이면 호스트가 `.1~.126`이고 `.127`이 브로드캐스트다. 그래서 마지막 호스트인 `.126`을 게이트웨이로 쓴 거. 서브넷 넘어가면 게이트웨이도 그에 맞게 바뀐다.)

PC4, 5, 6도 똑같이 하면 1차로 IP/게이트웨이 세팅 끝.

![](../Attachments/Pasted%20image%2020261124185813.png)

그리고 아직 안 이어진 인터페이스끼리 케이블 쭉 연결.

---

## 2. R1 인터페이스 설정

R1에 물린 인터페이스들 다 잡아준다.

![](../Attachments/Pasted%20image%2020261124190252.png)

![](../Attachments/Pasted%20image%2020261124190449.png)

![](../Attachments/Pasted%20image%2020261124190506.png)

---

## 3. SW1에서 Access 포트로 VLAN 꽂기

SW1 가서 `switchport mode access`로 각 포트를 해당 VLAN에 넣어준다.

![](../Attachments/Pasted%20image%2020261124191023.png)

그러면 최종적으로 VLAN이 이렇게 잡힌다.

![](../Attachments/Pasted%20image%2020261124191131.png)

이어서 과제에 있던 VLAN 이름도 바꿔준다.

![](../Attachments/Pasted%20image%2020261124191303.png)

명령어는 대충 이런 식:
```
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

---

## 4. Ping으로 확인

PC1, PC3, PC5에서 ping 때리면 라우터 경로 거쳐서 통신된다.

![](../Attachments/Pasted%20image%2020261124191546.png)

### Broadcast ICMP로 격리 확인

이번엔 Broadcast ICMP 날려서 같은 VLAN 안 단말끼리만 되는지 확인.

<video src="https://github.com/moonimax/Network-Security-Lab/raw/main/Attachments/XSS%20find1%201.mp4" controls width="640"></video>



깔끔하게 잘 갈렸다. 
핵심은 브로드캐스트가 VLAN 선을 못 넘는다는 거. 그래서 같은 VLAN이면 응답 오고, 다른 VLAN이면 (라우팅 없으면) 답이 없어야 정상. 이걸로 VLAN이 제대로 격리됐는지 확인하는 거다.
