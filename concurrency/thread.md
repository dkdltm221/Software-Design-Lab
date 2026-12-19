# 1. Thread

2026-12-19

## Thread와 Process

먼저 Thread와 Process의 개념부터 잡고 가려고 한다. Thread는 CPU가 명령어를 실행하는 하나의 흐름이고, Process는 실행 중인 프로그램과 이에 필요한 메모리 및 자원을 관리하는 단위이다. Processor는 명령어를 실제로 실행하는 CPU 하드웨어를 의미함.

그렇다면 Thread와 Process의 차이점은 무엇일까?

1. 하나의 Process 안에는 여러 Thread가 존재할 수 있다.
2. 일반적인 OS에서 Process는 독립적인 가상 주소 공간을 가지며, OS의 권한 및 메모리 보호를 통해 다른 Process의 메모리와 격리된다.
3. 같은 Process에 속한 Thread는 코드, 전역 변수, 정적 변수, Heap 등의 주소 공간을 공유한다.
4. 각 Thread는 독립적인 Stack과 실행 Context를 가진다. 이는 기존에 FreeRTOS에서 Task를 다루며 학습했던 내용과 연결된다. 함수의 일반적인 지역 변수는 각 Thread의 Stack 또는 CPU Register 등에 저장된다.

개인적으로 같은 Process 안의 Thread들이 메모리를 공유한다는 부분이 Critical Section에 대한 고민으로 이어질 것 같다. 여러 Thread가 동일한 데이터를 변경하면 실행 순서에 따라 결과가 달라질 수 있고, 이를 해결하기 위해 Mutex 등의 동기화가 필요하다고 함.

### Thread와 Task의 관계

기존에 FreeRTOS와 STM32를 공부하면서 각 Task의 실행 상태를 TCB로 관리하고 Register 값을 저장 및 복원하는 과정을 배웠음. 그렇다면 Thread와 Task의 의미가 같은지, CPU와 TCB에는 Thread가 어떻게 대응하는지 의문이 들었다. 각 Task의 지역 변수와 저장된 Context가 .bss에 위치하는지도 궁금했음.

찾아본 결과 RTOS에서의 Task와 일반 OS에서의 Thread는 Scheduler가 관리하는 각각의 독립적인 실행 흐름이라고 보면 될 것 같다. OS에 따라 용어의 범위는 달라질 수 있음.

| 구성 요소 | 역할 |
| --- | --- |
| CPU | 현재 선택된 실행 흐름의 명령어를 수행한다. |
| Task / Thread | 독립적으로 실행되고 중단되었다가 재개될 수 있는 실행 흐름이다. |
| TCB (Task Control Block) | 각 Task의 상태, 우선순위, Stack Pointer 등 실행에 필요한 정보를 관리하는 자료구조이다. |
| Stack | 각 실행 흐름의 함수 호출 정보, 지역 변수, 저장된 Context 등을 보관한다. |
| Register | CPU가 현재 실행에 사용하는 PC, SP, 범용 Register 등의 하드웨어 저장 공간이다. |

싱글 코어 RTOS에서 TCB와 CPU의 관계를 나타내면 다음과 같다.

```text
              CPU (PC, SP, Registers)
                        ↕ Context Switching
RAM
├── Task A
│   ├── TCB A
│   └── Stack A
└── Task B
    ├── TCB B
    └── Stack B
```

Task A를 실행하다가 Task B로 넘어갈 때 기존 CPU Register 값을 저장하고, Scheduler가 Task B를 선택하면 해당 Task의 Context를 CPU Register에 다시 복원한다. Context를 TCB에 저장하거나 Task Stack에 저장하고 TCB에 Stack Pointer를 두는 방식은 RTOS와 CPU 구현에 따라 다름.

PC(Program Counter)와 SP(Stack Pointer)는 주소 값을 가지며, 범용 Register는 주소 또는 연산에 필요한 데이터 값을 가질 수 있다.

.bss에 대한 부분도 정리해보면 일반적으로 RAM에 존재하고, 초기값이 없거나 0으로 초기화되는 전역 변수 및 정적 변수가 들어가는 공간임. 정적으로 할당한 TCB와 Task Stack이 여기에 위치할 수 있고, 동적으로 할당한 경우에는 RTOS가 관리하는 Heap 등에 위치할 수 있다.

