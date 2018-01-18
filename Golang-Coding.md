```
package main
import "fmt"
//function def
func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}
// Here's a basic interface for geometric shapes.
type Shape interface {
    area() float64
}

type rect struct {
    width, height float64
}
type circle struct {
    radius float64
}

func (r rect) area() float64 {
    return r.width * r.height
}

func measure(g Shape) {
    fmt.Println(g)
    fmt.Println(g.area())
}
func reverse_words(s string) string {
    words := strings.Fields(s)  //string to array
    fmt.Println(words)
    for i, j := 0, len(words)-1; i < j; i, j = i+1, j-1 {
         words[i], words[j] = words[j], words[i]
    }
    return strings.Join(words, " ") //array to string
}

func main() {
    //show interface
    r := rect{width: 3, height: 4}
    measure(r)
    //show array vs slice
    var balance [10] int
    for i,num := range balance {
    fmt.Printf("number %d, %d\n", i,num)
   }  
    var numbers []int /* a slice of unspecified size */
    numbers = make([]int,5,5) /* a slice of length 5 and capacity 5*/
    numbers=append(numbers, 9)
    for i,num := range numbers {
    fmt.Printf("number %d, %d\n", i,num)
   }
    //start a go thread
   go say("world")
   say("hello")
   //channel communication
   ch := make(chan int)
}

```
# thread coding

# channal coding
```
ch <- v    // Send v to channel ch.
v := <-ch  // Receive from ch, and
           // assign value to v.
```
# web coding
# sentence reverse
```
package main
import ("fmt"
	"strings")
func reverse_words(s string) string {
	words := strings.Fields(s)
	for i, j := 0, len(words)-1; i < j; i, j = i+1, j-1 {
		words[i], words[j] = words[j], words[i]
	}
	return strings.Join(words, " ")
}
func main() {
	fmt.Println(reverse_words("one two three"))
}
```