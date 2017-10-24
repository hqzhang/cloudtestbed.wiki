# Static Loading libary
```
gcc -c -Wall -Werror -fpic foo.c
gcc -shared -o libfoo.so foo.o
gcc -L/home/hongqi/sharelib -Wall -o test main.c -lfoo -lpthread
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/hongqi/sharelib
./test
//foo.c
#include <stdio.h>
void foo(void)   
    puts("Hello, I'm a shared library");
}
//foo.h
#ifndef foo_h__
#define foo_h__
extern void foo(void);
#endif
//main.c
#include “foo.h”
int main(){
    foo();
}
```
# Dynamic Loading library
```
gcc -c -Wall -Werror -fpic foo.c
gcc -shared -o libfoo.so foo.o
#gcc -L/home/hongqi/sharelib -Wall -o test main.c -lfoo
gcc -o test main.c -ldl
./test
//foo.c
//foo.h
//main.c 
        #include <stdlib.h>
    #include <stdio.h>
    #include <dlfcn.h>

    int main(int argc, char **argv) {
        void *handle;
        void (*foofunc)();
        char *error;
        printf("open the shared library\n");
        handle = dlopen ("/home/hongqi/shareld/libfoo.so", RTLD_LAZY);
        if (!handle) {
            fputs (dlerror(), stderr);
            exit(1);
        }
        printf("get symbol of foo function\n");
        foofunc = dlsym(handle, "foo");
        if ((error = dlerror()) != NULL)  {
            fputs(error, stderr);
            exit(1);
        }
        printf("run the foo function\n");
         (*foofunc)();
        dlclose(handle);
}
```