결과적으로 TCB 하나가 Task 하나에 대응하고, 각 Task가 가지고 있는 실행 상태가 여러 Register 값으로 이루어진 Context라고 이해하면 될 것 같다. CPU는 이를 복원하여 중단된 부분부터 다시 업무를 실행함.

### 일반 OS와 RTOS의 커널 접근 방식

RTOS에서는 응용 프로그램에서 커널 API를 직접 호출하는 것으로 배웠는데, 일반 OS에서는 커널에 접근하기 위해 별도의 요청 과정이 필요한 것인지 궁금했음.

찾아보니 일반 OS에서는 응용 프로그램이 User Mode에서 실행되다가 커널 기능이 필요한 경우 System Call을 통해 Kernel Mode로 전환된다. 커널에서 요청 및 접근 권한을 확인한 뒤 업무를 처리하고 결과를 반환하는 방식임.

메모리 보호 없이 구성한 RTOS에서는 Task와 커널이 같은 주소 공간 및 권한에서 동작할 수 있기 때문에 직접 커널 API를 호출하는 모습으로 볼 수 있었음. MPU 등을 사용하는 경우 RTOS에서도 Task별 실행 권한을 구분할 수 있다고 한다.

작은 단위에서 실행 흐름만 놓고 보면 둘 다 Context Switching으로 실행 상태를 저장하고 복원함. 여기서 System Call을 통한 권한 전환과 Context Switching을 구분해서 생각해야 할 것 같다.

## Single Thread Model과 Multi Thread Model

하나의 Thread로 실행되는 프로그램을 싱글스레드 프로그램이라고 한다. 그리고 싱글스레드로 동작하도록 프로그램을 설계하고 구현하는 것을 Single Thread Model이라고 함.

기본으로 존재하는 Thread가 Main Thread이다. Main Thread가 실행되는 동안 같은 Process 안에 다른 Thread를 생성할 수 있고, 생성한 Thread에서도 새로운 Thread를 생성할 수 있음.

이렇게 여러 개의 Thread가 독립적으로 여러 업무를 처리하는 것을 Multi Thread Model 혹은 Multithreading이라 함.

```cpp
#include <cstdio>
#include <thread>

void Thread3Proc()
{
    std::puts("Thread 3 running");
}

void Thread2Proc()
{
    std::puts("Thread 2 running");
    std::thread t3(Thread3Proc);
    t3.join();
}

int main()
{
    std::thread t2(Thread2Proc);
    std::puts("Main Thread running");
    t2.join();
}
```

Main Thread가 Thread 2를 생성하고, Thread 2가 Thread 3을 생성한다. Thread 2는 Thread 3의 종료를 기다리고 Main Thread는 Thread 2의 종료를 기다린다.

기존에 FreeRTOS에서 Task를 생성할 때 공부했던 코드를 다시 보면 다음과 같음.

```c
xTaskCreate(Task1,
            "Task1",
            256,
            NULL,
            TASK_1_PRIO,
            &xHandle1);
```

위 코드를 비교해보면 FreeRTOS에서는 Stack 크기와 Handle 등을 직접 지정하는데 C++에서는 `t2`라는 객체로 관리한다. 이때 Thread에 필요한 메모리는 어떻게 할당되는지 궁금했음.

이를 찾아보니 Thread를 생성할 때에도 Stack과 Context가 필요하며, 위의 C++ 코드에서는 기본 Stack 크기 등이 사용되고 생성한 Thread를 객체로 관리하는 것이었음.

FreeRTOS의 `xTaskCreate()`에서는 Task의 진입 함수, 이름, Stack 깊이, 인자, 우선순위, Handle 저장 위치를 인자로 전달함. 기본 FreeRTOS에서는 Stack 깊이의 단위가 word인데, 사용하는 Port에 따라 사양을 확인할 필요가 있다.

### 호출 Stack과 Context Switching

STM32를 공부할 때 함수 호출 과정에서 필요한 Register 값을 보존하고, 호출된 함수가 종료되면 원래 실행 위치로 돌아가는 과정을 학습했다.

Thread도 독립적인 호출 Stack을 가지며, 함수 호출에 필요한 복귀 주소나 지역 변수 등을 관리한다. 같은 함수에 같은 인자를 전달하더라도 Thread마다 실행 속도나 중단된 시점에 따라 실행 위치와 Stack 상태가 다를 수 있다.

