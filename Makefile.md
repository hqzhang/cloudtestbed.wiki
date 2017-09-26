1.make for each item



2. make for each subdir
SUBDIRS := $(wildcard */.)
all: $(SUBDIRS)
$(SUBDIRS):
        $(MAKE) -C $@
.PHONY: all $(SUBDIRS)