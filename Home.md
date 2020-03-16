package main

import (
	"fmt"
	"time"
)

func main() {

	// 将数字10包装成 Duration对象，同时Duration类型汇总基本单位时间是纳秒（Nanosecond），所以这个10纳秒。
	duration := time.Duration(10)
	fmt.Println(duration)

	X := time.Now().Add(duration)
	fmt.Println(X)
}
package main

import (
	"fmt"
	"time"
)

func main() {

	go f1()
	go f2()
	go f3()
	time.Sleep(10 * time.Second)
}

func f1() {
	// 会一直打印
	for t := range time.Tick(time.Second * 2) {
		fmt.Println(t, "hello world in f1()")
	}
}

func f2() {
	// 会一直打印
	ticker := time.NewTicker(time.Second * 2)
	for {
		select {
		case t := <-ticker.C:
			fmt.Println(t, "hello world in f2()")
		}
	}
}

/*
需要注意的是，tick 在不使用时，应该手动 stop，如果不 stop 可能会造成 Ticker 泄露，比如下面这样的代码:
泄露之后会在时间堆中累积越来越多的 timer 对象，从而发生 内存泄露。
 */
func f3()  {
	for {
		select {
		case t := <-time.Tick(time.Second * 2):
			fmt.Println(t, "hello world in f3()")
		}
	}
}

/*
cch123/golang-notes
https://github.com/cch123/golang-notes/blob/master/timer.md
 */
package main

import "time"

/*

V1:  不正确的用法，会导致内存泄露。
 */
func main() {
	var ch = make(chan int)
	go func() {
		for {
			ch <- 1
		}
	}()

	for {
		select {
		case <-time.After(time.Millisecond):
			println("time out, and end")
		case <-ch:
			println("ch ")
		}
	}
}


/*
1. time.After 一般用来控制某些耗时较长的行为，在超时后不再等待，以使程序行为可预期。如果不做超时取消释放资源，则可能因为依赖方响应缓慢而导致本地资源堆积，例如 fd，连接数，内存占用等等。从而导致服务宕机。
这里用阻塞 channel 读取会永远阻塞的特性来模拟较长时间的行为，在超时后会从 select 中跳出。

2. time.After 和 time.Tick 不同， time.After 是一次性触发的，触发后 timer 本身会从时间堆中删除。所以一般情况下直接用 <-time.After 是没有问题的，不过在 for 循环的时候要注意:
 */package main

import "time"

/*
V2:  正确的用法；

在 V1 版本中，但每次进入 select - case ，time.After 都会创建一个新的 timer。
因此会在短时间内创建大量的无用 timer，虽然没用的 timer 在触发后会gc 掉，但这种写法会造成无意义的 cpu 资源浪费。
正确的写法应该对 timer 进行重用，如下:
 */
func main() {
	var ch = make(chan int)
	go func() {
		for {
			ch <- 1
		}
	}()

	timer := time.NewTimer(time.Millisecond)
	for {
		timer.Reset(time.Millisecond)        // 总是复用这一个对象；
		select {
		case <-timer.C:
			println("time out, and end") // 超时1 mils 才会有输出；
		case <-ch:
			println("ch")
		}
	}
}
package main

import (
	"fmt"
	"time"
)

/*
https://blog.csdn.net/wschq/article/details/80114036

Timer 类型用来代表一个单独的事件，当设置的时间过期后，发送当前的时间到 channel, 我们可以通过以下两种方式来创建

      func AfterFunc(d Duration, f func()) *Timer   // 指定一段时间后，运行指定的函数
      func NewTimer(d Duration) *Timer

以上两函数都可以使用 Reset, 这个有个需要注意的地方是使用 Reset 时需要确保 t.C 通道被释放时才能调用，以防止发生资源竞争的问题，可通过以下方式解决

      if !t.Stop() {
            <-t.C
      }
      t.Reset(d)
 */

func main() {

	var timerV1 *time.Timer
	timerV1 = time.AfterFunc(time.Second, func() {
		fmt.Println("time expired")
		timerV1.Reset(time.Second)
	})

	for {
		// timerV1.Reset(time.Second) ,  Reset 操作 放在这里会发生死锁。
		select {
		case <-timerV1.C:
		}
	}
}

/*

Read at 0x00c000084018 by goroutine 7:
  main.main.func1()
      D:/09.k8s/02.go_workstation/01.level_0/go_workstation/39.time/10.AfterFunc.go:29 +0xbf

Previous write at 0x00c000084018 by main goroutine:
  main.main()
      D:/09.k8s/02.go_workstation/01.level_0/go_workstation/39.time/10.AfterFunc.go:27 +0xfa

Goroutine 7 (running) created at:
  time.goFunc()
      C:/Go/src/time/sleep.go:169 +0x58

 */package main

import (
	"fmt"
	"math/rand"
	"runtime"
	"time"
)

