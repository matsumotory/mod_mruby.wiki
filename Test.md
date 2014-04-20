mod_mruby test use mruby test.
mod_mruby test is very earlier and experimental version. Welcome pull-request!

## Testing
##### ``test.sh`` create ``httpd.conf`` for test, then run test. That need ``sudo``.
```
sh test.sh
```
##### or use env values
```
APXS_PATH_ENV='--with-apxs=../httpd-2.4.9/apache/bin/apxs' APACHECTL_PATH_ENV='--with-apachectl=../httpd-2.4.9/apache/bin/apachectl' sh test.sh
```