그러면 Task의 TCB에 저장된 SP가 중단된 실행 지점으로 돌아가는 역할을 하는 것인지 궁금했다.

이에 대해서 더 찾아보니 Task가 수행하던 함수를 이어서 실행할 때 SP를 포함한 Register 값과 실행 위치를 복원해야 함. Task가 중단될 때 RTOS가 Stack Pointer 값을 TCB 등에 저장하는 것도 이러한 이유라고 이해했다.

일반적인 함수 호출에서는 복귀 주소와 필요한 Register를 보존한다. Context Switching은 Scheduler가 실행할 Thread나 Task를 바꿀 때 기존 실행 Context를 저장하고 다음 실행 Context를 복원하는 과정임.

### Thread의 실행 순서와 Join

Thread의 실행 순서를 이해하는 데 흥미로웠던 예시가 있었다. 아래 코드에서 Main Thread는 2번 업무를 하고 Thread 2는 5번 업무를 수행함.

```cpp
#include <cstdio>
#include <thread>

void Thread2Proc(int value)
{
    std::printf("5. Thread 2 working: %d\n", value);
    std::puts("6. Thread 2 finished");
}

int main()
{
    std::thread t2(Thread2Proc, 123);

    std::puts("2. Main Thread working");

    std::puts("3. Main Thread calls join");
    t2.join();

    std::puts("4. Main Thread finished");
    return 0;
}
```

2번 업무와 5번 업무의 실행 순서가 매번 달라질 수 있다는 것이 흥미로웠음. 절차적으로 작성한 코드인데 순서가 달라지는 이유가 컴파일러 때문인지 의문이 들었다. 또한 3번에서 Thread 2의 종료를 기다린 뒤 어떻게 4번으로 넘어가는지도 궁금했음.

찾아보니 2번과 5번 중 무엇이 먼저 실행되는지는 OS Scheduler의 CPU 할당, 우선순위, Thread의 상태 등에 의해 결정됨. 각 Thread의 업무는 자기 자신의 제어 흐름에 따라 실행되고, Thread 사이에서 특정 실행 순서를 보장하려면 동기화가 필요하다.

실제로 예제에서도 Main Thread는 2 → 3 → 4, Thread 2는 5 → 6 순서로 진행함. 4번은 `join()`이 반환된 뒤 실행되기 때문에 6번 이후에 출력된다.

3번의 `t2.join()`은 Thread 2가 종료될 때까지 Main Thread를 대기시키는 기능임. Thread 2가 이미 종료되었다면 Main Thread는 바로 4번을 진행하고 아직 실행 중이라면 종료될 때까지 기다린 뒤 4번을 실행한다.

```text
Main Thread                 Thread 2
    │
    ├── Thread 생성 ─────────────┐
    │                            │
    ├── 2번 업무                 ├── 5번 업무
    │                            │
    ├── 3번 Join 대기            └── 6번 종료
    │                 ◀──────────┘
    └── 4번 종료
```

### Thread와 Task의 Scheduling

기존에는 RTOS에서 한 Task가 Sleep이나 Delay를 호출하면 다른 Task가 업무를 수행하는 것으로 이해했다. 그런데 위의 멀티스레드 예제는 별도의 설정 없이 여러 Thread가 동작함. 그렇다면 OS에서 자동으로 선점이 일어나는 것인지, Main Thread와 다른 Thread의 실행 순서는 어떻게 결정되는지 궁금했음.

찾아보니 일반적인 OS에서는 프로그램에서 별도로 이를 설정하지 않아도 Scheduler가 Preemptive Scheduling을 통해 실행 중인 Thread를 중단시키고 다른 Thread에 CPU를 할당할 수 있었음.

- 싱글 코어에서는 CPU 실행 시간을 나누어 여러 Thread가 번갈아 실행된다(Concurrency).
- 멀티 코어에서는 여러 Thread가 실제로 동시에 실행될 수 있다(Parallelism).
- Main Thread, Thread 2, Thread 3의 실행 순서는 각 Thread의 생성 시점과 Scheduler의 결정에 따라 달라질 수 있다.

```text
싱글 코어의 가능한 실행 순서
CPU    | Main | Thread 2 | Main | Thread 3 | Thread 2 |

멀티 코어의 가능한 실행 형태
Core 0 | Main Thread ──────────|
Core 1 | Thread 2    ──────────|
```

