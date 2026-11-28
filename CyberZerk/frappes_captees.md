# [For] Frappes Captées
![alt text](../images/frappe.png)

USB pcap 파일을 분석하는 문제다. 패킷 파일 분석 문제를 꽤 봤지만 USB 패킷은 처음인 듯하다. 

문제 번역은 아래와 같다.

```
문제 설명
PC에 연결된 키보드의 USB 캡처 데이터입니다. 입력된 내용을 복원하세요.

힌트 1
USB 키보드 = 8바이트(octet) 크기의 HID 리포트.

힌트 2
0번 바이트 = 보조 키(Shift 등), 2번 바이트 = 키코드(keycode).
```

처음에는 키보드랑 USB랑 무슨 관련이 있지..? 했는데 생각해보니 유선 키보드는 USB 포트로 연결을 한다. 즉, 이 문제는 컴터랑 연결되어 있는 키보드로 어떤 입력을 넣었는지가 담긴 파일을 분석하는 것이라고 보면 된다. 뭔가 키로거의 느낌이 난다.

키보드-USB 패킷의 관계성도 알았고, 그렇다면 **HID 리포트**가 뭘까.. ? HID는 아는데 여기에 리포트가 붙으면 **현재 어떤 키가 눌려있는지를 담은 보고 메세지?** 라고 보면 된다고 한다. 

보통 감이 안 올 때는 비슷한 주제의 ctf 문제 라업을 찾아보는데, 이런 USB 패킷 관련 문제들은 모두 **leftover capture data**에 주목하는 패턴을 발견할 수 있었다.

![alt text](../images/leftover.png)

이 문제로 살펴보면 위 부분에 해당한다. 

Leftover capture data를 통해 어떤 데이터가 전송되고 있는지를 확인할 수 있다고 한다. 그러니까 이 키보드를 통해서 어떤 입력이 전달되고 있는지를 확인할 수 있는 핵심 키다. 

(+ 왜 >>leftover<<라는 명칭을 쓸까..?
-> wireshark에서 세부적으로 더 해석하지 않은 데이터라서 그렇다고 한다. 이 프로그램에서 우선적으로 다루는 건 데이터 길이, 송수신 관련 등의 정보!) 


관련 정보를 모아보니 예상이 가는 풀이 흐름은 **키보드로 어떤 입력이 들어왔는지 모으면 플래그 조각 완성**이 가장 가능성이 높다고 본다. 

패킷별 Leftover capture data만 모아서 볼 수는 없는지 찾아봤는데, csv 파일로 추출하면 된다고 한다.

![alt text](../images/csv.png)

Apply as a Column -> File -> export packet dissections -> as csv를 기억하자~

안에 있는 데이터를 변환을 해줘야 하는데, 파이썬 스크립트로 자동화할 수 있겠지만 이 부분은 AI의 도움을 받았다. 

![alt text](../images/hidd.png)
![alt text](../images/hidgal.png)

🚩 `CyberZerk{usb_h1d_k3yb0ard_r3p0rt_8_0ct3ts}`


![alt text](../images/fr_correct.png)





