# Mutex와 Semaphore

## Mutex

Race Condition을 해결하는 대표적인 방법 중 하나가 Mutex(Mutual Exclusion)이다.

한 Thread가 공유 변수 x와 y를 사용하는 동안 다른 Thread가 같은 변수에 접근하려고 하면 현재 Thread의 작업이 끝날 때까지 기다리도록 하는 방식임.

사용 방법은 다음과 같다.

1. x, y를 보호할 Mutex mx를 하나 만든다.
2. Thread가 x, y에 접근하기 전에 mx의 사용 권한을 얻는다.
3. 공유 변수에 접근하여 읽기나 쓰기 등의 작업을 수행한다.
4. 작업이 끝나면 mx의 사용 권한을 반환한다.

```text
// 모든 Thread가 동일한 mx를 공유한다고 가정
std::mutex mx;

mx.lock();
read(x);
write(y);
sum(x);
mx.unlock();
```

여기서 Mutex로 보호해야 하는 코드 영역을 Critical Section(임계 영역)이라고 함. Mutex의 사용 권한을 얻는 것을 Lock, 사용 권한을 반환하는 것을 Unlock이라고 한다. 공유 데이터에 접근하는 모든 Thread가 같은 Mutex를 사용해야 상호 배제가 이루어짐.

### RAII와 lock_guard

위 예제에서는 read(x) 등의 작업을 실행하던 중 예외가 발생하면 마지막의 mx.unlock()까지 도달하지 못할 수 있다는 문제가 있다. 직접 try-catch로 잠금을 해제하도록 구현할 수도 있지만 C++에서는 객체의 소멸자를 이용해 이 부분을 자동으로 처리할 수 있음.

이러한 자원 관리 기법을 RAII(Resource Acquisition Is Initialization)라고 하며, Mutex에서는 `std::lock_guard`를 사용할 수 있다.

```text
{
    std::lock_guard<std::mutex> lock(mx);

    read(x);
    write(y);
    sum(x);
} // lock의 소멸자가 mx.unlock() 호출
```

여기서 lock 객체가 사라진다는 표현이 무엇을 의미하는지, lock_guard가 이를 어떻게 알게 되는지 궁금했음.

찾아보니 컴파일러가 Scope를 벗어날 때 지역 객체의 소멸자가 호출되도록 코드를 생성함. lock_guard의 생성자가 Mutex를 잠그고, 소멸자가 잠금을 해제한다.

```text
void func()
{
    lock의 생성자();  // mx.lock()

    read(x);
    write(y);

    lock의 소멸자();  // mx.unlock()
}
```

lock 객체를 코드 중간에서 직접 사용하지 않더라도 Scope가 유지되는 동안에는 잠금이 유지됨. 함수가 반환되거나 블록을 벗어날 때 객체의 수명이 끝나면서 소멸자가 실행된다.

### 예외가 발생할 때의 lock_guard

예외가 발생하면 시스템 자체가 종료되는 것인지, 그렇다면 Mutex를 자동으로 해제하는 것이 어떤 의미가 있는지 의문이 들었다.

C++에서는 예외를 상위 함수의 catch에서 처리한 뒤 프로그램을 계속 실행할 수 있음. 예외가 전파되는 과정에서 벗어나는 Scope의 지역 객체들이 소멸하는 것을 Stack Unwinding이라고 한다.

```cpp
#include <cstdio>
#include <mutex>
#include <stdexcept>

std::mutex mx;
int x = 1;
int y = 2;

void update(bool fail)
{
    std::lock_guard<std::mutex> lock(mx);

    if (fail)
        throw std::runtime_error("update failed");

    y += x;
}

int main()
{
    try
    {
        update(true);
    }
    catch (const std::runtime_error& e)
    {
        std::puts(e.what());
    }

    update(false);
    std::printf("y = %d\n", y);
}
```

첫 update에서 예외가 발생하더라도 lock의 소멸자가 실행되므로 이후 update(false)에서 다시 mx를 잠글 수 있고, 최종적으로 y는 3이 된다.

프로그램 전체에서 예외가 처리되지 않거나 Thread의 진입 함수 밖으로 예외가 빠져나가면 std::terminate()가 호출된다. 이런 경우 Stack Unwinding이 수행되는지는 구현에 따라 달라질 수 있음.

RAII를 사용하면 정상적으로 Scope를 벗어나는 경우와 예외가 전파되는 과정에서 자원이 자동으로 정리된다. 다만 예외 발생 전에 변경된 공유 데이터까지 원래 상태로 복구해 주는 것은 아니기 때문에 데이터의 일관성에 대해서는 별도로 생각해야 할 것 같음.

