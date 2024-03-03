## Overall
```
            choice( name: 'Soltail', description: '', choices: [ brch,jobstr,repo] ),
            booleanParam(name: 'initMenu', defaultValue: false, description: 'set for init menu'),
            string(name: 'DEPLOY', defaultValue: 'staging', description: ''),
            choice( name: 'Config', description: '', choices: menu.getFileList('solution',wksp) ),

            [$class: 'DynamicReferenceParameter', choiceType: 'ET_FORMATTED_HTML', omitValueField: false, 
                    name: 'Components', randomName: 'choice-parameter-138673186839723', referencedParameters: 'Config', 
                    script: [$class: 'GroovyScript', fallbackScript: [classpath: [], oldScript: '', sandbox: false, script: ''],
                    script: [classpath: [], oldScript: '', sandbox: false, 
                              script: menu.getContent100('Config' ,wksp,repo,brch )]] ],

            [$class: 'DynamicReferenceParameter', choiceType: 'ET_FORMATTED_HTML', omitValueField: false, 
                    name: 'Component', randomName: 'choice-parameter-138673186839723', referencedParameters: 'Config', 
                    script: [$class: 'GroovyScript', fallbackScript: [classpath: [], oldScript: '', sandbox: false, script: ''],
                    script: [classpath: [], oldScript: '', sandbox: false, 
                    script: menu.getContent('Config' ,wksp,repo,brch )]] ],

            [$class: 'DynamicReferenceParameter', choiceType: 'ET_FORMATTED_HTML',  omitValueField: false, 
                    name: 'ConfigBuackup',randomName: 'choice-parameter-138673186839723', referencedParameters: 'Config', 
                    script: [$class: 'GroovyScript', fallbackScript: [classpath: [], oldScript: '', sandbox: false, script: ''],
                    script: [classpath: [], oldScript: '', sandbox: false, 
                    script: menu.getString('Config')]] ],
```