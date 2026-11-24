![](Attachments/Pasted%20image%2020261124183657.png)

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
