* [locallib](http://webtech-walker.com/archive/2010/04/22173415.html)

```
$ bin/cpanm -l local App::cpanminus local::lib
$ eval $(perl -Ilocal/lib/perl5 -Mlocal::lib=local)
$ perl -S cpanm --installdeps .
$ perl -S cpanm Starman

$ starman --preload-app --port $PORT
```