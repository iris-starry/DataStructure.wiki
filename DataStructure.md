# 1. 자료구조와 알고리즘

## 1.1 자료구조

### 1.1.1 자료의 정의
관찰이나 측정을 통해 발생한 값으로 컴퓨터에 입력 및 저장이 가능하여야 하며 처리한 결과는 정보로 활용된다.
<br/>

### 1.1.2 자료구조의 정의
컴퓨터 내부에서 형성된 자료와 자료의 논리적 관계이다. 선언문으로 준비하는 기본 자료구조, 기본 자료구조에서 파생된 파생 자료구조 프로그래밍으로 구현하여야 하는 사용자 정의 자료구조로 분류할 수 있다. 
<br/>

- 자료구조 분류
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky" rowspan="2">기본 자료구조</th>
    <th class="tg-0pky" rowspan="2">파생 자료구조</th>
    <th class="tg-0pky" colspan="2">사용자 정의 자료구조(코드로 구현)</th>
  </tr>
  <tr>
    <th class="tg-0pky">선형</th>
    <th class="tg-0pky">비선형</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">숫자(정수, 실수)문자</td>
    <td class="tg-0pky">문자열, 배열, 구조체, 포인터</td>
    <td class="tg-0pky">연결 리스트, 스택, 큐</td>
    <td class="tg-0pky">트리, 그래프</td>
  </tr>
</tbody>
</table>

[선형구조] 자료가 분기 없이 일렬로 나열된 구조 = 연결리스트, 스택, 큐, 배열, 테이블의 레코드
<br/>

[비선형구조] 분기를 허용하는 구조로 자료가 계층, 그물망 모양을 나타냄 = 트리, 그래프

### 1.1.3 자료에 대한 기본 작업
(1) 초기화(initialization): 자료를 생성할 때 특정 값으로 설정
(2) 소멸(destruction): 자료가 사용했던 기억장소를 다른 목적으로 재사용할 수 있게 점유를 해제함
(3) 조회(retrieval): 자료구조 또는 데이터베이스에서 조건에 맞는 자료원소 또는 튜플을 찾아 가져와서 이를 출력장치에 나타냄
(4) 순회(traversal): 자료구조에서 모든 원소를 한번만 방문하면서 전체 자료를 처리
(5) 삽입(insertion): 자료구조에 새로운 원소 삽입
(6) 삭제(deletion): 자료구조에서 기존의 원소 삭제. 기억장소가 유지된다는 점에서 소멸과 차이가 있음
(7) 탐색(searching): 자료구조에서 목표 원소 또는 탐색 키를 갖고 있는 자료를 찾는 작업
(8) 정렬(sorting): 자료구조에서 자료 원소를 순서대로 나열하는 작업
(9) 합병(merging): 두 개 이상의 자료 집합을 하나로 합치는 작업
<br/>

## 1.2 알고리즘

### 1.2.1 알고리즘 정의
어떤 문제를 해결하기 위하여 입력된 자료를 토대로 원하는 결과를 만들어 내기 위한 규칙의 집합. 여러 단계의 유한 집합으로 구성되는데, 각 단계는 하나 또는 그 이상의 연산이 필요하다.

### 1.2.2 알고리즘 충족 요건
(1) 유한성: 언젠가는 종료되어야 함
(2) 명확성: 각 단계별로 무엇을 하여야 하는지를 구체적으로 표현하여야 함
(3) 입력: 처리를 위하여 0개 이상 필요함
(4) 출력: 1개 이상의 출력을 얻기 위해 알고리즘은 존재함
(5) 효과성: 효과적인 방법으로 결과를 만들어 내야 함

- 유클리드 호제법(최대공약수 구하기)을 통해 살펴 본 충족 요건
<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax" colspan="2">충족 요건</th>
    <th class="tg-0lax">단계</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">명확</td>
    <td class="tg-0lax">입력</td>
    <td class="tg-0lax">(ㄱ) m = 264, n = 72, r = 48 (r ← m % n)</td>
  </tr>
  <tr>
    <td class="tg-0lax">명확</td>
    <td class="tg-0lax">효과</td>
    <td class="tg-0lax">(ㄴ) m = 72, n = 48, r = 24 (n ←n, n←r, r←m % n) </td>
  </tr>
  <tr>
    <td class="tg-0lax">명확</td>
    <td class="tg-0lax">효과</td>
    <td class="tg-0lax">(ㄷ) m = 48, n = 24, r = 0 (m←n, n←r, r←m % n)</td>
  </tr>
  <tr>
    <td class="tg-0lax">명확</td>
    <td class="tg-0lax">유한</td>
    <td class="tg-0lax">(ㄹ) r = 0 이면 반복 종료(최대공약수는 n값)</td>
  </tr>
  <tr>
    <td class="tg-0lax">명확</td>
    <td class="tg-0lax">출력</td>
    <td class="tg-0lax">(ㅁ) 최대공약수 24 출력</td>
  </tr>
</tbody>
</table>

### 1.2.3 알고리즘과 프로그래밍
알고리즘은 프로그램 코딩으로 완성되고 문제해결에 활용된다.

### 1.2.4 알고리즘 분석 기준
(1) 작업 시간: 수행 시간. 시간복잡도로 정량적 평가
(2) 기억장소 사용량: 주기억장치 사용량. 공간복잡도로 정량적 평가
(3) 단순성: 수행 과정의 단순성. 정상적 평가

[시간복잡도] 데이터 수 증가에 따라 수행 시간을 가늠할 수 있는 O 표기법
<br/>

[공간복잡도] 데이터 수에 따라 주기억장치 사용량을 가늠할 수 있는 O 표기법
예를 들어, 공간복잡도가 O(n), 데이터 타임은 4byte 정수일 때, 데이터 수가 100개면 주기억장치는 400byte, 1,000개면 4,000byte가 필요함


https://github.com/iris-starry/DataStructure/blob/master/DataStructure/PrimeNumber.c/🧾-WEEK-1-팀-회고록

[[COS PRO 2급-Python] 학생의 등수 구하기](https://github.com/iris-starry/DataStructure/blob/master/DataStructure/PrimeNumber.c)
