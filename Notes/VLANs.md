![](../Attachments/XSS%20find1.mp4)![](Attachments/Pasted%20image%2020261124183657.png)

아래 문제를 해결하기 위해서는 다음과 같은 순서를 따라야 한다. 
먼저, 각 PC에서 어떤 ip를 할당해야 적합한지 다 그려야한다.
이후에 Gateway 주소로 사용할 적합한 Subnet 주소를 알아야 한다. 그 이후에 R1의 주소를 정할 수 있다.

먼저 PC1부터 진행주도록 하자.
![](../Attachments/Pasted%20image%2020261124184215.png)

![](../Attachments/Pasted%20image%2020261124184354.png)


PC2는 다음과 같이 설정해주자.
![](../Attachments/Pasted%20image%2020261124184525.png)
![](../Attachments/Pasted%20image%2020261124184704.png)


다른 Subnet을 사용해주는 PC3부터는 Default Gateway를 다르게 설정해줘야한다. 위에서 설정한 것과 동일하게 broadcast address로 지정할 영역을 제외한 .126으로 만들어줘야한다.

![](../Attachments/Pasted%20image%2020261124184902.png)
![](../Attachments/Pasted%20image%2020261124184948.png)


이어서 PC4, PC5, PC6를 해주면... 설정이 완료가 될 것이다.
그래서 1차적으로 PC에 맞는 ip와 gateway 설정을 완료해주었다.

![](../Attachments/Pasted%20image%2020261124185813.png)
그리고 나서 위에 그림처럼 케이블이 연결되지 않는 인터페이스끼리 서로 케이블을 이어주자.

그 다음은 R1 라우터와 연결되어 있는 모든 인터페이스 설정을 이어가도록 하자.
![](../Attachments/Pasted%20image%2020261124190252.png)

![](../Attachments/Pasted%20image%2020261124190449.png)![](../Attachments/Pasted%20image%2020261124190506.png)


그리고 다시 이어서 SW1 스위치에서 switchport mode acccess 기능을 통해서 VLAN에 속하는 인터페이스들을 설정해줘야한다.
![](../Attachments/Pasted%20image%2020261124191023.png)


그렇게 하게 된다면 최종적으로는 VLAN은 아래와 같이 설정을 마무리하게 된다.

![](../Attachments/Pasted%20image%2020261124191131.png)

오예~~~
이어서 과제에 있었던 VLAN 이름까지 바꿔주도록 하자.

![](../Attachments/Pasted%20image%2020261124191303.png)


최종적으로 마지막 연결 확인 단계에서 각 PC1, PC3, PC5에서 ping을 하게되면 Router의 경로를 지나 broadcast로 맺어진 end-point 단말과 소통이 가능해진다. 

![](../Attachments/Pasted%20image%2020261124191546.png)


자 이번에는 Broadcast ICMP를 보내 VLAN안에 있는 단말과만 소통이 가능한지도 확인해보도록 하자.

![](../Attachments/XSS%20find1%201.mp4)

아주 깔끔하게 세팅된 상황을 볼 수 있다!