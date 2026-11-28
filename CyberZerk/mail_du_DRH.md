# [For] mail du DRH
![alt text](../images/maildudrh.png)

문제를 번역해 보면 아래와 같다.
```
인사 담당 부서장이 보낸 내부 이메일을 전달해 드립니다. 그 사람은 이 메일이 “진짜”라고 주장합니다. 하지만 직원들은 절대 그런 메일을 보낸 적이 없다고 단언합니다. 이 메일이 실제로 어디서 온 것인지, 그리고 그 뒤에 무엇이 숨겨져 있는지 밝혀내십시오.
```

프랑스어를 번역한 거라 잘 된 건지 확신을 못하겠지만.. 일단 풀어보자. 이메일 문제답게 파일로는 eml 파일 하나만 첨부되어 있다. 


![alt text](../images/eml.png)

예전에 배웠던 이메일 포렌식 스터디를 리마인드해 보면서 풀어보면 될 듯하다.

일단 문제에 기반했을 때 알아내야 하는 건 아래와 같다.


- 이 메일이 실제로 어디에서 온 것인지
- 그 뒤에 무엇이 숨겨져 있는지 -> 아마 여기에 플래그가 들어있지 않을까..


간단 복습용으로 생각하면 eml 파일은 크게 헤더랑 바디로 구성이 되어있는 원본 이메일 파일이다. 헤더에는 **메세지의 출발지, 전송 시점, 도착지**가 적혀있고, 바디에는 **이메일을 통해 전달된 메세지 내용**이 들어있다.


이 문제에서는 무엇이 숨겨져 있는지를 찾는 게 플래그랑 가장 가까운 단서라고 보았다. 그리고 포렌식 스터디를 했을 때도 인코딩되어 있는 내용을 디코딩했을 때 핵심 값을 구할 수 있었다. 특히 >>첨부파일 파트<<를 잘 봐줘야 했다. 


![alt text](../images/image.png)

이번에도 3번 Attachment Section을 공략해보자.

```
Content-Type: application/octet-stream; name="note_interne_rh.txt"
Content-Transfer-Encoding: base64
Content-Disposition: attachment; filename="note_interne_rh.txt"

Tk9URSBJTlRFUk5FIC0gQ09ORklERU5USUVMIFJICk9iamV0IDogc3VydmVpbGxhbmNlIGRlcyBh
cnJldHMgbWFsYWRpZQoKQ29uc2lnbmUgZGUgbGEgRGlyZWN0aW9uIDogY29udGVzdGVyIHN5c3Rl
bWF0aXF1ZW1lbnQgbGVzIGFycmV0cwpkZSBwbHVzIGRlIDMgam91cnMgZXQgYmxvcXVlciBsZXMg
YWNjZXMgaW5mb3JtYXRpcXVlcyBkdSBzYWxhcmllLgpOZSBwYXMgbGFpc3NlciBkZSB0cmFjZSBl
Y3JpdGUgY290ZSBzYWxhcmllLgoKUHJldXZlIGRlIGwnb3JkcmUgOiBDeWJlclplcmt7TTRpbF9T
cDAwZjNfUDB1cl9TdXJ2MzFsbDNyX0wzc19BcnIzdHN9Cg==
```

쓱 훑어보면 아~ txt 파일이 들어가 있구나.. 하면 된다. 핵심은 내용이 base64로 인코딩되어 있다는 부분이다.

```
Tk9URSBJTlRFUk5FIC0gQ09ORklERU5USUVMIFJICk9iamV0IDogc3VydmVpbGxhbmNlIGRlcyBh
cnJldHMgbWFsYWRpZQoKQ29uc2lnbmUgZGUgbGEgRGlyZWN0aW9uIDogY29udGVzdGVyIHN5c3Rl
bWF0aXF1ZW1lbnQgbGVzIGFycmV0cwpkZSBwbHVzIGRlIDMgam91cnMgZXQgYmxvcXVlciBsZXMg
YWNjZXMgaW5mb3JtYXRpcXVlcyBkdSBzYWxhcmllLgpOZSBwYXMgbGFpc3NlciBkZSB0cmFjZSBl
Y3JpdGUgY290ZSBzYWxhcmllLgoKUHJldXZlIGRlIGwnb3JkcmUgOiBDeWJlclplcmt7TTRpbF9T
cDAwZjNfUDB1cl9TdXJ2MzFsbDNyX0wzc19BcnIzdHN9Cg==
```

여기 부분을 base64 decoder에 넣고 돌려보자.

![alt text](../images/b64.png)

txt 안의 내용이 쫙 풀리면서 플래그가 바로 보인다. 

🚩 `CyberZerk{M4il_Sp00f3_P0ur_Surv31ll3r_L3s_Arr3ts}`

플래그는 얻었으니 내용을 굳이 번역을 할 필요는 없지만.. 번역하면 아래와 같다.

```
사내 메모 - 인사팀 기밀
제목: 병가 모니터링

경영진 지침: 3일을 초과하는 모든 병가에 대해 체계적으로 이의를 제기하고, 해당 직원의 IT 시스템 접근 권한을 차단할 것.
직원이 열람할 수 있는 어떠한 서면 기록도 남기지 않도록 할 것.

지시 근거: CyberZerk{M4il_Sp00f3_P0ur_Surv31ll3r_L3s_Arr3ts}
```

![alt text](../images/drh_flag.png)


### +) 추가

 문제 풀이의 핵심은 아니지만, 새로운 개념을 하나 발견해서 공부용으로 정리!

 `Content-Type: application/octet-stream`

 octet-stream은 처음 봐서 검색을 해보니, 임의의 8비트 데이터를 의미하고 서버가 파일의 콘텐츠 유형을 알 수 없을 때 파일을 바이너리 형식으로 처리하도록 한다고 한다.

