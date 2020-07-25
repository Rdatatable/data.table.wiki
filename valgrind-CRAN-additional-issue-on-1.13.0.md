Appears now on CRAN. Search the output for `data.table/src` for the relevant line numbers.

https://www.stats.ox.ac.uk/pub/bdr/memtests/valgrind/data.table/00check.log

```
* using log directory ‘/data/blackswan/ripley/R/packages/tests-vg/data.table.Rcheck’
* using R Under development (unstable) (2020-07-22 r78896)
* using platform: x86_64-pc-linux-gnu (64-bit)
* using session charset: UTF-8
* using options ‘--use-valgrind --no-stop-on-test-error’
* checking for file ‘data.table/DESCRIPTION’ ... OK
* this is package ‘data.table’ version ‘1.13.0’
* checking package dependencies ... OK
* checking if this is a source package ... OK
* checking if there is a namespace ... OK
* checking for hidden files and directories ... OK
* checking for portable file names ... OK
* checking whether package ‘data.table’ can be installed ... [24s/23s] OK
* checking package directory ... OK
* checking whether the package can be loaded ... OK
* checking whether the package can be loaded with stated dependencies ... OK
* checking whether the package can be unloaded cleanly ... OK
* checking whether the namespace can be loaded with stated dependencies ... OK
* checking whether the namespace can be unloaded cleanly ... OK
* checking loading without being on the library search path ... OK
* checking compiled code ... OK
* checking installed files from ‘inst/doc’ ... OK
* checking files in ‘vignettes’ ... OK
* checking examples ... [123s/123s] OK
* checking tests ... [69m/69m] ERROR
  Running ‘autoprint.R’ [22s/23s]
  Comparing ‘autoprint.Rout’ to ‘autoprint.Rout.save’ ...1,5d0
< ==2944788== Memcheck, a memory error detector
< ==2944788== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
< ==2944788== Using Valgrind-3.16.0 and LibVEX; rerun with -h for copyright info
< ==2944788== Command: /data/blackswan/ripley/R/R-devel-vg/bin/exec/R -f autoprint.R --restore --save --no-readline --vanilla
< ==2944788== 
111,129d105
< > proc.time()
<    user  system elapsed 
<  20.953   0.213  20.249 
< ==2944788== 
< ==2944788== HEAP SUMMARY:
< ==2944788==     in use at exit: 58,712,515 bytes in 10,850 blocks
< ==2944788==   total heap usage: 29,038 allocs, 18,188 frees, 90,619,162 bytes allocated
< ==2944788== 
< ==2944788== LEAK SUMMARY:
< ==2944788==    definitely lost: 0 bytes in 0 blocks
< ==2944788==    indirectly lost: 0 bytes in 0 blocks
< ==2944788==      possibly lost: 0 bytes in 0 blocks
< ==2944788==    still reachable: 58,712,515 bytes in 10,850 blocks
< ==2944788==         suppressed: 0 bytes in 0 blocks
< ==2944788== Reachable blocks (those to which a pointer was found) are not shown.
< ==2944788== To see them, rerun with: --leak-check=full --show-leak-kinds=all
< ==2944788== 
< ==2944788== For lists of detected and suppressed errors, rerun with: -s
< ==2944788== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
  Running ‘froll.R’ [15m/15m]
  Running ‘knitr.R’ [26s/26s]
  Comparing ‘knitr.Rout’ to ‘knitr.Rout.save’ ...1,5d0
< ==3043954== Memcheck, a memory error detector
< ==3043954== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
< ==3043954== Using Valgrind-3.16.0 and LibVEX; rerun with -h for copyright info
< ==3043954== Command: /data/blackswan/ripley/R/R-devel-vg/bin/exec/R -f knitr.R --restore --save --no-readline --vanilla
< ==3043954== 
56,328d50
< > proc.time()
<    user  system elapsed 
<  24.524   0.243  23.737 
< ==3043954== 
< ==3043954== HEAP SUMMARY:
< ==3043954==     in use at exit: 62,773,461 bytes in 12,411 blocks
< ==3043954==   total heap usage: 41,281 allocs, 28,870 frees, 110,240,826 bytes allocated
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 102 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138F56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EF5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 103 of 1,905
< ==3043954==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
< ==3043954==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
< ==3043954==    by 0x171BBA2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138EDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EF5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 104 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138F56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EFC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 105 of 1,905
< ==3043954==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
< ==3043954==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
< ==3043954==    by 0x171BBA2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138EDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EFC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 106 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138F56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712894F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 107 of 1,905
< ==3043954==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
< ==3043954==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
< ==3043954==    by 0x171BBA2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138EDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712894F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 108 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138F56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x171237EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 16 bytes in 1 blocks are possibly lost in loss record 109 of 1,905
< ==3043954==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
< ==3043954==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
< ==3043954==    by 0x171BBA2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17138EDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x171237EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 96 bytes in 1 blocks are possibly lost in loss record 260 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713836E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711804E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x4EB639B: dlopen_doit (in /usr/lib64/libdl-2.31.so)
< ==3043954== 
< ==3043954== 96 bytes in 1 blocks are possibly lost in loss record 261 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713836E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EF5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 96 bytes in 1 blocks are possibly lost in loss record 262 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713836E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EFC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 96 bytes in 1 blocks are possibly lost in loss record 263 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713836E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712894F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 96 bytes in 1 blocks are possibly lost in loss record 264 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713836E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C5C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x171237EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== 132 bytes in 1 blocks are possibly lost in loss record 269 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17139294: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EF5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 132 bytes in 1 blocks are possibly lost in loss record 270 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17139294: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711EFC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 148 bytes in 1 blocks are possibly lost in loss record 274 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x1713909A: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712894F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 148 bytes in 1 blocks are possibly lost in loss record 275 of 1,905
< ==3043954==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
< ==3043954==    by 0x171BB9D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x1713909A: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x171237EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x17118136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
< ==3043954== 
< ==3043954== 184 bytes in 1 blocks are possibly lost in loss record 283 of 1,905
< ==3043954==    at 0x483CCE8: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
< ==3043954==    by 0x171BBA2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
< ==3043954==    by 0x17137C04: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1713C87C: g_type_register_static (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712A612: g_param_type_register_static (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1712D0DA: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x1711813B: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
< ==3043954==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
< ==3043954==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
< ==3043954== 
< ==3043954== LEAK SUMMARY:
< ==3043954==    definitely lost: 0 bytes in 0 blocks
< ==3043954==    indirectly lost: 0 bytes in 0 blocks
< ==3043954==      possibly lost: 1,352 bytes in 18 blocks
< ==3043954==    still reachable: 62,772,109 bytes in 12,393 blocks
< ==3043954==                       of which reachable via heuristic:
< ==3043954==                         newarray           : 1,536 bytes in 16 blocks
< ==3043954==         suppressed: 0 bytes in 0 blocks
< ==3043954== Reachable blocks (those to which a pointer was found) are not shown.
< ==3043954== To see them, rerun with: --leak-check=full --show-leak-kinds=all
< ==3043954== 
< ==3043954== For lists of detected and suppressed errors, rerun with: -s
< ==3043954== ERROR SUMMARY: 18 errors from 18 contexts (suppressed: 0 from 0)
  Running ‘main.R’ [51m/51m]
  Running ‘nafill.R’ [58s/58s]
  Running ‘other.R’ [19s/19s]
  Running ‘types.R’ [23s/23s]
Running the tests in ‘tests/froll.R’ failed.
Complete output:
  > require(data.table)
  Loading required package: data.table
  > test.data.table(script="froll.Rraw")
  getDTthreads(verbose=TRUE):
    omp_get_num_procs()            32
    R_DATATABLE_NUM_PROCS_PERCENT  unset (default 50)
    R_DATATABLE_NUM_THREADS        unset
    R_DATATABLE_THROTTLE           unset (default 1024)
    omp_get_thread_limit()         2
    omp_get_max_threads()          32
    OMP_THREAD_LIMIT               2
    OMP_NUM_THREADS                unset
    RestoreAfterFork               true
    data.table is using 2 threads with throttle==1024. See ?setDTthreads.
  test.data.table() running: /data/blackswan/ripley/R/packages/tests-vg/data.table.Rcheck/data.table/tests/froll.Rraw.bz2 
  Test 6000.041 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA  NA NaN NaN 2.0 2.5 NaN NaN
  
  [[2]]
  [1]   NA   NA  NaN  NaN 1.50 1.75 2.00  NaN
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA  NA  NA  NA 2.0 2.5  NA  NA
  
  [[2]]
  [1]   NA   NA   NA   NA 1.50 1.75 2.00   NA
  
  Test 6000.045 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA NaN NaN 2.0 2.5 NaN NaN  NA
  
  [[2]]
  [1]   NA  NaN  NaN 1.50 1.75 2.00  NaN   NA
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA  NA  NA 2.0 2.5  NA  NA  NA
  
  [[2]]
  [1]   NA   NA   NA 1.50 1.75 2.00   NA   NA
  
  Test 6000.049 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]   NA  NaN  NaN 2.25  NaN  NaN   NA   NA
  
  [[2]]
  [1]    NA   NaN   NaN 1.625 1.875   NaN    NA    NA
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]   NA   NA   NA 2.25   NA   NA   NA   NA
  
  [[2]]
  [1]    NA    NA    NA 1.625 1.875    NA    NA    NA
  
  Test 6000.053 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA NaN NaN 2.0 2.5 NaN NaN NaN  NA
  
  [[2]]
  [1]   NA  NaN  NaN 1.50 1.75 2.00  NaN  NaN   NA
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA  NA  NA 2.0 2.5  NA  NA  NA  NA
  
  [[2]]
  [1]   NA   NA   NA 1.50 1.75 2.00   NA   NA   NA
  
  Test 6000.057 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]   NA  NaN  NaN 2.25  NaN  NaN  NaN   NA   NA
  
  [[2]]
  [1]    NA   NaN   NaN 1.625 1.875   NaN   NaN    NA    NA
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]   NA   NA   NA 2.25   NA   NA   NA   NA   NA
  
  [[2]]
  [1]    NA    NA    NA 1.625 1.875    NA    NA    NA    NA
  
  Test 6000.061 ran without errors but failed check that x equals y:
  > x = ans2 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1] NaN NaN 2.0 2.5 NaN NaN  NA  NA
  
  [[2]]
  [1]  NaN  NaN 1.50 1.75 2.00  NaN   NA   NA
  
  > y = expected 
  First 2 of 2 (type 'list'): 
  [[1]]
  [1]  NA  NA 2.0 2.5  NA  NA  NA  NA
  
  [[2]]
  [1]   NA   NA 1.50 1.75 2.00   NA   NA   NA
  
  Test 6000.065 ran without errors but failed check that x equals y:
  > x = ans2 
  First 4 of 4 (type 'list'): 
  [[1]]
  [1]   NA  NaN  NaN 1.75  NaN  NaN
  
  [[2]]
  [1]  NA  NA NaN NaN NaN NaN
  
  [[3]]
  [1]    NA 0.875 1.125   NaN   NaN   NaN
  
  [[4]]
  [1]  NA  NA   1 NaN NaN NaN
  
  > y = expected 
  First 4 of 4 (type 'list'): 
  [[1]]
  [1]   NA   NA   NA 1.75   NA   NA
  
  [[2]]
  [1] NA NA NA NA NA NA
  
  [[3]]
  [1]    NA 0.875 1.125    NA    NA    NA
  
  [[4]]
  [1] NA NA  1 NA NA NA
  
  
  Fri Jul 24 16:42:54 2020  endian==little, sizeof(long double)==16, sizeof(pointer)==8, TZ==unset, Sys.timezone()=='Europe/London', Sys.getlocale()=='LC_CTYPE=en_GB.UTF-8;LC_NUMERIC=C;LC_TIME=en_GB.UTF-8;LC_COLLATE=C;LC_MONETARY=en_GB.UTF-8;LC_MESSAGES=en_GB.UTF-8;LC_PAPER=en_GB.UTF-8;LC_NAME=C;LC_ADDRESS=C;LC_TELEPHONE=C;LC_MEASUREMENT=en_GB.UTF-8;LC_IDENTIFICATION=C', l10n_info()=='MBCS=TRUE; UTF-8=TRUE; Latin-1=FALSE', getDTthreads()=='omp_get_num_procs()==32; R_DATATABLE_NUM_PROCS_PERCENT==unset (default 50); R_DATATABLE_NUM_THREADS==unset; R_DATATABLE_THROTTLE==unset (default 1024); omp_get_thread_limit()==2; omp_get_max_threads()==32; OMP_THREAD_LIMIT==2; OMP_NUM_THREADS==unset; RestoreAfterFork==true; data.table is using 2 threads with throttle==1024. See ?setDTthreads.'
  Error in test.data.table(script = "froll.Rraw") : 
    7 errors out of 1169. Search tests/froll.Rraw.bz2 for test numbers: 6000.041, 6000.045, 6000.049, 6000.053, 6000.057, 6000.061, 6000.065.
  Execution halted
  ==2944828== 
  ==2944828== HEAP SUMMARY:
  ==2944828==     in use at exit: 82,175,765 bytes in 17,200 blocks
  ==2944828==   total heap usage: 4,914,523 allocs, 4,897,323 frees, 2,024,483,788 bytes allocated
  ==2944828== 
  ==2944828== 352 bytes in 1 blocks are possibly lost in loss record 86 of 1,669
  ==2944828==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==2944828==    by 0x401456A: _dl_allocate_tls (in /usr/lib64/ld-2.31.so)
  ==2944828==    by 0x53F612E: pthread_create@@GLIBC_2.2.5 (in /usr/lib64/libpthread-2.31.so)
  ==2944828==    by 0x53C542A: ??? (in /usr/lib64/libgomp.so.1.0.0)
  ==2944828==    by 0x53BCF40: GOMP_parallel (in /usr/lib64/libgomp.so.1.0.0)
  ==2944828==    by 0x162E9F92: frollfunR (packages/tests-vg/data.table/src/frollR.c:202)
  ==2944828==    by 0x49CC67: R_doDotCall (svn/R-devel/src/main/dotcode.c:634)
  ==2944828==    by 0x4D992D: bcEval (svn/R-devel/src/main/eval.c:7670)
  ==2944828==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==2944828==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==2944828==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==2944828==    by 0x4DEBDD: bcEval (svn/R-devel/src/main/eval.c:7082)
  ==2944828== 
  ==2944828== LEAK SUMMARY:
  ==2944828==    definitely lost: 0 bytes in 0 blocks
  ==2944828==    indirectly lost: 0 bytes in 0 blocks
  ==2944828==      possibly lost: 352 bytes in 1 blocks
  ==2944828==    still reachable: 82,175,413 bytes in 17,199 blocks
  ==2944828==         suppressed: 0 bytes in 0 blocks
  ==2944828== Reachable blocks (those to which a pointer was found) are not shown.
  ==2944828== To see them, rerun with: --leak-check=full --show-leak-kinds=all
  ==2944828== 
  ==2944828== For lists of detected and suppressed errors, rerun with: -s
  ==2944828== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
Running the tests in ‘tests/main.R’ failed.
Complete output:
  > require(data.table)
  Loading required package: data.table
  > 
  > test.data.table()  # runs the main test suite of 5,000+ tests in /inst/tests/tests.Rraw
  getDTthreads(verbose=TRUE):
    omp_get_num_procs()            32
    R_DATATABLE_NUM_PROCS_PERCENT  unset (default 50)
    R_DATATABLE_NUM_THREADS        unset
    R_DATATABLE_THROTTLE           unset (default 1024)
    omp_get_thread_limit()         2
    omp_get_max_threads()          32
    OMP_THREAD_LIMIT               2
    OMP_NUM_THREADS                unset
    RestoreAfterFork               true
    data.table is using 2 threads with throttle==1024. See ?setDTthreads.
  test.data.table() running: /data/blackswan/ripley/R/packages/tests-vg/data.table.Rcheck/data.table/tests/tests.Rraw.bz2 
  Test 1262 ran without errors but failed check that x equals y:
  > x = length(unique(c(1.23456789012346, 1.23456789012346, 1.23456789012346,      1.23456789012346))) 
  First 1 of 1 (type 'integer'): 
  [1] 3
  > y = 2L 
  First 1 of 1 (type 'integer'): 
  [1] 2
  Mean relative difference: 0.3333333
  ==3043983== Use of uninitialised value of size 8
  ==3043983==    at 0x546238A: _itoa_word (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x5479F9A: printf_positional (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x547BADF: __vfprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x548FA39: __vsnprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4756FA: text_vfprintf (svn/R-devel/src/main/connections.c:3188)
  ==3043983==    by 0x560E8A: Rvprintf (svn/R-devel/src/main/printutils.c:936)
  ==3043983==    by 0x560F5B: Rprintf (svn/R-devel/src/main/printutils.c:853)
  ==3043983==    by 0x162EF108: print_z_stream (packages/tests-vg/data.table/src/fwrite.c:588)
  ==3043983==    by 0x162F05E5: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:743)
  ==3043983==    by 0x162F12F4: fwriteR (packages/tests-vg/data.table/src/fwriteR.c:287)
  ==3043983==    by 0x49CA15: R_doDotCall (svn/R-devel/src/main/dotcode.c:712)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162EF801: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:595)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x546239C: _itoa_word (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x5479F9A: printf_positional (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x547BADF: __vfprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x548FA39: __vsnprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4756FA: text_vfprintf (svn/R-devel/src/main/connections.c:3188)
  ==3043983==    by 0x560E8A: Rvprintf (svn/R-devel/src/main/printutils.c:936)
  ==3043983==    by 0x560F5B: Rprintf (svn/R-devel/src/main/printutils.c:853)
  ==3043983==    by 0x162EF108: print_z_stream (packages/tests-vg/data.table/src/fwrite.c:588)
  ==3043983==    by 0x162F05E5: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:743)
  ==3043983==    by 0x162F12F4: fwriteR (packages/tests-vg/data.table/src/fwriteR.c:287)
  ==3043983==    by 0x49CA15: R_doDotCall (svn/R-devel/src/main/dotcode.c:712)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162EF801: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:595)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x547A58F: printf_positional (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x547BADF: __vfprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x548FA39: __vsnprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4756FA: text_vfprintf (svn/R-devel/src/main/connections.c:3188)
  ==3043983==    by 0x560E8A: Rvprintf (svn/R-devel/src/main/printutils.c:936)
  ==3043983==    by 0x560F5B: Rprintf (svn/R-devel/src/main/printutils.c:853)
  ==3043983==    by 0x162EF108: print_z_stream (packages/tests-vg/data.table/src/fwrite.c:588)
  ==3043983==    by 0x162F05E5: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:743)
  ==3043983==    by 0x162F12F4: fwriteR (packages/tests-vg/data.table/src/fwriteR.c:287)
  ==3043983==    by 0x49CA15: R_doDotCall (svn/R-devel/src/main/dotcode.c:712)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==    by 0x4D2B26: bcEval (svn/R-devel/src/main/eval.c:7114)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162EF801: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:595)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x5479CE6: printf_positional (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x547BADF: __vfprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x548FA39: __vsnprintf_internal (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4756FA: text_vfprintf (svn/R-devel/src/main/connections.c:3188)
  ==3043983==    by 0x560E8A: Rvprintf (svn/R-devel/src/main/printutils.c:936)
  ==3043983==    by 0x560F5B: Rprintf (svn/R-devel/src/main/printutils.c:853)
  ==3043983==    by 0x162EF108: print_z_stream (packages/tests-vg/data.table/src/fwrite.c:588)
  ==3043983==    by 0x162EF7AC: fwriteMain._omp_fn.0 (packages/tests-vg/data.table/src/fwrite.c:851)
  ==3043983==    by 0x53BCF45: GOMP_parallel (in /usr/lib64/libgomp.so.1.0.0)
  ==3043983==    by 0x162EFE37: fwriteMain (packages/tests-vg/data.table/src/fwrite.c:835)
  ==3043983==    by 0x162F12F4: fwriteR (packages/tests-vg/data.table/src/fwriteR.c:287)
  ==3043983==    by 0x49CA15: R_doDotCall (svn/R-devel/src/main/dotcode.c:712)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162EF129: fwriteMain._omp_fn.0 (packages/tests-vg/data.table/src/fwrite.c:835)
  ==3043983== 
  Test 1729.04 did not produce correct output:
  Expected: <<V1\n9999999999.99\n9.9e-16\n9e-22\n0.9\n9\n9.1\n99.9\n1e-21\n1e+29>>
  Observed: <<V1\n9999999999.99\n9.90000000000000e-16\n9.00000000000000e-22\n0.9\n9\n9.1\n99.9\n1.00000000000000e-21\n1e+29>>
  Test 1729.08 ran without errors but failed check that x equals y:
  > x = x 
  First 6 of 505 (type 'character'): 
  [1] "-6e-05"            "-123456789.123457" "-1000"            
  [4] "-983"              "-966"              "-949"             
  > y = y 
  First 6 of 505 (type 'character'): 
  [1] "-6e-05"            "-123456789.123457" "-1000"            
  [4] "-983"              "-966"              "-949"             
  18 string mismatches
      row            fwrite              write.csv
   1: 413            -7e-20  -7.00000000000000e-20
   2: 414            -7e-19  -7.00000000000000e-19
   3: 415            -7e-18  -7.00000000000000e-18
   4: 416            -7e-17  -7.00000000000000e-17
   5: 417            -7e-16  -7.00000000000000e-16
   6: 418            -7e-15  -7.00000000000000e-15
   7: 454             7e-20   7.00000000000000e-20
   8: 455             7e-19   7.00000000000000e-19
   9: 456             7e-18   7.00000000000000e-18
  10: 457             7e-17   7.00000000000000e-17
  11: 458             7e-16   7.00000000000000e-16
  12: 459             7e-15   7.00000000000000e-15
  13: 500  5.123456789e-290  5.12345678900000e-290
  14: 501 -5.123456789e-290 -5.12345678900000e-290
  15: 502  5.123456789e-307  5.12345678900000e-307
  16: 503 -5.123456789e-307 -5.12345678900000e-307
  17: 504  5.123456789e+307  5.12345678900000e+307
  18: 505 -5.123456789e+307 -5.12345678900000e+307
  Test 1729.09 ran without errors but failed check that x equals y:
  > x = binary(DT[[1]]) 
  First 6 of 8 (type 'character'): 
  [1] "0 11111100101 111010011010000100010111101110000100 11110100 00001000"
  [2] "1 11111100101 111010011010000100010111101110000100 11110100 00001000"
  [3] "0 00000001001 110000010110110001011100010100100101 00110101 01110001"
  [4] "0 11111110100 001000111010010100010110111010000010 11011001 10111101"
  [5] "0 00000001010 000011011010011101101010100101111100 10111001 10101010"
  [6] "0 11111110100 010111011111100101001110101100000011 01101011 10110000"
  > y = c("0 11111100101 111010011010000100010111101110000100 11110100 00000100",      "1 11111100101 111010011010000100010111101110000100 11110100 00000100",      "0 00000001001 110000010110110001011100010100100101 00110101 01110101",      "0 11111110100 001000111010010100010110111010000010 11011001 10111010",      "0 00000001010 000011011010011101101010100101111100 10111001 10101101",      "0 11111110100 010111011111100101001110101100000011 01101011 10101100",      "0 00000001010 000101000110010100110011101010000110 00111110 01010001",      "0 11111110100 011001101011100100100011110110110000 01001110 01011101") 
  First 6 of 8 (type 'character'): 
  [1] "0 11111100101 111010011010000100010111101110000100 11110100 00000100"
  [2] "1 11111100101 111010011010000100010111101110000100 11110100 00000100"
  [3] "0 00000001001 110000010110110001011100010100100101 00110101 01110101"
  [4] "0 11111110100 001000111010010100010110111010000010 11011001 10111010"
  [5] "0 00000001010 000011011010011101101010100101111100 10111001 10101101"
  [6] "0 11111110100 010111011111100101001110101100000011 01101011 10101100"
  8 string mismatches
  Test 1729.11 did not produce correct output:
  Expected: <<V1\n5.123456789e+300\n-5.123456789e+300\n1e-305\n1e+305\n1.2e-305\n1.2e+305\n1.23e-305\n1.23e+305>>
  Observed: <<V1\n5.12345678900000e+300\n-5.12345678900000e+300\n9.99999999999999e-306\n1.00000000000000e+305\n1.20000000000000e-305\n1.20000000000000e+305\n1.23000000000000e-305\n1.23000000000000e+305>>
  Test 1729.13 ran without errors but failed check that x equals y:
  > x = capture.output(fwrite(DT)) 
  First 5 of 5 (type 'character'): 
  [1] "V1"                    "2.22044604925031e-16"  "1.11022302462516e-16" 
  [4] "2.2250738585072e-308"  "1.79769313486232e+308"
  > y = capture.output(write.csv(DT, row.names = FALSE, quote = FALSE)) 
  First 5 of 5 (type 'character'): 
  [1] "V1"                    "2.22044604925031e-16"  "1.11022302462516e-16" 
  [4] "2.22507385850720e-308" "1.79769313486232e+308"
  1 string mismatch
  Test 1830.7 ran without errors but failed check that x equals y:
  > x = identical(fread("F\n1.1\n+1.333333333333333\n5.9e300\n45609E11\n-00890.e-003\n"),      data.table(F = c(1.1, 1.33333333333333, 5.90000000000000e+300,          4.5609e+15, -0.89))) 
  First 1 of 1 (type 'logical'): 
  [1] FALSE
  > y = TRUE 
  First 1 of 1 (type 'logical'): 
  [1] TRUE
  1 element mismatch
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x162DB1E8: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:965)
  ==3043983==    by 0x162DC606: detect_types.constprop.0 (packages/tests-vg/data.table/src/fread.c:1192)
  ==3043983==    by 0x162E1A6A: freadMain (packages/tests-vg/data.table/src/fread.c:1881)
  ==3043983==    by 0x162E53DF: freadR (packages/tests-vg/data.table/src/freadR.c:220)
  ==3043983==    by 0x49C989: R_doDotCall (svn/R-devel/src/main/dotcode.c:728)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==    by 0x4D2B26: bcEval (svn/R-devel/src/main/eval.c:7114)
  ==3043983==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==3043983==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==3043983==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==3043983==    by 0x4EF803: Rf_eval (svn/R-devel/src/main/eval.c:846)
  ==3043983==    by 0x4EFF6F: forcePromise (svn/R-devel/src/main/eval.c:551)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162DB370: parse_iso8601_date (packages/tests-vg/data.table/src/fread.c:996)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x162DB1E8: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:965)
  ==3043983==    by 0x162DB3D8: parse_iso8601_timestamp (packages/tests-vg/data.table/src/fread.c:1007)
  ==3043983==    by 0x162DC606: detect_types.constprop.0 (packages/tests-vg/data.table/src/fread.c:1192)
  ==3043983==    by 0x162E1A6A: freadMain (packages/tests-vg/data.table/src/fread.c:1881)
  ==3043983==    by 0x162E53DF: freadR (packages/tests-vg/data.table/src/freadR.c:220)
  ==3043983==    by 0x49C989: R_doDotCall (svn/R-devel/src/main/dotcode.c:728)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==    by 0x4D2B26: bcEval (svn/R-devel/src/main/eval.c:7114)
  ==3043983==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==3043983==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==3043983==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==3043983==    by 0x4EF803: Rf_eval (svn/R-devel/src/main/eval.c:846)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162DB1B0: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:954)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x162DB1E8: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:965)
  ==3043983==    by 0x162DC606: detect_types.constprop.0 (packages/tests-vg/data.table/src/fread.c:1192)
  ==3043983==    by 0x162E0619: freadMain (packages/tests-vg/data.table/src/fread.c:1839)
  ==3043983==    by 0x162E53DF: freadR (packages/tests-vg/data.table/src/freadR.c:220)
  ==3043983==    by 0x49C989: R_doDotCall (svn/R-devel/src/main/dotcode.c:728)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==    by 0x4D2B26: bcEval (svn/R-devel/src/main/eval.c:7114)
  ==3043983==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==3043983==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==3043983==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==3043983==    by 0x4EF803: Rf_eval (svn/R-devel/src/main/eval.c:846)
  ==3043983==    by 0x5A5E42: R_DispatchOrEvalSP (svn/R-devel/src/main/subset.c:619)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162DB370: parse_iso8601_date (packages/tests-vg/data.table/src/fread.c:996)
  ==3043983== 
  ==3043983== Conditional jump or move depends on uninitialised value(s)
  ==3043983==    at 0x162DB1E8: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:965)
  ==3043983==    by 0x162DB3D8: parse_iso8601_timestamp (packages/tests-vg/data.table/src/fread.c:1007)
  ==3043983==    by 0x162DC606: detect_types.constprop.0 (packages/tests-vg/data.table/src/fread.c:1192)
  ==3043983==    by 0x162E0619: freadMain (packages/tests-vg/data.table/src/fread.c:1839)
  ==3043983==    by 0x162E53DF: freadR (packages/tests-vg/data.table/src/freadR.c:220)
  ==3043983==    by 0x49C989: R_doDotCall (svn/R-devel/src/main/dotcode.c:728)
  ==3043983==    by 0x49D233: do_dotcall (svn/R-devel/src/main/dotcode.c:1281)
  ==3043983==    by 0x4D2B26: bcEval (svn/R-devel/src/main/eval.c:7114)
  ==3043983==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==3043983==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==3043983==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==3043983==    by 0x4EF803: Rf_eval (svn/R-devel/src/main/eval.c:846)
  ==3043983==  Uninitialised value was created by a stack allocation
  ==3043983==    at 0x162DB1B0: parse_iso8601_date_core (packages/tests-vg/data.table/src/fread.c:954)
  ==3043983== 
  
  Fri Jul 24 17:34:30 2020  endian==little, sizeof(long double)==16, sizeof(pointer)==8, TZ==unset, Sys.timezone()=='Europe/London', Sys.getlocale()=='LC_CTYPE=en_GB.UTF-8;LC_NUMERIC=C;LC_TIME=en_GB.UTF-8;LC_COLLATE=C;LC_MONETARY=en_GB.UTF-8;LC_MESSAGES=en_GB.UTF-8;LC_PAPER=en_GB.UTF-8;LC_NAME=C;LC_ADDRESS=C;LC_TELEPHONE=C;LC_MEASUREMENT=en_GB.UTF-8;LC_IDENTIFICATION=C', l10n_info()=='MBCS=TRUE; UTF-8=TRUE; Latin-1=FALSE', getDTthreads()=='omp_get_num_procs()==32; R_DATATABLE_NUM_PROCS_PERCENT==unset (default 50); R_DATATABLE_NUM_THREADS==unset; R_DATATABLE_THROTTLE==unset (default 1024); omp_get_thread_limit()==2; omp_get_max_threads()==32; OMP_THREAD_LIMIT==2; OMP_NUM_THREADS==unset; RestoreAfterFork==true; data.table is using 2 threads with throttle==1024. See ?setDTthreads.'
  Error in test.data.table() : 
    7 errors out of 9997. Search tests/tests.Rraw.bz2 for test numbers: 1262, 1729.04, 1729.08, 1729.09, 1729.11, 1729.13, 1830.7.
  Execution halted
  ==3043983== 
  ==3043983== HEAP SUMMARY:
  ==3043983==     in use at exit: 170,420,444 bytes in 30,521 blocks
  ==3043983==   total heap usage: 3,624,465 allocs, 3,593,944 frees, 24,582,346,379 bytes allocated
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 105 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEF56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4F5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 106 of 3,102
  ==3043983==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
  ==3043983==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
  ==3043983==    by 0x21371A2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEEDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4F5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 107 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEF56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4FC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 108 of 3,102
  ==3043983==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
  ==3043983==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
  ==3043983==    by 0x21371A2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEEDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4FC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 109 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEF56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212DE94F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 110 of 3,102
  ==3043983==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
  ==3043983==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
  ==3043983==    by 0x21371A2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEEDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212DE94F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 111 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEF56: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D97EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 16 bytes in 1 blocks are possibly lost in loss record 112 of 3,102
  ==3043983==    at 0x483A747: malloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:306)
  ==3043983==    by 0x483CD32: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
  ==3043983==    by 0x21371A2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EEEDC: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25D6: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D97EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 96 bytes in 1 blocks are possibly lost in loss record 258 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212EE36E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE04E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x4EB639B: dlopen_doit (in /usr/lib64/libdl-2.31.so)
  ==3043983== 
  ==3043983== 96 bytes in 1 blocks are possibly lost in loss record 259 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212EE36E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4F5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 96 bytes in 1 blocks are possibly lost in loss record 260 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212EE36E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4FC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 96 bytes in 1 blocks are possibly lost in loss record 261 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212EE36E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212DE94F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 96 bytes in 1 blocks are possibly lost in loss record 262 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC8F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212EE36E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F25C8: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D97EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 132 bytes in 1 blocks are possibly lost in loss record 271 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EF294: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F2659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4F5E: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 132 bytes in 1 blocks are possibly lost in loss record 272 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EF294: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F2659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D4FC1: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE127: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 148 bytes in 1 blocks are possibly lost in loss record 275 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EF09A: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F2659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212DE94F: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE131: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 148 bytes in 1 blocks are possibly lost in loss record 276 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x213719D0: g_malloc0 (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EF09A: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F2659: g_type_register_fundamental (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212D97EB: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE136: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x401517D: _dl_open (in /usr/lib64/ld-2.31.so)
  ==3043983== 
  ==3043983== 184 bytes in 1 blocks are possibly lost in loss record 282 of 3,102
  ==3043983==    at 0x483CCE8: realloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:834)
  ==3043983==    by 0x21371A2F: g_realloc (in /usr/lib64/libglib-2.0.so.0.6400.3)
  ==3043983==    by 0x212EDC04: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212F287C: g_type_register_static (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212E0612: g_param_type_register_static (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212E30DA: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x212CE13B: ??? (in /usr/lib64/libgobject-2.0.so.0.6400.3)
  ==3043983==    by 0x40117B1: call_init.part.0 (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x40118C0: _dl_init (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D1B4: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983==    by 0x4015957: dl_open_worker (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x554D157: _dl_catch_exception (in /usr/lib64/libc-2.31.so)
  ==3043983== 
  ==3043983== 352 bytes in 1 blocks are possibly lost in loss record 357 of 3,102
  ==3043983==    at 0x483CAE9: calloc (/builddir/build/BUILD/valgrind-3.16.0/coregrind/m_replacemalloc/vg_replace_malloc.c:760)
  ==3043983==    by 0x401456A: _dl_allocate_tls (in /usr/lib64/ld-2.31.so)
  ==3043983==    by 0x53F612E: pthread_create@@GLIBC_2.2.5 (in /usr/lib64/libpthread-2.31.so)
  ==3043983==    by 0x53C542A: ??? (in /usr/lib64/libgomp.so.1.0.0)
  ==3043983==    by 0x53BCF40: GOMP_parallel (in /usr/lib64/libgomp.so.1.0.0)
  ==3043983==    by 0x162F3B1A: gforce (packages/tests-vg/data.table/src/gsumm.c:93)
  ==3043983==    by 0x49CCF3: R_doDotCall (svn/R-devel/src/main/dotcode.c:614)
  ==3043983==    by 0x4D992D: bcEval (svn/R-devel/src/main/eval.c:7670)
  ==3043983==    by 0x4EF637: Rf_eval (svn/R-devel/src/main/eval.c:723)
  ==3043983==    by 0x4F104D: R_execClosure (svn/R-devel/src/main/eval.c:1888)
  ==3043983==    by 0x4F1D43: Rf_applyClosure (svn/R-devel/src/main/eval.c:1814)
  ==3043983==    by 0x4DEBDD: bcEval (svn/R-devel/src/main/eval.c:7082)
  ==3043983== 
  ==3043983== LEAK SUMMARY:
  ==3043983==    definitely lost: 0 bytes in 0 blocks
  ==3043983==    indirectly lost: 0 bytes in 0 blocks
  ==3043983==      possibly lost: 1,704 bytes in 19 blocks
  ==3043983==    still reachable: 170,418,740 bytes in 30,502 blocks
  ==3043983==                       of which reachable via heuristic:
  ==3043983==                         newarray           : 1,536 bytes in 16 blocks
  ==3043983==         suppressed: 0 bytes in 0 blocks
  ==3043983== Reachable blocks (those to which a pointer was found) are not shown.
  ==3043983== To see them, rerun with: --leak-check=full --show-leak-kinds=all
  ==3043983== 
  ==3043983== For lists of detected and suppressed errors, rerun with: -s
  ==3043983== ERROR SUMMARY: 573 errors from 27 contexts (suppressed: 0 from 0)
* checking package vignettes in ‘inst/doc’ ... OK
* checking running R code from vignettes ... [197s/198s] OK
  ‘datatable-benchmarking.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-faq.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-importing.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-intro.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-keys-fast-subset.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-reference-semantics.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-reshape.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-sd-usage.Rmd’ using ‘UTF-8’... [22s/22s] OK
  ‘datatable-secondary-indices-and-auto-indexing.Rmd’ using ‘UTF-8’... [22s/22s] OK
* checking re-building of vignette outputs ... [27s/25s] OK
* DONE
Status: 1 ERROR
```