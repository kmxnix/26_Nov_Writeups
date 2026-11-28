# [Web] Espace Manager
![alt text](../images/espacemana.png)

문제는 아래와 같다. 

```
Tricatel의 관리자 공간은 JWT 토큰으로 보호됩니다. 귀하의 계정은 단지 ‘직원’ 계정일 뿐입니다. 어느 날 밤, 지친 개발자가 프로덕션 환경에서 토큰 인증을 대충 처리해 버렸습니다… 관리자 권한을 만들어서 경영진의 상여금 내역을 확보하세요.
```
JWT 토큰 / 토큰 인증 대충 처리 << 이 키워드들을 보니 Inspect -> Application -> Cookies에서 세션 조작으로 풀릴 것 같은 느낌이 들었다. 

![alt text](../images/session.png)

여기 있는 값들을 긁어서 JWT decoder에 넣어주자. 
![alt text](../images/decode.png)

 **role**을 어드민으로 바꿔주면 될 듯하다. 하지만 예전에 풀어봤던 웹 문제 경험에 기반하면 alg도 none으로 바꿔줘야 한다. 이건 JWT 구조를 복습하면서 살펴보자. 

![alt text](<../images/image copy.png>)
세 조각(?)으로 쪼갤 수 있는데, 마지막 부분이 시그니처다. 이 시그니처를 그냥 비워두고도 통과시키려면 알고리즘을 none으로 설정해 주는 것이 핵심이다. 

![alt text](../images/encode.png)

encode 사이트에서 값을 요렇게 바꿔주면 된다. alg은 none으로(이렇게 하면 시그니처 값을 요구하지 X), role은 admin으로 두 가지 값만 변경하면 된다. 

오른쪽을 복사해서 아래처럼 세션 값을 바꿔줬다.

![alt text](../images/sessionde.png)
![alt text](../images/addmin.png)

저장하고 새로고침을 admin으로 할당이 되면서 플래그가 뜬다.

🚩 `CyberZerk{JWT_4lg_N0n3_C_3st_N0n}`

![alt text](../images/esflag.png)
