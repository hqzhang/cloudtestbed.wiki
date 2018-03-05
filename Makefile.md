1.make for each item
```
LIST=hello world
all: hello world
	echo $^
$(SUBDIRS):
	gcc -o my $@.c
run:
	./my
````
2. make for each subdir
```
SUBDIRS := $(wildcard */.)
all: $(SUBDIRS)
$(SUBDIRS):
        $(MAKE) -C $@
.PHONY: all $(SUBDIRS)
```
3. universal makefile

[universal makefile](https://github.com/hqzhang/cloudtestbed/tree/master/makefile/cmake)

4. makefile advanced

[advanced makefile](https://github.com/hqzhang/cloudtestbed/tree/master/makefile/mkdemo)

5. maven compiler
```
write pom.xml file:
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                      http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.jenkov</groupId>
    <artifactId>hello-world</artifactId>
    <version>1.0.0</version>
</project>

write helloworld.java file into mkdir src/java/main/helloworld/
package helloworld;
public class HelloWorld {
        public static void main(String args[]){
                System.out.println("Hello World, Maven");
        }
}

compiling and running
mvn compile
java -cp target/classes helloworld.HelloWorld

mvn package
java -cp target/my-app-1.0-SNAPSHOT.jar helloworld.HelloWorld

```
6. gradle compiler
