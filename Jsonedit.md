<!DOCTYPE html>
<!-- saved from url=(0063)https://rawgit.com/jdorn/json-editor/master/examples/basic.html -->
<html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <title>JSON Editor Example1111</title>
    <script src="https://rawgit.com/jdorn/json-editor/master/dist/jsoneditor.js" ></script>
  </head>
  <body>
    <h1>Basic JSON Editor Example222</h1>
    
    <div id="editor_holder"><div data-schemaid="root" data-schematype="object" data-schemapath="root" style="position: relative;"><h3><span>Car</span><div style="display: inline-block; margin-left: 10px; font-size: 0.8em; vertical-align: middle;"><button type="button" class=" json-editor-btn-collapse ">Collapse</button></div><div style="display: inline-block; margin-left: 10px; font-size: 0.8em; vertical-align: middle;"><button type="button" class=" json-editor-btn-edit ">Edit JSON</button><div style="background-color: white; border: 1px solid black; box-shadow: black 3px 3px; position: absolute; z-index: 10; display: none;"><textarea style="width: 300px; height: 170px; box-sizing: border-box; display: block;"></textarea><button type="button" class=" json-editor-btn-save ">Save</button><button type="button" class=" json-editor-btn-cancel ">Cancel</button></div></div><div style="display: inline-block; margin-left: 10px; font-size: 0.8em; vertical-align: middle;"><button type="button" class=" json-editor-btn-edit ">Object Properties</button><div style="background-color: white; border: 1px solid black; box-shadow: black 3px 3px; position: absolute; z-index: 10; display: none;"><div class="property-selector" style="width: 295px; max-height: 160px; padding: 5px 0px 5px 5px; overflow-y: auto; overflow-x: hidden;"><div class="form-control" style="margin-top: 0px; padding-top: 0px; margin-bottom: 0px; padding-bottom: 0px; height: auto;"><label style="display: block; margin-bottom: 3px; font-weight: normal;"><input type="checkbox" style="display: inline-block; width: auto;">make</label></div><div class="form-control" style="margin-top: 0px; padding-top: 0px; margin-bottom: 0px; padding-bottom: 0px; height: auto;"><label style="display: block; margin-bottom: 3px; font-weight: normal;"><input type="checkbox" style="display: inline-block; width: auto;">model</label></div><div class="form-control" style="margin-top: 0px; padding-top: 0px; margin-bottom: 0px; padding-bottom: 0px; height: auto;"><label style="display: block; margin-bottom: 3px; font-weight: normal;"><input type="checkbox" style="display: inline-block; width: auto;">year</label></div></div><input type="text" placeholder="Property name..." style="width: 220px; margin-bottom: 0px; display: inline-block;"><button type="button" class=" json-editor-btn-add ">add</button><div style="clear: both;"></div></div></div></h3><div style="display: none;"></div><div style="padding: 5px; margin: 5px; border: 1px solid rgb(221, 221, 221); border-radius: 3px;"><div><div><div class="row"><div data-schematype="string" data-schemapath="root.make"><div class="form-control"><label style="display: block; margin-bottom: 3px; font-weight: bold;">make</label><select name="root[make]"><option value="undefined"> </option><option value="Toyota">Toyota</option><option value="BMW">BMW</option><option value="Honda">Honda</option><option value="Ford">Ford</option><option value="Chevy">Chevy</option><option value="VW">VW</option></select></div><div></div></div></div><div class="row"><div data-schematype="string" data-schemapath="root.model"><div class="form-control"><label style="display: block; margin-bottom: 3px; font-weight: bold;">model</label><input type="text" name="root[model]"></div><div></div></div></div><div class="row"><div data-schematype="integer" data-schemapath="root.year"><div class="form-control"><label style="display: block; margin-bottom: 3px; font-weight: bold;">year</label><select name="root[year]"><option value="undefined"> </option><option value="1995">1995</option><option value="1996">1996</option><option value="1997">1997</option><option value="1998">1998</option><option value="1999">1999</option><option value="2000">2000</option><option value="2001">2001</option><option value="2002">2002</option><option value="2003">2003</option><option value="2004">2004</option><option value="2005">2005</option><option value="2006">2006</option><option value="2007">2007</option><option value="2008">2008</option><option value="2009">2009</option><option value="2010">2010</option><option value="2011">2011</option><option value="2012">2012</option><option value="2013">2013</option><option value="2014">2014</option></select></div><div></div></div></div></div></div></div><div></div></div></div>
    <button id="submit">Submit (console.log)</button>
    
    <script>
      // Initialize the editor with a JSON schema
      var editor = new JSONEditor(document.getElementById('editor_holder'),{
        schema: {
          type: "object",
          title: "Car",
          properties: {
            make: {
              type: "string",
              enum: [
                "Toyota",
                "BMW",
                "Honda",
                "Ford",
                "Chevy",
                "VW"
              ]
            },
            model: {
              type: "string",
			  default: "corolla"
            },
            year: {
              type: "integer",
              enum: [
                2110,2111,2112,2113,2114
              ],
              default: 2110
            }
          }
        }
      });
      
      // Hook up the submit button to log to the console
      document.getElementById('submit').addEventListener('click',function() {
        // Get the value from the editor
        console.log(editor.getValue());
      });
    </script>
  

</body></html>