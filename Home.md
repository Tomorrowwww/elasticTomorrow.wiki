## 프로젝트명
Elasticsearch

## 분야 및 한줄 정의
아파치 루신(Apache Lucene)’을 기반으로 만든 분산 검색엔진

## 언어
Java

## 시나리오
### document mapping

     curl -XPOST http://localhost:9200/test/users/_mapping?pretty

### mapping 정보 수정

     curl -XPUT http://localhost:9200/test1/type1/_mapping -d 

### 들어오는 데이터에 따라 date type을 자동으로 맵핑 설정

     curl -XPUT http://localhost:9200/test1/type1/_mapping -d

 엘라스틱서치는 structure search 기능을 제공한다.
그 중에서도 multiword queries 활용하여 페이스북, 인스타그램 등에서 검색기능을 사용할 때 복수의 태그를 사용할 수 있게 활용 가능

## 총 라인수, 폴더

![](https://user-images.githubusercontent.com/19635992/29596170-f4612e6e-87f6-11e7-8808-0bce5689d3b2.png)

![](https://user-images.githubusercontent.com/19635992/29596290-6f73a2b2-87f7-11e7-95f5-41a8fb4e59a0.png)