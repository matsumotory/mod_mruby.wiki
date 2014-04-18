mod_mruby test use mruby test.
mod_mruby test is very earlier and experimental version. Welcome pull-request!

## Testing
##### install ``mod_mruby.so`` and create ``httpd.conf`` for test, then test. need ``sudo``.
```
sh test.sh
```
or use env value
```
APXS_PATH_ENV='--with-apxs=../httpd-2.4.9/apache/bin/apxs' APACHECTL_PATH_ENV='--with-apachectl=../httpd-2.4.9/apache/bin/apachectl' sh test.sh
```