일반 OS에서는 Scheduler가 CPU 할당을 관리한다고 이해했는데, RTOS에서는 개발자가 CPU 할당과 실행 순서까지 직접 설계해야 하는 것인지 의문이 들었다. 이런 차이로 인해 실시간성을 더 확보할 수 있는 것이 아닐까 생각했음.

더 찾아보니 RTOS에서도 Scheduler가 CPU 할당을 관리하고 있었음. 개발자는 Task를 설계할 때 우선순위, 실행 주기, 실행 시간, 응답 시간 등을 고려하고 Scheduler가 이를 바탕으로 실행할 Task를 결정한다.

FreeRTOS에서는 기본적으로 고정 우선순위 기반의 Preemptive Scheduling을 사용하고, 동일한 우선순위를 가진 Task는 Time Slicing으로 CPU 사용 시간을 나눌 수 있다고 함. 즉 Task에서 Sleep이나 Delay를 사용하지 않아도 선점이 발생할 수 있다. 높은 우선순위의 Task가 계속 CPU를 사용하면 낮은 우선순위의 Task가 실행되지 못할 수 있으며, Cooperative Scheduling이나 Time Slicing 설정에 따라서도 동작이 달라짐.

기존에 내가 생각한 실시간성은 Task의 우선순위 등을 설계 단계에서 고려한다는 부분과 관련이 있었던 것 같다. 결국 중요한 것은 요구되는 시간 안에 업무가 수행될 수 있도록 응답 시간을 예측하는 것임.

Thread 및 Task 사이의 동기화에는 다음과 같은 방법이 있다.

- Join — 대상 Thread의 종료를 기다린다.
- Mutex — 공유 자원의 상호 배제를 보장한다.
- Semaphore — 사용 가능한 자원의 수를 관리하거나 다른 실행 흐름에 신호를 전달한다.

## 멀티스레드 프로그래밍은 언제 해야 하는가

멀티스레드 프로그래밍의 성능은 작업의 종류, CPU의 코어 수, 동기화 및 Context Switching에 드는 비용에 따라 달라짐. 실수로 공유 자원 관리를 잘못하면 심각한 오류를 일으킬 수도 있으니 이를 사용하는 이유가 명확해야 할 것 같다.

대표적인 기준은 다음과 같다.

1. 오래 걸리는 일 하나와 빨리 끝나는 일 여럿을 같이 해야 할 때
2. 어떤 긴 처리를 진행하는 동안 다른 짧은 일을 처리해야 할 때
3. 기기에 있는 CPU 코어를 활용해야 할 때

### 1. 오래 걸리는 일 하나와 빨리 끝나는 일 여럿을 같이 해야 할 때

하나의 Thread가 로딩을 담당하는 동안 다른 곳에서는 해당 로딩 화면을 보여 주는 식으로 진행한다. 긴 작업을 수행하는 동안 화면을 보여 주거나 사용자 입력을 받는 등의 짧은 업무를 진행할 수 있음.

### 2. 어떤 긴 처리를 진행하는 동안 다른 짧은 일을 처리해야 할 때

두 Thread를 만들어 하나의 Boolean 변수로 상태를 관리하는 예시를 생각할 수 있다.

- Thread 1 — 상태가 true인 동안 while문을 통해 작은 작업을 반복적으로 수행한다.
- Thread 2 — 긴 작업이 끝나면 상태를 false로 변경하여 Thread 1에 작업 종료를 알린다.

이렇게 하면 긴 작업을 진행하는 동안 작은 작업들을 처리할 수 있다.

다만 여기서도 두 Thread가 하나의 Boolean 변수를 공유한다는 점을 생각해야 할 것 같다. C++에서는 이를 안전하게 관리하기 위해 `std::atomic<bool>`이나 Mutex를 사용할 수 있다고 함. 계속 대기만 하는 while문은 CPU를 점유하므로 진행할 작업이 없다면 대기 또는 이벤트 기반 동기화 방법을 고려해야 한다.

### 3. 기기에 있는 CPU 코어를 활용해야 할 때

CPU의 코어와 관련된 부분이다. CPU 코어가 8개인 경우 싱글스레드로 계산 작업을 수행하면 한 시점에는 일반적으로 하나의 논리 CPU를 사용하게 됨. 작업을 여러 코어에 분배한다면 CPU를 더 효율적으로 사용할 수 있을 것 같다. 실제로 어느 정도 성능이 좋아지는지는 작업의 특성과 추가 비용에 따라 달라짐.

