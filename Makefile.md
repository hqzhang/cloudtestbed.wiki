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