# 5강. 메서드(Method)

> **학습 목표**: 매개변수와 반환값을 이해하고 배열을 받는 메서드를 직접 구현한다.

## 1. 메서드란?

특정 작업을 수행하는 코드를 묶어 재사용할 수 있도록 이름을 붙인 것이다.

```java
public class Main {
    public static void main(String[] args) {
        int result = add(10, 20);
        System.out.println(result); // 30
    }

    public static int add(int a, int b) {
        return a + b;
    }
}
```

## 2. 메서드 선언 읽기

```java
public static int add(int a, int b) {
    return a + b;
}
```

| 문법 | 역할 |
|---|---|
| `public` | 접근 제어자 |
| `static` | 클래스에 속하는 메서드. 객체 없이 호출 가능 |
| `int` | 반환 타입 |
| `add` | 메서드 이름 |
| `int a, int b` | 매개변수(parameters) |
| `return` | 반환값을 돌려주고 메서드 종료 |

- `add(10, 20)`에서 `10`, `20`은 인수(arguments)다.
- 반환값이 없으면 `void`를 선언한다.

```java
public static void hello() {
    System.out.println("안녕하세요");
}
```

## 3. 자주 헷갈리는 부분: return과 출력

```java
public static int square(int x) {
    return x * x;
}
```

이 메서드는 **값을 반환**하지만 스스로 콘솔에 출력하지는 않는다.

```java
int result = square(4);
System.out.println(result); // 16
```

## 4. 정수 인수 전달과 지역변수

```java
public static int calculate(int a, int b) {
    a = a + 10;
    return a * b;
}

// main 내부
int x = 5;
int y = 3;
int result = calculate(x, y);
System.out.println(result); // 45
System.out.println(x);      // 5
```

매개변수 `a`는 `x`의 값을 전달받은 **별개의 변수**다. Java 메서드는 값 전달을 사용한다(6강 참고).

## 실습 및 최종 정답: 배열 합계 메서드

**문제**: 정수 배열을 받아 요소들의 합을 반환하는 `sumArray` 메서드를 작성한다.

```java
public class Main {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};
        System.out.println(sumArray(numbers)); // 150
    }

    public static int sumArray(int[] numbers) {
        int sum = 0;
        for (int i = 0; i < numbers.length; i++) {
            sum += numbers[i];
        }
        return sum;
    }
}
```

### 코드 리뷰

- 합계를 0으로 초기화한다.
- `i < numbers.length`를 사용하여 범위를 넘지 않는다.
- 합계 결과를 `return`으로 돌려준다.
- 빈 배열을 전달하면 0을 반환한다.
- `null`을 전달하면 `numbers.length`에서 `NullPointerException`이 발생하므로 실제 서비스에서는 입력 계약과 예외 처리 정책을 정해야 한다.

**핵심 정리**

- 입력은 매개변수로, 계산 결과는 `return`으로 다룬다.
- 메서드에서 사용하는 변수와 호출하는 쪽 변수는 구분한다.
- 객체의 상태를 다루는 인스턴스 메서드는 7강에서 배운다.

**다음 강의**: [6강 — 기본형·참조형·값 전달](../06-references/README.md)