func main() {
	NCPU := runtime.NumCPU()
	runtime.GOMAXPROCS(NCPU)
	start := time.Now()
	var t *time.Timer
	t = time.AfterFunc(randomDurationV1(), func() {
		fmt.Println(time.Now().Sub(start))
		t.Reset(randomDurationV1())
	})
	time.Sleep(5 * time.Second)
}

// 随机 0 - 1s 之间
func randomDurationV1() time.Duration {
	return time.Duration(rand.Int63n(1e9))
}

/*
竞态探测器展示出问题根源：来自不同 goroutines 对变量 t 有不同步读和写。
goroutine -- main 这个线程 ，对 t 进行写操作(赋值)
goroutine -- go fun() 这个线程 ，对 t 进行读操作(调用t的方法)，t.Reset
如果初始定时器时间间隔非常小，则定时器函数可能会在主 goroutine 赋值到 t 之前触发，因此对 t.Reset 的调用发生在 nil 上。

修复这个 race condition 问题，解决办法是进行同步，先读，后写。

 */package main

import (
	"fmt"
	"math/rand"
	"runtime"
	"time"
)

/*
改进方式V2:  主 goroutine  (main - go 线程) 完全负责设置和重置定时器 t ，通过一个新的重置 channel 传达重置定时器的信号，然后以线程安全的方式重置定时器。

 */
func main() {
	NCPU := runtime.NumCPU()
	runtime.GOMAXPROCS(NCPU)
	start := time.Now()
	reset := make(chan bool)

	var t *time.Timer
	// 1 . main 这个线程，先完成写操作
	t = time.AfterFunc(randomDuration(), func() {
		fmt.Println(time.Now().Sub(start))
		reset <- true
	})

	// 2. 这个 go -routine 再完成读操作
	go func() {
		for time.Since(start) < 5*time.Second {
			<-reset
			t.Reset(randomDuration())
		}
	}()

	time.Sleep(100 * time.Second)
}

// 随机 0 - 1s 之间
func randomDuration() time.Duration {
	return time.Duration(rand.Int63n(1e9))
}
package main

import (
	"fmt"
	"math/rand"
	"time"
)

/*
最简单但不相对不那么高效的方式是避免复用timer ,  https://play.golang.org/p/kuWTrY0pS4
 */
func main() {
	start := time.Now()
	var f func()
	f = func() {
		fmt.Println(time.Now().Sub(start))
		// 递归，每次创建一个新的，不用原来的，只有写，没有读；
		time.AfterFunc(time.Duration(rand.Int63n(1e9)), f)
	}
	time.AfterFunc(time.Duration(rand.Int63n(1e9)), f)
	time.Sleep(5 * time.Second)
}

golang包time用法详解

时间可分为时间点与时间段，golang 也不例外，提供了以下两种基础类型
- 时间点(Time)
- 时间段(Duration)

除此之外 golang 也提供了以下类型，做一些特定的业务
- 时区(Location)
- Ticker (定时器， 滴答， 一直以固定周期循环)
- Timer (定时器, 到达指定的时间后，触发某个事件(默认只有1次)， 除非 手动 reset() 再次开始计时)


time.Time  是时间
time.Timer 是定时器

Go语言利用time.After实现超时控制

golang中time包用法
https://blog.csdn.net/chenbaoke/article/details/41519193

time 组成:
　　　time.Duration（时间长度，消耗时间）
　　　time.Time（时间点）
　　　time.C (放时间的channel通道) 注：Time.C:=make(chan time.Time)

GO-time.after 用法
https://www.cnblogs.com/qggg/p/8571808.html

透视表是用来汇总其它表的数据。首先把源表分组，然后对各组内数据做汇总操作如排序、平均、累加、计数或字符串连接等。
透视表用于数据处理，在数据可视化程序如电子表格或商业智能软件中常见。 这种“旋转”或者pivoting汇总表的概念得以命名。

内置函数 builtin
使用参考https://golang.org/pkg/builtin/ 

encoding包中包括了字符串的各种编码方式，如base64、json、hex、xml等.以json为例，最主要的两个api包括Marshal和Unmarshal，分别是json的编码和解码，简单示例如下.

go test -race mypkg    // test the package
go run -race mysrc.go  // compile and run the program
go build -race mycmd   // build the command
go install -race mypkg // install the package

敏感信息搜索利器--PowerGREP

golang数据结构内部实现
https://zhuanlan.zhihu.com/p/31634188


What does a function without body mean?
https://stackoverflow.com/questions/14938960/what-does-a-function-without-body-mean

Go的竞态探测器
https://brantou.github.io/2017/05/23/go-race-detector/


cgroups控制cpu，内存，io示例
https://www.cnblogs.com/yanghuahui/p/3751826.html 
https://www.cnblogs.com/yanghuahui/p/3751826.html 
