## pthread_cancel

`int pthread_cancel(pthread_t thread)`

要求指定线程取消，指定线程可以选择状态

`int pthread_setcancelstate(int state, int* oldstate)`

state值可以如下：

PTHREAD_CANCEL_DISABLE: 不可取消的，在收到取消请求后依旧执行

PTHREAD_CANCEL_DEFERRED: 在收到取消请求后，会继续执行，直到遇到取消点

PTHREAD_CANCEL_ASYNCHRONOUS: 在收到取消请求后，立即取消线程执行

取消点：
`void pthread_testcancel(void)`

> 参考：https://my.oschina.net/u/178323/blog/32535

## pthread_self
`pthread_t pthread_self()`
获取线程本身id

## pthread_detach
`pthread_detach(pthrrad_t tid)`
线程进入unjoin的转态，即不需要等待父线程调用pthread_join就自动释放相关资源