이 부분을 이해하기 위해 1부터 100만까지 소수를 찾는 예시를 생각해보았다. 4개의 Thread에 각각 25만 개씩 나누어 주면 Thread 1은 1~250,000, Thread 4는 750,001~1,000,000을 처리하게 됨. 큰 수를 판별하는 Thread에 업무가 몰릴 수 있는데, 이를 효율적인 멀티스레드 방식이라고 할 수 있을까?

범위를 나누어 4개의 Thread가 소수를 찾도록 한 위 방식도 Multithreading에 해당함. 여러 코어에서 동시에 수행한다면 Parallelism에도 해당한다. 다만 단순한 소수 판별 알고리즘에서는 수가 커질수록 판별하는 데 더 많은 계산이 필요할 수 있어 같은 개수의 숫자를 나눴다고 해서 작업량까지 균등해지는 것은 아님.

이런 경우 먼저 끝난 Thread가 사용하던 CPU는 다른 Thread의 작업이 끝날 때까지 해당 계산에 활용되지 않을 수 있다. 그래서 작업을 작은 단위로 나누고 Thread가 남은 작업을 하나씩 가져가도록 하면 어떨까 생각했음.

그럼 다음으로 계산할 수를 전역 변수로 관리하고 각 Thread가 가져가는 방식은 어떨까? 여기서 공유 전역 변수를 사용하면서 발생할 수 있는 문제가 궁금해졌음.

공통의 계산 대상 값을 전역으로 두고 각 Thread가 가져가는 방식은 작업을 분배하는 데 사용할 수 있다. 하지만 여러 Thread에서 동시에 해당 값을 읽고 갱신하면 계산할 수가 중복되거나 누락될 수 있음.

찾아보니 Mutex나 Atomic 연산을 사용하여 작업 번호를 하나씩 할당하고 각 Thread의 계산 결과를 합치는 방식으로 이를 해결할 수 있다고 한다. 뒤에서 공부할 Race Condition과 관련된 부분임.

## 스레드의 정체

하나의 CPU에서 여러 동작을 수행하는 프로그램을 작성한다고 생각해보자. 여러 Thread가 CPU 사용 시간을 나누며 Scheduler가 실행할 Thread를 변경하는 과정에서 Context Switching이 발생한다.

Context Switching을 너무 자주 하면 실제 업무에 사용하는 시간보다 Register 저장 및 복원과 Scheduling에 더 많은 시간을 사용하게 될 수도 있음. 특정 Thread가 오랜 시간 CPU를 점유하거나 우선순위가 높은 Thread가 계속 수행되면 낮은 우선순위의 Thread에 실행 기회가 주어지지 않는 Starvation(기아) 문제도 생길 수 있다. 작업에 맞는 Scheduling 정책이 중요할 것 같음.

그렇다면 CPU가 두 개이고 실행 가능한 Thread도 두 개라면 어떨까? Runnable 상태의 Thread 개수가 CPU 개수 이하라면 Context Switching이 필요하지 않을 것이라고 생각했음.

이론적으로 두 논리 CPU에 실행 가능한 Thread가 두 개뿐이고 각 CPU가 하나의 Thread를 계속 실행할 수 있다면 이 두 Thread를 번갈아 실행할 필요가 없을 수 있음.

실제 OS를 생각해보면 내가 만든 Thread 이외에도 다른 Process나 커널의 실행 흐름이 존재함. Thread의 대기와 재개, 우선순위, CPU Affinity 등에 따라 Thread 개수가 CPU 코어 개수 이하일 때도 Context Switching이 발생할 수 있다고 한다.

비둘기집의 원리로 보면 CPU는 비둘기집이고, 실행 가능한 Thread는 비둘기에 해당한다. 실행 가능한 Thread의 수가 논리 CPU의 수보다 많으면 모든 Thread에 실행 기회를 주기 위해 CPU 사용 시간을 나누어야 한다.

### Context Switching의 발생 시점

프로그램에서 어떤 업무까지 실행한 뒤 Context Switching이 일어나는지도 궁금했음.

찾아보니 선점형 Scheduling에서는 소스 코드의 한 줄이 여러 기계어 명령어로 이루어진 경우 그 중간에서도 Context Switching이 발생할 수 있음.

