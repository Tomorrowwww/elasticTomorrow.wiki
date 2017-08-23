## 1
![image](https://user-images.githubusercontent.com/19636045/29606028-e6cbeaa6-8827-11e7-82f6-91f0a2312150.png)

Lucene 클래스가 더이상 필요하지 않아 지움.

## 2
![image](https://user-images.githubusercontent.com/31160822/29605611-7bbcd1cc-8826-11e7-93e8-224303ed0e06.png)
위 사람은 JAVA_TOOL_OPTIONS, JAVA_OPTS, ES_PATH_CONF의 설치 여부를 확인하지 않았을 경우 발생하는 오류를
안전한 변수를 사용함으로써 예방했다.
## 3
![](https://user-images.githubusercontent.com/19635992/29605930-9904aa42-8827-11e7-983f-aa61a405819c.png)

토큰을 구분지을 때 매칭되는 쿼리만 구분되어질 수 있도록 문서를 수정했다.
john-smith_123에서 smith만 매칭되서 하이라이트 되어야 하는데 그렇지 않고 저 문장 전체가 하이라이트된다는 의미로 오해될 수 있기 때문에 명확하게 의미를 표현할 수 있게 수정했다.