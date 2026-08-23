# 4강. 배열(Array)

> **학습 목표**: 배열을 선언·생성하고 인덱스와 반복문으로 요소에 접근한다.

## 1. 배열이 필요한 이유

학생 점수를 각각 변수로 만드는 대신 하나의 배열로 묶을 수 있다.

```java
int[] scores = {80, 90, 75, 85, 95};
```

같은 타입의 요소를 저장하며, 배열의 **길이는 생성 후 바꿀 수 없다**.

## 2. 인덱스와 length

```java
int[] scores = {80, 90, 75, 85, 95};
System.out.println(scores[0]);     // 80
System.out.println(scores[2]);     // 75
System.out.println(scores.length); // 5
```

- 인덱스는 `0`부터 `length - 1`까지 유효하다.
- `scores[5]`는 범위를 벗어나 `ArrayIndexOutOfBoundsException`이 발생한다.
- 배열의 길이는 `length` **필드**다. 문자열의 길이는 `length()` **메서드**다.

## 3. 배열 생성 방법

```java
int[] a = {10, 20, 30};

int[] b = new int[3];
b[0] = 10;
b[1] = 20;
b[2] = 30;
```

`new int[3]`으로 만든 배열의 각 요소는 처음에 `0`으로 초기화된다.

## 4. 배열 순회

인덱스를 사용하는 일반 for문:

```java
int[] scores = {80, 90, 75};
for (int i = 0; i < scores.length; i++) {
    System.out.println(scores[i]);
}
```

모든 요소를 순서대로 읽는 향상된 for문:

```java
for (int score : scores) {
    System.out.println(score);
}
```

원소의 위치(index)가 필요할 때는 일반 for문이 유용하다.

## 5. 배열은 참조형이다

```java
int[] a = {10, 20};
int[] b = a;
b[0] = 100;
System.out.println(a[0]); // 100
```

두 변수가 같은 배열 객체를 가리킨다. **참조값 복사** 개념은 6강에서 자세히 정리한다.

## 실습 및 정답

**문제**

```java
int[] numbers = {10, 20, 30, 40, 50};
numbers[1] = 100;
System.out.println(numbers[1]);
System.out.println(numbers.length);
```

**정답**

```text
100
5
```

두 번째 요소의 값만 변경됐으며 배열의 길이는 그대로다.

**다음 강의**: [5강 — 메서드](../05-methods/README.md)
