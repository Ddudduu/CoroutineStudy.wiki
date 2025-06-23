
### launch
- 작업을 시작하고 종료될 때까지 기다리지 않는 Non-blocking 방식을 제공
- 주로 간단한 네트워크 호출, UI 업데이트 등 간단한 작업을 수행한다
- `Job`을 반환하며, 결과값을 반환하지는 않는다.

```kotlin
fun jobTest() = runBlocking {
        val job = launch { // launch a new coroutine and keep a reference to its Job
            delay(1000L)
            println("World!")
        }
        println("Hello")
        job.join() // wait until child coroutine completes
        println("Done")
    }
```

### async
- Deffered 타입의 값을 반환한다.
- 결과값이 필요한 경우에 사용한다!
- `await()` 으로 결과값을 가져온다.
   => 해당 함수 호출이 종료될 때까지 대기한다.
- `awaitAll()` : List 반환
- Deffred<T>.join() ?
  예외가 발생해도 전파되지 않고 종료된다.

```kotlin
fun concurrentUsingAsync() = runBlocking {
        val time = measureTimeMillis {
            // async 호출 => doSomethingUsefulOne() 실행 후 resume 될 때까지 기다리는 게 아니라 호출하고
            // 바로 다음 doSomethingUsefulTwo() 으로 넘어감
            // 더 빠르게, 동시에 진행하고 싶을 때
            val one = async { doSomethingUsefulOne() }
            // val oneRes = one.await() 하면 순차적 실행
            val two = async { doSomethingUsefulTwo() }
            println("The answer is ${one.await() + two.await()} ")
        }
        println("Completed in $time ms")
    }
```