### Mutex의 잠금 범위

뮤텍스를 최대한 많이 나누고 각각의 변수에 하나씩 사용하면 더 많은 업무를 병렬로 실행할 수 있을 것이라고 생각했다.

하지만 잠금 단위를 너무 세분화하면 다음과 같은 문제가 생길 수 있음.

1. Lock과 Unlock을 수행하는 횟수가 많아져 동기화 비용이 증가한다.
2. 여러 Mutex를 관리해야 하므로 프로그램이 복잡해지고 Deadlock 문제가 발생할 가능성이 높아진다.
3. 서로 관련된 공유 변수들을 따로 보호하면 하나의 업무에 필요한 데이터 일관성을 유지하기 어려울 수 있다.

Contention은 여러 Thread가 동시에 같은 자원 또는 Mutex를 사용하려고 경쟁하는 상황을 의미함.

반대로 잠금 범위를 너무 크게 잡으면 여러 Thread가 독립적으로 수행할 수 있는 업무까지 같은 Mutex를 기다리게 되어 병렬 처리의 이점이 줄어듦.

결국 함께 변경해야 하는 데이터는 하나의 잠금으로 보호하고, 독립적으로 처리할 수 있으며 실제 병렬 실행에 도움이 되는 업무는 적절히 잠금 단위를 나누는 것이 좋을 것 같다.

## Deadlock과 잠금 순서

여러 Mutex를 사용하는 경우 서로 다른 Thread가 잠금 순서를 다르게 가져가면 교착 상태(Deadlock)가 발생할 수 있다.

```text
Thread 1              Thread 2
A 잠금                 B 잠금
B 잠금 대기            A 잠금 대기
```

Thread 1은 Thread 2가 가진 B를 기다리고, Thread 2는 Thread 1이 가진 A를 기다리기 때문에 서로 잠금을 해제할 수 없는 상태가 됨.

이를 예방하려면 각 Mutex의 잠금 순서를 미리 정해 두고, 여러 Mutex를 동시에 보유할 때 모든 Thread가 동일한 순서로 잠금을 획득하도록 해야 한다.

```text
잠금 순서 A → B → C

A → B → C   가능
A → C       가능
B → A       잠금 순서 위반
A → C → B   잠금 순서 위반
```

기존에 잠근 Mutex를 모두 해제한 뒤 다른 업무에서 새로운 Mutex를 잠그는 경우에는 독립적인 잠금 순서를 적용할 수 있음. C++17의 `std::scoped_lock`은 여러 Mutex를 한 번에 획득하면서 Deadlock을 방지하는 방법도 제공한다.

### Recursive Mutex

Mutex에는 재귀 잠금이 가능한 Recursive Mutex도 존재한다. 같은 Thread가 이미 소유하고 있는 Recursive Mutex를 다시 잠글 수 있음.

처음에는 여러 번 잠가도 실제 잠금이 한 번만 이루어진다고 생각했는데, 찾아보니 잠금 횟수를 관리하고 있었음. 같은 Thread에서 lock()을 두 번 호출하면 unlock()도 두 번 호출해야 다른 Thread가 해당 Mutex를 사용할 수 있다.

```text
std::recursive_mutex mx;

{
    std::lock_guard<std::recursive_mutex> first(mx);  // 잠금 횟수 1

    {
        std::lock_guard<std::recursive_mutex> second(mx);  // 잠금 횟수 2
    } // 잠금 횟수 1

} // 잠금 횟수 0, 다른 Thread가 잠글 수 있음
```

일반 std::mutex의 경우 같은 Thread에서 이미 잠근 Mutex를 다시 잠그면 정의되지 않은 동작이 발생할 수 있음.

Recursive Mutex를 사용하여 여러 Mutex를 중첩해서 잠글 때는 이미 소유한 Mutex에 대한 재귀 잠금과 새로운 Mutex를 획득하는 순서를 구분해야 한다.

- A → B → C → B → A의 경우 A, B, C를 모두 보유한 상태에서 B와 A를 재귀적으로 잠그는 것이므로 첫 잠금 순서인 A → B → C를 지킨 경우이다.
- A → C → B → C → A의 경우 B를 아직 보유하지 않은 상태에서 C를 잠근 뒤 B를 획득하므로 잠금 순서를 위반함.

잠금 순서 위반이 즉시 오류를 일으킨다는 의미는 아니며, 다른 Thread와 잠금 획득 순서가 충돌하면 Deadlock이 발생할 수 있다.

## 병렬성과 Serial Bottleneck

