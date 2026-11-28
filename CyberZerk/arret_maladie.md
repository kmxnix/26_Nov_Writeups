# [Web] Arrêt Maladie

![alt text](../images/arretmaladie.png)

웹 문제다. 문제를 번역하면 아래와 같다. 
```
병가
결근 관리 포털이 온라인에 개설되었습니다.
여러분은 자신의 휴가 신청 기록에 접근할 수 있습니다. 
한 동료가 경영진의 견딜 수 없는 압박 때문에 어제 병가를 냈으며, 그 사람의 기록은 여러분의 기록 바로 앞에 있을 것입니다. 그 동료의 결근 보고서를 읽을 방법을 찾으세요.
```

문제를 읽어보니 **그 사람의 기록은 여러분의 기록 바로 앞에 있을 것입니다.** 가 핵심인 것 같다. 

일단 링크로 들어가보자!

![alt text](../images/link.png)
링크 자체가 힌트였던 게.. 웹 프로그래밍 수업에서도 배웠던 저 1042 파라미터가 상당히 신경쓰였다. 

dossier_id=1042니까, 내 앞 사람 병결 아이디는 1041이 아닐까..? 라는 유추를 했는데 아래 사진처럼 링크를 치고 들어가면 바로 플래그가 뜬다. 


![alt text](../images/lnk.png)

🚩 `CyberZerk{ID0R_M4n4g3m3nt_T0x1qu3}`

![alt text](../images/malato_flag.png)


### +) 간단 복습
플래그는 얻었지만.. 저렇게 URL에서 파라미터만 변경하면 사이트의 중요 파일 or 명시적으로 드러나지 않은 경로로 이동할 수 있는 취약점 명칭이 생각나지 않아서 찾아봤다. 

플래그에도 나와있는 단어인데 **IDOR 취약점**이다. 

https://www.sentinelone.com/ko/cybersecurity-101/cybersecurity/insecure-direct-object-reference/?utm_source=https%3A%2F%2Fwww.google.com%2F&utm_medium=organic-search

안전하지 않은 직접 객체 참조로, 공격자가 URL 매개변수를 변경해서 데이터를 탈취할 수 있는 취약점이다. 

