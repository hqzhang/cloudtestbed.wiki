#create file myfirst.js
```
var http = require('http');  //import http as http
var formidable = require('formidable'); //import formidable as formidable
var fs = require('fs');                    //import fs module as fs

http.createServer(function (req, res) {
  if (req.url == '/fileupload') {
    var form = new formidable.IncomingForm(); // provide file choice
    form.parse(req, function (err, fields, files) {
      var oldpath = files.filetoupload.path;    //provide file path
      var newpath = '/Users/hongqizhang/' + files.filetoupload.name; //destination file
      fs.rename(oldpath, newpath, function (err) {
        if (err) throw err;
        res.write('File uploaded and moved!');  
        res.end();
      });
 });
  } else {
    res.writeHead(200, {'Content-Type': 'text/html'});  //provide html to client
    res.write('<form action="fileupload" method="post" enctype="multipart/form-data">');
    res.write('<input type="file" name="filetoupload"><br>');
    res.write('<input type="submit">');
    res.write('</form>');
    return res.end();
  }
}).listen(8088);      //listen port 8088
```
# run the nodejs server
```
node myfirst.js
```