병렬로 실행할 수 있는 프로그램이라도 전체 업무 중 일부를 순차적으로 처리해야 하는 경우가 있음. 이 순차적인 부분이 전체 실행 시간의 병목이 되는 것을 Serial Bottleneck이라고 한다.

이때 CPU Core 수를 늘리더라도 순차 처리해야 하는 업무 때문에 전체 실행 속도가 Core 수에 비례하여 빨라지지 않는다. 이를 Amdahl's Law(암달의 법칙)로 설명할 수 있음.

예를 들어 전체 업무의 20%는 순차적으로 처리해야 하고 나머지 80%만 병렬화할 수 있다고 하면 이론적인 속도 향상은 다음과 같다.

```text
Speedup = 1 / (0.2 + 0.8 / N)

N = CPU Core 수
```

CPU Core가 아무리 많아져도 이 경우 이론적으로 최대 5배까지만 빨라질 수 있음. 실제 프로그램에서는 동기화나 Context Switching 등의 비용도 추가로 발생할 수 있다.

### Device Time과 CPU Time

Device Time은 기기에 있는 장치에 작업을 요청한 뒤 결과를 기다리는 시간을 의미함. 예를 들어 디스크 읽기, 네트워크 응답 같은 I/O 작업이 있다.

동기식 I/O 요청을 한 Thread는 결과를 기다리는 동안 Blocked 상태가 될 수 있으므로 그 시간에 CPU는 다른 Thread의 업무를 수행할 수 있음.

CPU Time은 Thread가 CPU에서 실제로 연산을 수행하는 데 사용한 시간이다. I/O 대기 시간이 긴 업무에서는 다른 Thread의 연산을 진행시키는 식으로 CPU를 효율적으로 사용할 수 있을 것 같다.

## Semaphore

Mutex로 Critical Section을 보호하면 한 시점에 한 Thread가 해당 영역에 접근할 수 있다. Semaphore는 내부 Permit(사용 권한) 수를 관리하면서 정해진 수의 Thread가 자원에 접근할 수 있도록 함.

예를 들어 세 개의 Thread가 작업하는 상황에서 동시에 자원을 사용할 수 있는 Thread를 두 개로 제한한다고 생각해보자.

1. Semaphore의 초기값을 2로 설정한다.
2. Thread 세 개가 각각 acquire()를 호출한다.
3. 두 Thread가 Permit을 획득하면 남은 Thread는 Permit이 반환될 때까지 대기한다.
4. 업무를 끝낸 Thread가 release()를 호출한다.
5. 대기하던 Thread가 Permit을 획득하여 업무를 진행한다.

C++20에서는 `std::counting_semaphore`를 사용할 수 있다.

```cpp
#include <chrono>
#include <cstdio>
#include <semaphore>
#include <thread>

std::counting_semaphore<2> slots{2};

void work(int id)
{
    slots.acquire();

    std::printf("Thread %d starts\n", id);
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    std::printf("Thread %d finishes\n", id);

    slots.release();
}

int main()
{
    std::thread t1(work, 1);
    std::thread t2(work, 2);
    std::thread t3(work, 3);

    t1.join();
    t2.join();
    t3.join();
}
```

Thread의 실행 순서는 달라질 수 있지만, 위 코드에서는 동시에 최대 두 Thread만 Permit을 가지고 작업할 수 있음.

Mutex는 잠금을 획득한 Thread가 잠금을 해제해야 한다. Semaphore는 Permit의 개수를 관리하므로 한 Thread에서 release()로 신호를 보내고 다른 Thread가 acquire()를 통해 이를 받는 동기화 방식으로도 활용할 수 있다.

### Event와 Semaphore의 차이 (Queue 예시)

Event를 통해 작업이 생겼다는 신호를 주고받는 방법도 있음. 여기서 하나의 Thread는 Queue에 값을 넣고 다른 Thread는 Queue에서 값을 하나씩 꺼낸다고 생각해보았다.

단일 신호 상태만 기억하는 Auto-reset Event 방식을 사용하고, Consumer가 신호 한 번당 값 하나만 꺼낸다면 다음과 같은 문제가 발생할 수 있음.

```text
Producer                 Consumer                Queue
10을 넣고 Event 신호                              [10]
20을 넣고 Event 신호                              [10, 20]
                         Event에서 깨어남
                         10을 꺼냄              [20]
                         다시 Event 대기          [20]
```

두 번째 신호가 첫 번째 신호로 이미 설정된 상태에서 발생하면 하나의 신호로 합쳐질 수 있다. 이 경우 Consumer는 Queue에 값이 남아 있어도 다음 Event 신호를 기다리게 됨.

