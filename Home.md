package main

import "fmt"

func main() {

	// 遍历数组的2种方式

	arr := [...]int{6, 2, 4, 9, 8, 3}
	//1.遍历方式一
	for i := 0; i < len(arr); i++ {
		fmt.Print(arr[i], "\t")
	}
	fmt.Println()

	//2.range遍历数组
	sum := 0
	for _, value := range arr {
		fmt.Println(value)
		sum += value
	}
	fmt.Println(sum)
}
package main

import "fmt"

// 1. range会复制对象，而不是不是直接在原对象上操作

func main(){
	a := [3]int {1, 2, 3}
	for _, v := range a{ //复制一份a遍历[1, 2, 3]
		v += 100 		 //v是复制对象中的值，不会改变a数组元素的值
	}
	fmt.Println(a) 		//1 2 3

}
package main

import "fmt"

// 1. range会复制对象，而不是不是直接在原对象上操作

func main(){
	a := [3]int {1, 2, 3}
	for i, v := range a{ 	//v从a复制的对象里提取出
		if i == 0{
			a[1], a[2] = 200, 300
			fmt.Println(a) 	//输出[1 200 300]
		}
		a[i] = v + 100 		//v是复制对象里的元素[1, 2, 3]
	}
	fmt.Println(a)  		//输出[101, 102, 103]
}
package main

import "fmt"
/*
Golang中range的使用方法及注意事项
https://studygolang.com/articles/12958
 */

// 2. 使用range迭代遍历引用类型时，底层的数据不会被复制  (怎么理解????)
func main() {
	a := []int{1, 2, 3} //改成slice
	for i, v := range a {
		if i == 0 {
			a[1], a[2] = 200, 300
			fmt.Println(a) //[1 200 300]
		}
		a[i] = v + 100
	}
	fmt.Println(a)		//[101 300 400]
}
package main

import "fmt"

func main() {
	//range
	ch:=make(chan int ,3)
	ch<-1
	ch<-2
	ch<-3

	for value:=range ch{
		fmt.Print(value)
	}
	fmt.Println("Impossible to Here!")

	//输出：123 ,后会一直阻塞当前协程，如果在其他协程中调用了close(ch),那么就会跳出for range循环。这也就是for range的特别之处

}package main

import "fmt"

func main() {
	//range
	ch := make(chan int, 3)
	ch <- 1
	ch <- 2
	ch <- 3

	for {
		if value, ok := <-ch; ok {
			fmt.Println(value)
		} else {
			break //表示channel已经被关闭，退出循环
		}
	}
	fmt.Println("Impossible to Here!")

	//输出：123 ,后会一直阻塞当前协程，除非其他协程中调用了close(ch)。
}
package main

import "fmt"

func main() {
	slice := []int{0, 1, 2, 3}
	myMap := make(map[int]int)

	// 给map赋值
	for index, value := range slice {
		myMap[index] = value
	}
	fmt.Println("=====new map=====")
	prtMap(myMap)
}

func prtMap(myMap map[int]int) {
	for key, value := range myMap {
		fmt.Printf("map[%v]=%v\n", key, value)
	}
}package main

/*
学习-go语言坑之for range
https://www.cnblogs.com/hetonghai/p/6718250.html

------------- 还是没有理解哦！
 迭代过程中v，始终是同一个变量，只是值不同，当v变成切片最后一个元素的值时，也就输出了相同的值。

 */
import "fmt"

func main() {
	slice := []int{0, 1, 2, 3}
	myMap := make(map[int]*int)

	for index, value := range slice {
		// 每次打印出来的value始终是同一个地址！
		fmt.Println("value = ",&value)
		myMap[index] = &value
	}
	fmt.Println("=====new map=====")
	prtMap2(myMap)
}

func prtMap2(myMap map[int]*int) {
	for key, value := range myMap {
		fmt.Printf("map[%v]=%v\n", key, *value)
	}
}package main

import "fmt"

func main() {
	slice := []int{0, 1, 2, 3}
	myMap := make(map[int]*int)

	for index, value := range slice {
		num := value
		// 可见迭代过程中 value始终是同一个地址，而 num 每次地址都不同。
		fmt.Println("value = ", &value, "  num=", &num)

		myMap[index] = &num
	}
	fmt.Println("=====new map=====")
	prtMap3(myMap)
}

func prtMap3(myMap map[int]*int) {
	for key, value := range myMap {
		fmt.Printf("map[%v]=%v\n", key, *value)
	}
}
