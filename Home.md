# Welcome to the mod_mruby wiki!
## What's mod_mruby
mod_mruby - to provide an alternative to mod_lua

## How to use
### Compile
    make

### Install
    make install

### Common Settings
* Add to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        # remove comment out if you use .mrb as Web contens
        # AddHandler mruby-script .mrb

    * hook mrb-script on ap_hook_translateName Middle phase

             mrubyTranslateNameMiddle /path/to/file.mrb

    * hook mrb-script on ap_hook_handler phase

             mrubyHandler /path/to/file.mrb

* Apache restart

        /usr/local/apache/bin/apachectl restart

### Compile, Install and Apache restart
    make reload

## Sample
* [Function sleep](https://github.com/matsumoto-r/mod_mruby/wiki/Function-sleep)

* [Function rputs](https://github.com/matsumoto-r/mod_mruby/wiki/Function-rputs)

* [Function errlogger](https://github.com/matsumoto-r/mod_mruby/wiki/Function-errlogger)

* [Function syslogger](https://github.com/matsumoto-r/mod_mruby/wiki/Function-syslogger)