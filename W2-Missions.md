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

## 생각

프로세스를 복제하는 기본 함수는 POSIX에서 fork()이다. fork() 함수를 호출하면 부모-자식 관계로 프로세스가 복제되고 부모 프로세스에는 함수 실행 결과가 0, 자식 프로세스에서는 자기 자신의 pid가 반환되면서 프로세스의 진품-복제품 여부를 알 수 있다. 그 외는 다 복제되서 똑같다. 그런데 파이썬에서는 기본으로 spawn()이라는 함수를 사용하는 모양이다. 

# M2

## 개요

M1 에서는 Process를 직접 이용해서 병렬 작업을 처리한다. Low level로 내려가면 POSIX에서 사용하는 fork()등의 함수를 이용해서 프로세스를 직접 복사하나보다. 

## 프로그램 

소스 코드가 길어서 여기에 직접 적지는 않는다. 대신 깃허브 리포지토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/M2.py)를 남겨둔다.

## 생각

M2 프로그래밍 요구사항에 "Ensure all processes are started and completed properly"라는 부분이 있다. 이것 때문에 터미널에 출력할 것은 출력하고 파일 출력도 해서 로그처럼 프로세스가 시작되고 끝나는 것을 기록했다. 그런데, 파일에 접근하는 것은 concurrency 문제가 있다. 그래서 multiprocessing.Manager().Lock()을 이용해서 동기화를 진행했다. 그리고 이것을 보다 보니 터미널에 출력하는 print 함수도 lock으로 동기화를 해야 하는지 의구심이 든다.

결론은 프로세스를 여러개를 만들어서 작업을 진행했지만 동기화 문제 때문에 lock을 사용해서 공유 자원 접근을 제한했고 순차 실행과 다를 것이 없는 프로그램 진행이 되었다. 멀티 프로세싱을 진행할 때, 공유 자원에 접근하는 경우를 최소화 해야겠다.

# M3

## 개요

이번에는 IPC(Inter-Process Communication)를 위해 multiprocessing 모듈의 Queue를 사용해본다. 작동은 파이썬 기본 큐와 똑같은데, 모든 프로세스가 공유한다. 메시지 큐처럼 사용 가능하다.

## 프로그램

깃허브 리포지토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/M3.py)를 남겨둔다.

구현은 프로세스를 여러개 만들고, 큐를 두개 사용한다. 하나는 프로세스의 출력을 담는 큐, 하나는 큐에 접근하기 위한 세마포어로 쓰인다. 세마포어 큐에 1을 넣어두고 프로세스 여러개 중 하나가 큐에서 pop을 하면 다른 큐는 대기하고, 큐에서 pop을 받은 프로세스는 할 일 하고 다시 세마포어 큐에 얻어온 값 + 1을 해서 넣어주고 종료한다. 이렇게 실행하면 여러 프로세스가 순차적으로, 자기 순번을 알고 작업할 수 있다. 굳이 이렇게 하는 이유는 출력하면서 순서를 같이 보여줘야 하는데 큐의 순서를 알기 위해서는 자기가 몇 번째로 작동하는 프로세스인지 알아야 한다.

## 생각

마찬가지로 세마포어를 이용했기에 프로세스는 여러개지만 실 동작은 순차실행이나 다를 것이 없다. 순서를 지정하는 일이 아니었다면 효율적으로 병렬 실행이 가능했을 것이다.

# M4: All in One

## 개요

1. 큐에 작업을 넣어두고
2. 프로세스를 여러개 만든 뒤
3. 생성된 프로세스에서 작업 큐에서 작업을 하나씩 꺼내 작업을 하고
4. 생성된 프로세스가 작업을 다 한 것은 따로 있는 완성물 큐에 넣는 작업을 한다.

## 프로그램

깃허브 리포지토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/multiprocessing_all_in_one.py)를 남겨둔다.
위의 개요의 순서대로 작동한다.

## 생각

