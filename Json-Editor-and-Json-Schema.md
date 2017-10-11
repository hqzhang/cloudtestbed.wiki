
# How to describe json data use schema

```
json data map to schema
A = "key":"value"
B = "key":{A}
{ A,B  }  =>  {"type":"object", "properties":{A, B }    }
[ {A,B},{A,B } ]  =>  {"type":"array","items":{ "type":"object","properties":{A, B}}         }
[{   }]  = {{"type":"array", 
             "items":{ 
                 "type":"object", 
                 "properties":{} 
           }}        
 layout:
"type":"array",
"format":"tabs"/"table"

"type":"object",
"propertyOrder" : 1,
"format":"grid", 
"options": {"layout": "grid","grid_columns":3},
```
#how to load Json
```
def jsonEditorOptions = Boon.fromJson(/{
        disable_edit_json: true,
        disable_properties: true,
        no_additional_properties: true,
        disable_collapse: true,
        disable_array_add: true,
        disable_array_delete: true,
        disable_array_reorder: true,
        grid_columns:1,
        theme: "bootstrap3",
        iconlib:"fontawesome4",
        schema: {
            "title": "media fusion test",
             "type": "array",
             "format":"tabs",
              "items": {  
                    "headerTemplate":"{{self.channel}}",
                    "type": "object",
                    "format":"grid", "options": {"layout": "grid","grid_columns":1},
                    "properties":{
                        "channel":{ "type": "string","propertyOrder" : 1},
                        "confirm": { "type": "boolean" },
                        "manager":{
                             "title":${Images[0]},
                             "type": "object",
                                "format":"grid", "options": {"layout": "grid"},
                              "properties": {
                                     "name0": { "type": "string",  "propertyOrder" : 1  },
                                     "mofify0": { "type": "boolean",  "propertyOrder" : 2 },
                                     "verision0": { "type": "string", "enum":${dropdown[0]},  "propertyOrder" : 3     },
                               }
                    }
           }
       }
 },
        startval:[ {
            "channel":"myalpha",
            "confirm": false,
            "manager":{   
                     "name0" :${alNames[0]},  "mofify0" :false, "verision0":"hq"
                     }
        },{
            "channel":"mystale",
            "manager":{
                    "name0" :${alNames[0]},  "mofify0" :false, "verision0":"hq",
              }
        }]
}/);
```