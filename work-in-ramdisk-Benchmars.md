QVampir make clean && make debug -j4:

    work-in-ramdisk:
      real  6m23.798s 6m8.490s
      user 22m17.800s 21m53.900s
      sys   1m44.112s 1m40.296s
    disk:
      real  6m7.684s  6m5.744s
      user 21m53.408s 21m49.696s
      sys   1m36.184s 1m34.076s

Score-P ../configure --enable-shared --enable-static --enable-backend-test-runs --prefix=/opt/scorep-libwrap:

    work-in-ramdisk:
      real 1m34.909s 1m29.567s
      user 0m45.252s 0m41.968s
      sys  0m14.532s 0m12.156s
    disk:
      real 1m32.018s 1m35.511s
      user 0m42.960s 0m45.456s
      sys  0m13.404s 0m15.088s

Score-P make clean && make -j4:

    work-in-ramdisk:
      real 1m47.899s 1m48.213s
      user 4m38.664s 4m39.232s
      sys  0m16.272s 0m16.584s
    disk:
      real 1m48.511s 1m49.675s
      user 4m41.168s 4m40.864s
     sys  0m17.156s 0m16.460s