예를 들어 `X += Y;`는 CPU에서 값을 읽고, 연산하고, 결과를 저장하는 여러 동작을 거칠 수 있다. 따라서 공유 데이터의 연산을 안전하게 처리하려면 이러한 실행 흐름을 고려해야 한다.

## Race Condition

두 개 이상의 Thread가 공유 데이터에 접근할 때 실행 순서에 따라 결과가 달라지는 문제를 Race Condition이라고 함. C/C++에서 동일한 메모리 위치에 대한 충돌 접근 중 적어도 하나가 쓰기이고, 필요한 동기화가 없다면 Data Race가 발생할 수 있음. 이 경우 Undefined Behavior가 발생한다.

공유 변수 X에 각각의 Thread가 3과 4를 더하는 예시를 생각해보자.

```text
초기값 X = 2

Thread 1
X += 3;

Thread 2
X += 4;

기대 결과 X = 9
```

각 연산의 읽기, 계산, 쓰기 사이에 Context Switching이 발생하거나 여러 코어에서 연산이 동시에 진행될 수 있다. 다음은 갱신 값이 유실되는 상황을 개념적으로 표현한 예시이다.

| Thread 1 | Thread 2 | 공유 X |
| --- | --- | --- |
| X 읽기(2) | | 2 |
| | X 읽기(2) | 2 |
| 2 + 3 계산 후 저장 | | 5 |
| | 2 + 4 계산 후 저장 | 6 |

Context Switching이 업무 중 어디에서 일어날지 알 수 없으므로 여러 Thread가 동일한 공유 변수를 변경할 때는 이러한 연산을 안전하게 묶어야 한다. 여러 동작을 하나의 나눌 수 없는 연산처럼 수행하는 성질을 Atomicity(원자성)이라고 함.

여러 변수의 관계를 함께 유지해야 한다면 관련 연산 전체를 Critical Section으로 묶고 Mutex 등으로 보호해야 한다. 하나의 공유 변수에 대한 단순한 증가 연산은 Atomic 연산을 이용할 수도 있다.

위 예시에서는 공유 변수 X를 Atomic 변수로 선언하여 각 Thread가 안전하게 값을 더할 수 있도록 해보았다.

```cpp
#include <atomic>
#include <cstdio>
#include <thread>

int main()
{
    std::atomic<int> x{2};

    std::thread t1([&x] { x.fetch_add(3); });
    std::thread t2([&x] { x.fetch_add(4); });

    t1.join();
    t2.join();

    std::printf("X = %d\n", x.load());
}
```

두 Thread의 실행 순서와 관계없이 `fetch_add()`는 값을 읽고 더한 뒤 저장하는 동작을 원자적으로 수행하며, 두 Thread가 모두 종료된 후 X의 값은 9가 된다.

## CPU Core 수와 Thread 수

멀티스레드와 멀티코어 CPU를 사용한다고 해서 실행 시간이 Core 수에 비례하여 줄어들지는 않는다는 점도 고려해야 함.

CPU는 연산을 수행할 때 메모리에서 데이터를 읽고 쓰게 된다. 이때 Cache에 없는 데이터를 기다리는 동안 CPU의 명령어 실행이 지연될 수 있고, 여러 Core에서 동시에 메모리에 접근하면 메모리 대역폭도 병목이 될 수 있음. 이러한 메모리 접근 지연이나 대역폭이 처리 성능을 제한하는 경우를 Memory-bound라고 한다.

그렇다면 Thread Pool의 Thread 개수는 어떻게 잡아야 할까?

- 주로 CPU 연산을 하는 CPU-bound 업무라면 사용 가능한 논리 CPU 수를 기준으로 Thread 수를 잡고 실제 성능을 측정해보는 것이 좋을 것 같다.
- 디스크, 네트워크 응답 등 Device Time이 긴 I/O-bound 업무라면 일부 Thread가 대기하는 시간 동안 다른 Thread가 CPU를 사용할 수 있으므로 CPU 수보다 많은 Thread를 사용하는 것이 유리할 수 있음.

Thread가 너무 많으면 Context Switching, 동기화 및 메모리 사용 등의 비용도 증가한다. 업무의 연산 시간과 대기 시간, 시스템의 자원 등을 고려하여 Thread 수를 정해야 할 것 같음.
