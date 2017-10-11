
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
"format":"tabs"/"table"/ "select",/"checkbox"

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
                        "entity0":{
                             "title":"givename",
                             "type": "object",
                                "format":"grid", "options": {"layout": "grid"},
                              "properties": {
                                     "name": { "type": "string",  "propertyOrder" : 1  },
                                     "age": {  "type": "integer",  "propertyOrder" : 2 },
                                     "sex": {  "type": "string", "enum":[male","female"]},  "propertyOrder" : 3     },
                                     "confirm": {  "type": "boolean",  "propertyOrder" : 4 },
                               }
                    }
           }
       }
 },
        startval:[ {
            "channel":"myalpha",
            "confirm": false,
            "entity0":{   
                     "name" :"John",  "age" :26, "sex":"male","confirm":true
                     }
        },{
            "channel":"mystale",
            "manager":{
                    "name" :"Susan",  "age" :38, "sex":"female","confirm":true
              }
        }]
}/);
```