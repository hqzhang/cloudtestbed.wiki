#Compare with Gcc and Java
```
1)compile
gcc -C main.c
javac -cp ./src/main/java  ./src/main/java/com/exec/one/*.java ./src/main/java/com/exec/one/**/*.java -d ./out/
2) package
gcc  -Wall main.c -o main -lCPPfile //-Idir for header files . -Ldir for search dir
jar 
2)link and package

```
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
Main-Class: com.exec.one.Main

2. Compile the Code and pacakge and run
1) compile 
javac -cp ./src/main/java  ./src/main/java/com/exec/one/*.java ./src/main/java/com/exec/one/**/*.java -d ./out/
2) package
 jar cvfm ExecutableOne.jar src/main/resources/META-INF/MANIFEST.MF -C ./out/ .
3) execute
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
import com.google.common.hash.Hashing;
import java.nio.charset.StandardCharsets;
public class Main {
    public static void main(String[] args){
        System.out.println("Executable-Two Main");
        MagicService service = new MagicService();
        System.out.println("MagicService from Executable-ONE");
        System.out.println("MESSAGE: " + service.getMessage());
        String ssn="999-99-999";
        String dob="02/03/1966";
        System.out.println(generateHashed(ssn,dob));
    }
    public static String generateHashed(String ssn, String dob) {
        String sum=ssn+dob;
        final String hash = Hashing.sha256()
                            .hashString(sum, StandardCharsets.UTF_8).toString();
        return hash;
   }
}
   3) add manifest.mf
Manifest-Version: 1.0                                                                                                                                                                  
Class-Path: libs/ExecutableOne.jar libs/guava-20.0.jar                                                                                                                                                                       
Main-Class: com.exec.two.App

4. Compile , package and run the code
1) compile
mkdir out
javac -cp ./src/main/java:./libs/* ./src/main/java/com/exec/two/*.java -d ./out/
2) package
cp -r libs out/
jar cvfm ExecutableTwo.jar ./src/main/resources/META-INF/MANIFEST.MF -C ./out/ .
3) execute
java -jar ExecutableTwo.jar
```



