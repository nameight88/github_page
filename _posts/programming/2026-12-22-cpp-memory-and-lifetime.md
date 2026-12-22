---
layout: single
title: "C++ 메모리와 객체의 수명: new/delete에서 unique_ptr까지"
excerpt: "스택과 힙에서 객체가 언제 사라지는지, 왜 delete 대신 unique_ptr을 쓰는지 예제와 실행 결과로 정리했다."
date: 2026-12-22
categories:
  - cpp
  - programming
tags:
  - cpp
  - memory
  - raii
  - unique_ptr
read_time: true
sidebar:
  nav: "study-categories"
toc: true
toc_sticky: true
---

**한 줄 요약:** 스택의 객체는 블록이 끝나면 자동으로 사라지고, `new`로 힙에 만든 객체는 `delete`로 직접 없애야 한다. 직접 하면 빠뜨리기 쉬우니, 현대 C++에서는 힙 객체를 `std::unique_ptr`에 맡겨 소멸자가 정리하게 한다(RAII).
{: .notice--info}

예제는 모두 C++20 기준이다.

## 1. 수명과 범위(스코프)

모든 객체에는 **수명**(만들어진 때부터 사라질 때까지)이 있다. 함수 안에서 만든 객체는 자기가 속한 중괄호 `{ }`(범위, 스코프)가 끝날 때 사라진다.

```cpp
void f() {
    Monster slime("슬라임");     // 여기서 생성자 호출
    {
        Monster bat("박쥐");      // 안쪽 블록
    }                               // ← bat 소멸
}                                   // ← slime 소멸
```

| 저장 영역 | 만드는 법 | 언제 사라지나 |
|:--|:--|:--|
| 스택 | 함수 안에서 평범하게 선언 `Monster m(...)` | 블록이 끝날 때 **자동** |
| 힙 | `new Monster(...)` | `delete`할 때 (**직접**) |
| 전역·static | 함수 밖 또는 `static` | 프로그램이 끝날 때 |

## 2. 힙과 new / delete

스택 객체는 함수가 끝나면 사라진다. 그래서 함수보다 오래 살아야 하거나, 크기를 실행 중에 정해야 하는 데이터는 **힙**에 만든다.

```cpp
Monster* p = new Monster("고블린");   // 힙에 객체 생성, p에는 그 주소
p->name;                              // 포인터로 멤버 사용
delete p;                             // 직접 해제 (소멸자 호출 + 메모리 반납)

int* arr = new int[100];              // 배열은 new[]
delete[] arr;                         // 그러면 반드시 delete[] (짝을 맞춰야 함)
```

직접 관리하면 세 가지 실수가 생긴다.

| 실수 | 무슨 일이 생기나 |
|:--|:--|
| `delete`를 잊음 | **메모리 누수**: 주인 없는 메모리가 프로그램이 끝날 때까지 남음 |
| 같은 것을 두 번 `delete` | 프로그램이 죽거나 이상하게 동작 (정의되지 않은 동작) |
| 지운 뒤에도 포인터를 씀 | **댕글링 포인터**: 이미 반납한 메모리를 읽고 씀 |

아래 그림에서 세 경우를 바꿔 가며 "다음"을 눌러 보면 차이가 보인다.

<iframe src="{{ '/assets/diagrams/cpp-heap-lifetime.html' | relative_url }}" title="힙 객체는 누가 없애나: delete와 unique_ptr" style="width:100%;height:350px;border:1px solid #d0d7de;border-radius:8px" loading="lazy"></iframe>

## 3. RAII와 unique_ptr: 소멸자에게 맡기기

소멸자는 객체가 사라질 때 자동으로 불린다. 그러니 "힙 메모리의 주소를 들고 있다가 소멸자에서 `delete`하는 객체"를 스택에 두면, 함수가 끝날 때 힙 메모리도 함께 정리된다. 이렇게 **자원을 객체에 맡기고 소멸자가 정리하게 하는 방식**을 **RAII**(Resource Acquisition Is Initialization)라고 한다. 이름은 어렵지만 뜻은 "자원은 객체가 책임진다"이다.

표준 라이브러리가 이런 객체를 이미 제공한다. 힙 객체 하나를 혼자 소유할 때는 `std::unique_ptr`이다.

```cpp
#include <memory>

auto p = std::make_unique<Monster>("오크");   // 힙에 만들고 unique_ptr이 소유
p->name;                                       // 포인터처럼 사용
// delete 필요 없음: p가 사라질 때 자동으로 delete
```

`unique_ptr`은 **복사할 수 없다.** 소유자가 둘이 되면 두 번 `delete`하게 되기 때문이다. 대신 `auto q = std::move(p);`처럼 소유권을 다른 변수로 넘길 수는 있다.

