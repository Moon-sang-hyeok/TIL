# 3강. 반복문: for, while, break, continue

> **학습 목표**: 반복문을 읽고 실행 순서를 추적하며, 조건을 조합한 반복 작업을 구현한다.

## 1. for문

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
// 1부터 5까지 각각 한 줄씩 출력
```

`for (초기식; 조건식; 증감식)`의 순서:

1. 초기식 `int i = 1`을 한 번 실행한다.
2. 조건식 `i <= 5`를 검사한다.
3. 참이면 본문을 실행한다.
4. 증감식 `i++`를 실행하고 다시 2번으로 돌아간다.

Python과 비교:

```python
for i in range(1, 6):
    print(i)
```

## 2. while문

```java
int i = 1;
while (i <= 5) {
    System.out.println(i);
    i++;
}
```

조건이 참인 동안 반복한다. 증감식이 없거나 종료 조건이 변하지 않으면 무한 반복에 주의해야 한다.

## 3. 누적 합계

```java
int sum = 0;
for (int i = 1; i <= 5; i++) {
    sum += i;
}
System.out.println(sum); // 15
```

`sum += i`는 `sum = sum + i`와 같다.

## 4. break와 continue

```java
for (int i = 1; i <= 6; i++) {
    if (i == 3) {
        continue;
    }
    if (i == 5) {
        break;
    }
    System.out.print(i + " ");
}
// 1 2 4 
```

- `continue`: 현재 반복의 남은 코드를 건너뛰고 다음 반복 단계로 진행한다.
- `break`: 반복문 전체를 즉시 종료한다.
- `print()`는 줄바꿈하지 않고, `println()`은 출력 후 줄바꿈한다.

## 실습 및 정답: 1~100 중 3과 5의 공배수 합

**문제**: `for`, `if`, `%`를 사용해 1부터 100까지의 수 중 **3의 배수이면서 5의 배수**인 수의 합계를 출력하자.

**처음 작성한 코드의 핵심 오류**

```java
// 의도와 다름: 3의 배수 '또는' 5의 배수
if (i % 3 == 0 || i % 5 == 0) {
    sum += i;
}
```

수정 과정에서 Python식 `and`를 사용하기도 했다. Java에서는 논리 AND를 `&&`로 쓴다.

**최종 정답**

```java
public class Main {
    public static void main(String[] args) {
        int sum = 0;

        for (int i = 1; i <= 100; i++) {
            if (i % 3 == 0 && i % 5 == 0) {
                sum += i;
            }
        }

        System.out.println(sum); // 315
    }
}
```

공배수는 `15, 30, 45, 60, 75, 90`이므로 합은 `315`다.

**핵심 정리**

- 반복 횟수가 명확하면 `for`문이 편리하다.
- `continue`는 현재 반복 건너뛰기, `break`는 반복 종료다.
- `&&`와 `||`는 결과를 바꾸는 중요한 조건 차이다.

**다음 강의**: [4강 — 배열](../04-arrays/README.md)
