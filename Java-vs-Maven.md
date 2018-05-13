#Play Java using CLI
```
1. Create Project with pom.xml
   0)mvn archetype:generate -DgroupId=com.exec.one     \
                       -DartifactId=my-main       \
                       -DarchetypeArtifactId=maven-archetype-quickstart   \
                       -DinteractiveMode=false

   1).add App.java
package com.exec.one;                                                                                                                                                                  
import com.exec.one.service.MagicService;                                                                                                                                              
public class App {                                                                                                                                                                    
    public static void main(String[] args){                                                                                                                                            
        System.out.println("Main Class Start");                                                                                                                                        
        MagicService service = new MagicService();                                                                                                                                     
        System.out.println("MESSAGE : " + service.getMessage());                                                                                                                       
     }                                                                                                                                                                                  
}
   2) add service/MagicService.java
 package com.exec.one.service;                                                                                                                                                          
public class MagicService {                                                                                                                                                            
  private final String message;                                                                                                                                                      
    public MagicService(){                                                                                                                                                             
        this.message = "Magic Message";                                                                                                                                                
    }                                                                                                                                                                                  
    public String getMessage(){                                                                                                                                                        
         return message;                                                                                                                                                                
    }                                                                                                                                                                                  
} 
3) add manifest.mf
Manifest-Version: 1.0                                                                                                                                                                  
Class-Path: .                                                                                                                                                                          
Main-Class: com.exec.one.App

2. Compile the Code and pacakge and run
javac -cp ./src/main/java  ./src/main/java/com/exec/one/*.java ./src/main/java/com/exec/one/**/*.java -d ./out/
jar cvfm ExecutableOne.jar ./src/main/resources/META-INF/MANIFEST.MF -C ./out/ .
java -jar ExecutableOne.jar

3. Use the Jar as Libray
   0)mvn archetype:generate -DgroupId=com.exec.two     \
                       -DartifactId=my-main       \
                       -DarchetypeArtifactId=maven-archetype-quickstart   \
                       -DinteractiveMode=false
   1) add ExecutableOne.jar under out/libs
   2) add com.exec.two.App.java
  package com.exec.two;                                                                                                                                                                  
import com.exec.one.service.MagicService;                                                                                                                                              
public class App {                                                                                                                                                                    
    public static void main(String[] args){                                                                                                                                            
        System.out.println("Executable-Two Main");                                                                                                                                     
        MagicService service = new MagicService();                                                                                                                                     
        System.out.println("MagicService from Executable-ONE");                                                                                                                        
        System.out.println("MESSAGE: " + service.getMessage());                                                                                                                        
     }                                                                                                                                                                                  
}
   3) add manifest.mf
Manifest-Version: 1.0                                                                                                                                                                  
Class-Path: lib/ExecutableOne.jar                                                                                                                                                                         
Main-Class: com.exec.two.App

4. Compile , package and run the code
javac -cp ./src/main/java:./libs/ExecutableOne.jar ./src/main/java/com/exec/two/*.java -d ./out/
jar cvfm ExecutableTwo.jar META-INF/MANIFEST.MF -C ./out/ .
java -jar ExecutableTwo.jar
```