여러 곳이 함께 소유해야 하면 `std::shared_ptr`을 쓴다. 몇 곳이 소유 중인지 세다가, 마지막 소유자가 사라질 때 해제한다.

```cpp
auto a = std::make_shared<int>(5);
auto b = a;                 // 복사 가능. 이제 소유자 2명
a.use_count();              // 2
```

**정리하면** `new`/`delete`를 직접 쓸 일은 거의 없다. 배열은 `std::vector`, 문자열은 `std::string`, 객체 하나는 `std::make_unique`를 쓴다.
{: .notice--success}

## 4. 예외가 나도 정리된다

**예외**는 더 이상 정상적으로 진행할 수 없는 문제를 알리는 방법이다. `throw`로 던지고, `try` 블록에 딸린 `catch`가 받는다.

```cpp
try {
    throw std::runtime_error("파일을 열 수 없음");   // 여기서 즉시 빠져나감
} catch (const std::exception& e) {
    std::cout << e.what();                               // "파일을 열 수 없음"
}
```

던져진 예외를 `catch`가 받으면, 그 사이에 빠져나온 함수들의 **스택 객체는 모두 소멸자가 불린다.** 그래서 `unique_ptr` 같은 RAII 객체를 쓰면 예외가 나도 자원이 새지 않는다. 반대로 `new`와 `delete` 사이에서 예외가 나면 `delete` 줄이 실행되지 않아 누수가 생긴다.

## 5. 전체 예제

```cpp
// memory.cpp  —  g++ -std=c++20 -Wall -Wextra memory.cpp -o memory && ./memory
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>

struct Monster {
    std::string name;
    explicit Monster(std::string n) : name(n) { std::cout << "  + " << name << " 생성\n"; }
    ~Monster() { std::cout << "  - " << name << " 소멸\n"; }
};

void stackDemo() {
    Monster slime("스택 슬라임");          // 스택: 함수가 끝나면 자동으로 사라짐
    std::cout << "  stackDemo 끝\n";
}

void rawHeapDemo() {
    Monster* p = new Monster("힙 고블린");   // 힙: new로 만들면 직접 delete해야 사라짐
    delete p;                                // 빼먹으면 누수, 두 번 하면 정의되지 않은 동작
}

void smartHeapDemo() {
    auto p = std::make_unique<Monster>("unique 오크");  // 소유권은 unique_ptr이 가짐
    std::cout << "  " << p->name << " 사용 중\n";       // 포인터처럼 -> 로 사용
}                                                       // unique_ptr이 사라지며 자동 delete

void exceptionDemo() {
    auto p = std::make_unique<Monster>("예외 드래곤");
    throw std::runtime_error("전투 중 오류!");          // 예외가 나도
}                                                       // unique_ptr의 소멸자가 불려 정리됨

int main() {
    std::cout << "[1] 스택 객체\n";            stackDemo();
    std::cout << "[2] new / delete\n";        rawHeapDemo();
    std::cout << "[3] unique_ptr (RAII)\n";   smartHeapDemo();
    std::cout << "[4] 예외가 나도 정리됨\n";
    try {
        exceptionDemo();
    } catch (const std::exception& e) {
        std::cout << "  잡은 예외: " << e.what() << '\n';
    }
}
```

실행 결과

```text
[1] 스택 객체
  + 스택 슬라임 생성
  stackDemo 끝
  - 스택 슬라임 소멸
[2] new / delete
  + 힙 고블린 생성
  - 힙 고블린 소멸
[3] unique_ptr (RAII)
  + unique 오크 생성
  unique 오크 사용 중
  - unique 오크 소멸
[4] 예외가 나도 정리됨
  + 예외 드래곤 생성
  - 예외 드래곤 소멸
  잡은 예외: 전투 중 오류!
```

[4]에서 `catch`의 출력보다 **드래곤 소멸이 먼저** 찍혔다. 예외가 함수를 빠져나가면서 스택에 있던 `unique_ptr`의 소멸자가 먼저 불렸기 때문이다.

## 핵심 정리

1. 스택 객체는 블록 끝에서 자동으로 소멸하고, `new`로 만든 힙 객체는 `delete`로 직접 없애야 한다.
2. 직접 관리하면 누수, 이중 해제, 댕글링 포인터가 생기기 쉽다.
3. RAII는 자원을 객체에 맡기고 소멸자가 정리하게 하는 방식이다. `std::make_unique`, `std::vector`, `std::string`이 모두 그렇다.
4. `unique_ptr`은 혼자 소유하고(복사 불가, 이동 가능), `shared_ptr`은 함께 소유한다.
