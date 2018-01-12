```
package main
import (
    "fmt"
    "net/http"
    "io/ioutil"
    "bytes"
    )
func main() {
    url := "http://localhost:8080/nettypes/bridge/nat"
    fmt.Println("URL:>", url)

    var jsonStr = []byte(`{"title":"Buy cheese and bread for breakfast."}`)
    req, err := http.NewRequest("POST", url, bytes.NewBuffer(jsonStr))
    req.Header.Set("X-Custom-Header", "myvalue")
    req.Header.Set("Content-Type", "application/json")

    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    fmt.Println("response Status:", resp.Status)
    fmt.Println("response Headers:", resp.Header)
    body, _ := ioutil.ReadAll(resp.Body)
    fmt.Println("response Body:", string(body))
}
```
```
import (
    "encoding/json"
    "log"
    "net/http"
    "io/ioutil"
)

type test_struct struct {
    Test string
}

func test(rw http.ResponseWriter, req *http.Request) {
    log.Println("enter handle()....")
    body, err := ioutil.ReadAll(req.Body)
    if err != nil {
        panic(err)
    }
    log.Println("body:"+string(body))
    var t test_struct
    err = json.Unmarshal(body, &t)
    if err != nil {
         panic(err)
    }
    log.Println(t.Test)
    //send back
    fmt.Fprintf(rw, "I received your message..."+string(body) )
}

func main() {
    http.HandleFunc("/test", test)
    log.Fatal(http.ListenAndServe(":8090",nil))
}

```