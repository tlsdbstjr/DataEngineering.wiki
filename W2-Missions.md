# M1

## 개요

멀티 프로세싱 모듈의 Pool 기능을 이용해서 작업을 동시에 처리해 본다.

## 배경지식

우선 [공식 문서](https://docs.python.org/3.13/library/multiprocessing.html) 설명에 의하면 Pool은 다음과 같다.
>The [multiprocessing](https://docs.python.org/3.13/library/multiprocessing.html#module-multiprocessing) module also introduces APIs which do not have analogs in the [threading](https://docs.python.org/3.13/library/threading.html#module-threading) module. A prime example of this is the [Pool](https://docs.python.org/3.13/library/multiprocessing.html#multiprocessing.pool.Pool) object which offers a convenient means of parallelizing the execution of a function across multiple input values, distributing the input data across processes (data parallelism).

Pool이 작동하는 방식을 보면, 여러개 리스트 등에 있는 데이터를 원하는 개수의 프로세스로 자동으로 처리해준다. 다만, 아래 프로그램에서는 Thread라는 용어를 쓰지만 실제 작동은 파이썬 인터프리터 특성상 프로세스로 작업된다고 한다.

## 프로그램

매우 간단하다.

``` python
from multiprocessing import Pool
import time

# constants
THREAD_COUNT = 2
THREAD_CONTROL_TUPLE = [('A', 5), ('B', 2), ('C', 1), ('D', 3)]

# thread working function
def workThread(arg:tuple):
    print(f"Process {arg[0]} waiting {arg[1]}seconds")
    time.sleep(arg[1])
    print(f"Proess {arg[0]} Finished.")

# main
if __name__ == "__main__":
    # make threads work
    with Pool(processes=THREAD_COUNT) as p:
        p.map(workThread, THREAD_CONTROL_TUPLE)
```
Pool을 여러개 실행하고 쓰레드 컨트롤 튜플에 맞춰서 원하는 문자를 출력하고 원하는 시간만큼 대기하는 작업을 한다. 다량의 데이터를 처리할 때, 데이터를 쪼개기만 한다면 자동으로 CPU의 코어 여러개를 사용해서 빠른 데이터 처리가 가능하다.

# M2

## 개요

M1 에서는 Process를 직접 이용해서 병렬 작업을 처리한다. Low level로 내려가면 POSIX에서 사용하는 fork()등의 함수를 이용해서 프로세스를 직접 복사하나보다. 

## 프로그램 

소스 코드가 길어서 여기에 직접 적지는 않는다. 대신 깃허브 리포티토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/M2.py)를 남겨둔다.

## 고찰

M2 프로그래밍 요구사항에 "Ensure all processes are started and completed properly"라는 부분이 있다. 이것 때문에 터미널에 출력할 것은 출력하고 파일 출력도 해서 로그처럼 프로세스가 시작되고 끝나는 것을 기록했다. 그런데, 파일에 접근하는 것은 concurrency 문제가 있다. 그래서 mp.Manager().Lock()을 이용해서 동기화를 진행했다. 그리고 이것을 보다 보니 터미널에 출력하는 print 함수도 lock으로 동기화를 해야 하는지 의구심이 든다.

결론은 프로세스를 여러개를 만들어서 작업을 진행했지만 동기화 문제 때문에 lock을 사용해서 공유 자원 접근을 제한했고 순차 실행과 다를 것이 없는 프로그램 진행이 되었다. 멀티 프로세싱을 진행할 때, 공유 자원에 접근하는 경우를 최소화 해야겠다.

# M3

## 개요

