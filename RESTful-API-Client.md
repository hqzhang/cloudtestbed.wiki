#RESTClient in Golang
```
func main() {
   logging.InitLogger(os.Stdout, os.Stdout, os.Stdout, os.Stderr)
   ksClient := restclient.NewrestClient("http://localhost:8888/hello")
   ksClient.DoRequest("")
}

package restclient
import (
        "bytes"
        "cto-github.cisco.com/appstate/logging"
//      "encoding/json"
        "errors"
        "fmt"
        "io/ioutil"
        "net/http"
)
type restClient struct {
        urlBase string
}
func NewrestClient(endpointURI string) *restClient {
        return &restClient{
                urlBase: endpointURI,
        }
}

func (ref *restClient) buildRequest(url string, request string) *http.Request {
        fmt.Printf("Restclient buildRequest: START")

        /*/
        json_req := make(map[string]*RestclientRequest)
        json_req["auth"] = Restclient_request
        json_req_final, err1 := json.Marshal(json_req)
        if err1 != nil {
                panic(err1)
        }
        */
        json_req_final := request
        logging.Info.Printf("Restclient json_req_final = %s\n", json_req_final)

        var request_str = []byte(json_req_final)
        req, err2 := http.NewRequest("POST", url, bytes.NewBuffer(request_str))
        if err2 != nil {
                panic(err2)
        }
        req.Header.Set("User-Agent", "python-Restclientclient")
        req.Header.Set("Accept", "application/json")
        req.Header.Set("Content-Type", "application/json")
        logging.Info.Printf("Restclient buildRequest: END")
        return req
}
func (ref *restClient) parseResponse(resp *http.Response) (int, string, error) {
        logging.Info.Printf("Restclient parseResponse: START")
        body, err3 := ioutil.ReadAll(resp.Body)
        if err3 != nil {
                panic(err3)
        }
        logging.Info.Println("response=%s\n", string(body) )
        /*var Restclient_response_access *RestclientResponseAccess
        err4 := json.Unmarshal(body, &Restclient_response_access)
        if err4 != nil {
                panic(err4)
        }
        Restclient_response := Restclient_response_access.RestclientResponse
        */
        logging.Info.Printf("Restclient parseResponse: END")
        return resp.StatusCode, "", nil
}

func (ref *restClient) DoRequest(request string) (string, error) {
        logging.Info.Printf("Restclient Authenticate: START")
        url := ref.urlBase
        auth_req := ref.buildRequest(url, request)

        client := &http.Client{}
        resp, err5 := client.Do(auth_req)
        if err5 != nil {
                panic(err5)
        }
        defer resp.Body.Close()
        if resp.StatusCode == 200 || resp.StatusCode == 203 {
                _, Restclient_response, _ := ref.parseResponse(resp)
                logging.Info.Printf("\nRestclient PARSED response = |%s|\n\n", Restclient_response)
                return Restclient_response, nil
        }
        var str string
        switch resp.StatusCode {
        case 401:str = "Unauthorized"
        case 400:str = "BadRequest"
        case 403:str = "Forbidden"
        case 404:str = "ItemNotFound"
        case 405:str = "BadMethod"
        case 503:str = "ServiceUnavailable"
        case 413:str = "OverLimit"
        }
        err_msg := fmt.Sprintf("Restclient Authenticate: Restclient responded %d:%s", resp.StatusCode, str)
        return "", errors.New(err_msg)
}
```