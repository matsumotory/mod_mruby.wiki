# Welcome to the mod_mruby wiki!
## What's mod_mruby
mod_mruby - to provide an alternative to mod_lua.

Apache modules can be implemeted by mruby scripts on Apache HTTP Server installed mod_mruby.

## How to use
### Compile
    make

### Install
    make install

### Settings
* Add to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        # remove comment out if you use .mrb as Web contens
        # AddHandler mruby-script .mrb

    * hook mrb-script on ap_hook_translateName First phase

             mrubyTranslateNameFirst /path/to/file.mrb

    * hook mrb-script on ap_hook_translateName Middle phase

             mrubyTranslateNameMiddle /path/to/file.mrb

    * hook mrb-script on ap_hook_translateName last phase

             mrubyTranslateNamelast /path/to/file.mrb

    * hook mrb-script on ap_hook_handler phase

             mrubyHandler /path/to/file.mrb

* Apache restart

        /usr/local/apache/bin/apachectl restart

### Compile, Install and Apache restart
    make reload

## Example

## Test
* [Test Page](https://github.com/matsumoto-r/mod_mruby/wiki/Test)

## Functions
* [Functions Page](https://github.com/matsumoto-r/mod_mruby/wiki/Functions)

## Data Structure
* [Data Structure Page](https://github.com/matsumoto-r/mod_mruby/wiki/Data-Structure)