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
3. makefie for anyproject
[makefile](https://github.com/hqzhang/cloudtestbed/tree/master/cmake)