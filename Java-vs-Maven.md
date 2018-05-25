# Maven Neccessary Plugins
https://github.com/rchernanko/args4j-maven-example

#Compare with Gcc and Java
```
1)compile
gcc -C main.c
javac -cp ./src/main/java  ./src/main/java/com/exec/one/*.java ./src/main/java/com/exec/one/**/*.java -d ./out/
2) copy necessary files into ./out for java

3) Link or package
gcc  -Wall main.c -o main -llib //-Idir for headerfiles . -Llibdir for search dir
jar jar cvfm ExecutableOne.jar src/main/resources/META-INF/MANIFEST.MF -C ./out/ .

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
2) copy necessary files into ./out

3) tar a package
   jar cvfm ExecutableOne.jar src/main/resources/META-INF/MANIFEST.MF -C ./out/ .
4) run/execute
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
#Using Maven to do the same thing
```
<project>
 <modelVersion>4.0.0</modelVersion>
 <groupId>localdomain.localhost.tutorial</groupId>
 <artifactId>java-archive</artifactId>
 <version>1.0-SNAPSHOT</version>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <jdk.version>1.8</jdk.version>
        <commons-lang3.version>3.7</commons-lang3.version>
        <lombok.version>1.16.20</lombok.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.11</version>
            <scope>test</scope>
        </dependency>
        <!-- Google Guava -->
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>20.0</version>
        </dependency>
        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.16.20</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                 <groupId>org.apache.maven.plugins</groupId>
                 <artifactId>maven-dependency-plugin</artifactId>
                 <executions>
                    <execution>
                      <id>copy-dependencies</id>
                      <phase>prepare-package</phase>
                        <goals>
                           <goal>copy-dependencies</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>${project.build.directory}/classes/lib</outputDirectory>
                            <overWriteReleases>false</overWriteReleases>
                            <overWriteSnapshots>false</overWriteSnapshots>
                            <overWriteIfNewer>true</overWriteIfNewer>
                        </configuration>
                      </execution>
                  </executions>
             </plugin>
             <plugin>
                 <groupId>org.apache.maven.plugins</groupId>
                 <artifactId>maven-jar-plugin</artifactId>
                 <configuration>
                     <archive>
                         <manifest>
                              <addClasspath>true</addClasspath>
                              <classpathPrefix>lib</classpathPrefix>
                              <!-- Jar file entry point -->
                              <mainClass>com.mycompany.api.utilities.sharedUtils</mainClass>
                         </manifest>
                      </archive>
                 </configuration>
             </plugin>
        </plugins>
    </build>
</project>

```