실질적으로 큐를 쓴다 뿐이지 작동 자체는 Pool과 유사하게 한다. 차이점은 큐가 비어있어도 작동을 계속 시킨다면 큐에 데이터가 그때 그때 들어올 때마다 작업을 바로바로 해줄 수 있다는 점이다.

그리고 큐가 비어 있는지 확인하고 큐에서 데이터를 받을 때, get_nowait()함수를 사용해서 받아온다. 큐에서 데이터를 받을 때 기본 get() 함수는 큐가 비면 찰때까지 대기하지만, get_nowait()함수는 오류를 발생시키고 종료된다. 큐가 비었는지 확인하는  queue.empty() 함수가 실행되는 시점이랑 get()을 실행하는 시점이랑 다르기 때문에 큐가 비지 않은 것을 보고 get()을 했는데 막상 하려고 보니 다른 프로세스가 이미 다 가져가서 큐가 비어있을 수 있는 문제가 있다. 그래서 get_nowait()를 써서 해결한다.

글을 적으면서 생각해 보니 empty()를 굳이 쓰지 않고 get_nowait() 함수만 쓰고 큐가 비어서 예외처리를 하는 상황에서 반복문을 탈출하면 되겠다 라는 생각이 들었다. 그러는 편이 훨씬 성능이 좋을 것이다. 수정 예정이다.

# M5

깃허브 리포지토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/multiprocessing_all_in_one.py)를 남겨둔다.

깃허브

## 개요
전 트위터의 트윗 160만개의 데이터를 모아놓은 자료가 있다. 이 자료를 이용해서 단어를 추출하고, 빈도 높은 단어를 200를 샘플링 해서 wordcloud를 출력해 본다.

## 프로그램

깃허브 리포지토리 속 해당하는 파일로 가는 [링크](https://github.com/tlsdbstjr/DataEngineering/blob/main/W2/M5/M5.py)를 남겨둔다.

특징으로는 160만개의 데이터를 처리하는데에는 시간이 조금 걸리므로 멀티 프로세싱(Pool)을 이용한다. M1칩 노트북 기준으로는 대략 45초 정도 걸린다.

## 생각

우선 결과가 시각적으로 나와서 굉장히 재미있는 활동이었다. 기술적인 내용으로는 160개의 문장을 처리하기 위해 멀티 프로세싱을 사용했다.

우선 문장을 필요한 단어만 뽑아내기 위해 다음과 같은 작업을 한다:
1. 문장을 단어 단위로 끊기
2. 단어 길이가 3 미만인 단어는 제거하기
3. 단어 알파벳을 모두 소문자로 바꾸기.
4. 동사를 동사원형으로 모두 만들기
5. 어근 추출하기
6. 불용어 제거하기

위와 같은 행동을 문장별로 하니 시간이 엄청 오래걸려다.
그래서 데이터 프레임을 분리시켜서 멀티 프로세싱으로 처리한다.
순차실행으로 5분정도 걸리는 작업이 45초만에 끝난다.

## 팀활동

팀 활동도 비슷하게 진행된다. M5와의 차이는 
1. 웹 페이지로부터 데이터를 찾아오는 과정이 추가된다.
2. 한국어를 처리한다
3. 데이터 셋이 약 17000개 문장 규모로 160만개였던 트위터 데이터셋과는 다르게 싱플 프로세싱으로 처리했다.

## 생각

팀 활동에서 extract를 하는데 있어 여러 페이지에 퍼져있는 데이터를 가져와야한다. 중간에 시스템이 종료되는 상황이 치명적이게 된다. 다만, 읽어오는 크기가 크지 않고 5분정도면 다 끝나기 때문에 중간에 중단됐을 때, 중간부터 받아오는 시스템이 없다. 일단 한번 데이터 파일을 만들었다면, 다시는 extract 함수를 실행할 필요가 없다.

마찬가지로 팀 활동은 데이터 셋 크기가 크지 않기 때에 멀티프로세싱을 하지 않았다. 하지 않더라도 5초면 끝난다.

# M6




