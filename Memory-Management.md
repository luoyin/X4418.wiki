##memory pool##
source/library/malloc.c (line 8)
~~~C
static char heap[SZ_128M] __attribute__((__used__, __section__(".heap")));
static void * __pool;
~~~

###Functions###
####malloc_init####