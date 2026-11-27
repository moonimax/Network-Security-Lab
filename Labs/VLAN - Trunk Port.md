## Trunk 포트가 뭐냐

여러 VLAN을 한 선에 몰아서 보내는 포트다. Access 포트가 VLAN 하나만 나르는 거랑 반대.

주로 스위치끼리, 아니면 스위치-라우터 사이 연결에 쓴다. 근데 여러 VLAN이 한 케이블을 같이 타니까, 받는 쪽이 "이 프레임 어느 VLAN 꺼지?" 를 알아야 한다. 그래서 프레임에 VLAN 꼬리표(태그)를 붙여서 보낸다.

Access랑 비교하면:

- Access → VLAN 1개, 태그 없음, PC 같은 단말이 꽂힘, `switchport mode access`
- Trunk → VLAN 여러 개, 802.1Q 태그 붙음, 스위치/라우터끼리, `switchport mode trunk`

---

## 802.1Q — 태그 붙이는 방식

IEEE 802.1Q가 이더넷 프레임에 4바이트 VLAN 태그를 끼워넣는 표준이다. 출발지 MAC 뒤에 쏙 들어간다.

태그 안에 중요한 거:

- VLAN ID (12비트) — VLAN 번호. 1~4094 쓸 수 있다.
- 우선순위(PCP, 3비트) — QoS용.

그리고 Native VLAN이라는 게 있다. 트렁크에서 태그 안 붙이고 그냥 보내는 VLAN(기본은 VLAN 1)이다. 양쪽 스위치의 Native VLAN이 서로 같아야 한다. 안 그러면 VLAN이 새거나 꼬인다. 보안상으로는 Native VLAN을 안 쓰는 전용 번호로 바꿔두는 게 좋다 (VLAN Hopping 공격 막으려고).

설정은 대충:

```
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# switchport trunk native vlan 99
```

---

## ROAS (Router on a Stick)

라우터 물리 포트 하나로 VLAN 여러 개를 라우팅하는 방법이다. 
이름이 "막대기에 올린 라우터"인 게 웃긴데, 실제로 그림 그려보면 라우터 하나에 선 하나 달랑 꽂혀있어서 그렇다.

원리는 이렇다. 물리 포트 하나를 서브인터페이스 여러 개로 쪼개고, 쪼갠 거 하나당 VLAN 하나씩 매핑한다. 스위치-라우터 사이 선은 트렁크로 깔고. 그러면 각 서브인터페이스가 그 VLAN의 게이트웨이 노릇을 한다.

```
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0

R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```

`encapsulation dot1Q 10`이 "이 서브인터페이스는 VLAN 10 담당이야" 하고 못 박는 거다. 그러면 VLAN 10 PC → `g0/0.10`(게이트웨이) → 라우터가 길 찾아서 → VLAN 20으로, 이렇게 넘어간다.

---