이벤트 기반 동기화에서도 Queue가 비어 있지 않은지 확인하고 남은 값을 처리하는 등의 방법으로 문제를 해결할 수 있다. Semaphore를 사용하면 Queue에 처리할 값이 몇 개 있는지를 Permit 수로 관리하는 방식으로 구현할 수 있음.

### Semaphore를 이용한 Producer-Consumer

Semaphore의 초기값을 0으로 설정함. Producer가 Queue에 값을 하나 넣을 때마다 release()를 호출하면 Permit이 하나씩 증가한다. Consumer는 acquire()로 Permit을 하나 얻은 후에 Queue에서 값 하나를 꺼낸다.

```cpp
#include <cstdio>
#include <mutex>
#include <queue>
#include <semaphore>
#include <thread>

std::queue<int> jobs;
std::mutex mx;
std::counting_semaphore<2> items{0};

void producer()
{
    for (int value = 10; value <= 20; value += 10)
    {
        {
            std::lock_guard<std::mutex> lock(mx);
            jobs.push(value);
        }
        items.release();
    }
}

void consumer()
{
    for (int i = 0; i < 2; ++i)
    {
        items.acquire();

        int value;
        {
            std::lock_guard<std::mutex> lock(mx);
            value = jobs.front();
            jobs.pop();
        }
        std::printf("Consumed: %d\n", value);
    }
}

int main()
{
    std::thread t1(producer);
    std::thread t2(consumer);

    t1.join();
    t2.join();
}
```

이 예제에서는 10, 20 두 개의 값이 모두 Queue에 들어가기 때문에 필요한 Permit도 두 개임. Producer가 먼저 두 값을 넣은 경우에도 Consumer가 acquire()를 두 번 호출하여 각각의 값을 꺼낼 수 있다.

개인적으로 여기서 중요한 부분은 Semaphore는 처리할 업무의 개수를 관리하고, Mutex는 Queue 자체에 대한 접근을 보호한다는 점임. Consumer가 Permit을 기다릴 때에는 Mutex를 보유하고 있지 않으므로 Producer가 Queue에 값을 넣을 수 있다.

## 원자 조작 (Atomic Operation)

원자 조작은 하나의 연산이 다른 Thread의 접근에 의해 중간 상태로 관찰되거나 분리되지 않도록 하는 방식이다.

기존 Thread 학습에서 사용했던 std::atomic의 fetch_add()가 예시가 됨. 여러 Thread가 하나의 변수에 접근하고 갱신할 때 원자 조작을 사용하면 직접 Mutex를 잠그지 않고도 해당 변수의 연산을 안전하게 수행할 수 있다. 실제 Atomic 연산의 내부 구현은 Lock-free인지 여부에 따라 다를 수 있음.

하나의 Atomic 변수에 대한 읽기와 쓰기가 각각 안전하더라도 여러 연산을 조합한 업무 전체에는 별도의 동기화가 필요할 수 있다. 여러 공유 변수의 관계를 함께 유지해야 하는 경우에는 Mutex로 Critical Section을 보호하는 방법을 고려해야함.

## 멀티스레드 프로그래밍의 흔한 실수

1. **읽기와 쓰기 모두에 잠금하지 않기** — 쓰기만 보호하고 다른 Thread가 잠금 없이 값을 읽으면 Data Race가 발생할 수 있음.
2. **잠금 순서 꼬임** — 여러 Mutex의 잠금 순서가 서로 다르면 Deadlock이 발생할 수 있다.
3. **너무 좁은 잠금 범위** — 하나의 업무에서 함께 보호해야 할 여러 연산을 나누어 잠그면 그 사이에 다른 Thread가 데이터를 변경할 수 있음.
4. **Device Time이 섞인 잠금** — I/O 응답을 기다리는 동안 Mutex를 계속 보유하면 다른 Thread의 업무까지 지연될 수 있다.
5. **잠금의 전염성** — Mutex를 잠근 상태에서 다른 함수나 외부 작업을 호출하면 호출된 함수의 잠금까지 영향을 받아 중첩 잠금이나 Deadlock이 생길 수 있음.
6. **잠금된 Mutex나 Critical Section의 삭제** — 사용 중인 Mutex 또는 보호 대상 데이터를 해제하기 전에 모든 Thread의 접근이 끝났는지 확인해야 한다.
7. **일관성 규칙 깨기** — 함께 유지해야 하는 여러 데이터는 같은 잠금 범위 안에서 읽고 변경해야 하며, 예외가 발생했을 때도 일관성이 유지되는지 고려해야 함.
