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

## Example and Test 1
* Added to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        AddHandler mruby-script .mrb

* copy test/test.mrb to documentroot

    ```ruby
    #
    # mod_mruby test script
    #
    # vi /etc/httpd/conf.d/mruby.conf
    # LoadModule mruby_module /usr/lib/httpd/modules/mod_mruby.so
    # AddHandler mruby-script .mrb
    #
    # access to http://example.com/test.mrb
    #
    
    Apache.rputs("<b>Test Start.</b><br>")
    Apache.rputs("<br>")
    Apache.rputs("<b>Request Class Test</b><br>")
    r = Apache::Request.new()
    r.content_type = "text/html"
    Apache.rputs("filename = "+r.filename+"<br>")
    Apache.rputs("uri = "+r.uri+"<br>")
    Apache.rputs("---- request_rec changed ----<br>")
    r.filename = "/usr/local/apache2.4/htdocs/index.html"
    r.uri = "/index.html"
    Apache.rputs("filename = "+r.filename+"<br>")
    Apache.rputs("uri = "+r.uri+"<br>")
    Apache.rputs("<br>")
    
    Apache.rputs("<b>Apache Class Test</b><br>")
    Apache.sleep(3)
    Apache.rputs("sleep function: OK<br>")
    Apache.syslogger("warn", "mod_mruby warning syslogger test.")
    Apache.rputs("syslogger function: OK<br>")
    Apache.errlogger(4, "mod_mruby warning errlogger test.")
    Apache.rputs("errlogger function: OK<br>")
    Apache.rputs("OK status = "+Apache::OK.to_s+"<br>")
    Apache.rputs("DECLINED status = "+Apache::DECLINED.to_s+"<br>")
    Apache.rputs("HTTP_OK status = "+Apache::HTTP_OK.to_s+"<br>")
    Apache.rputs("HTTP_SERVICE_UNAVAILABLE status = "+Apache::HTTP_SERVICE_UNAVAILABLE.to_s+"<br>")
    Apache.rputs("<br>")
    
    Apache.rputs("<b>Server Class Test</b><br>")
    s = Apache::Server.new()
    Apache.rputs("document_root = "+ s.document_root + "<br>")
    Apache.rputs("error_fname = "+ s.error_fname + "<br>")
    Apache.rputs("<br>")
    
    Apache.rputs("<b>Headers_in Class Test</b><br>")
    h = Apache::Headers_in.new()
    Apache.rputs("Accept-Encoding = " + h["Accept-Encoding"] + "<br>")
    h["Accept-Encoding"] = "gzip"
    Apache.rputs("Accept-Encoding = " + h["Accept-Encoding"] + "<br>")
    Apache.rputs("<br>")
    
    Apache.rputs("<b>Test Complete. Wellcome to mod_mruby world!!</b><br>")
    
    Apache.return(Apache::OK)
    ```

* access to http://example.com/test.mrb

## Example and Test 2
* Added to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        mrubyTranslateNameMiddle /usr/local/apache/htdocs/test.mrb

* created /usr/local/apache/htdocs/test.mrb

    ```ruby
    r = Apache::Request.new()
    r.content_type = "text/html"
    Apache.rputs("test<br>")
    Apache.rputs("filename= "+r.filename+"<BR>")
    Apache.rputs("uri= "+r.uri+"<BR>")
    r.filename = "/usr/local/apache2.4/htdocs/index.html"
    r.uri = "/ndex.html"
    Apache.rputs("---- request_rec changed ----<br>")
    Apache.rputs("filename= "+r.filename+"<BR>")
    Apache.rputs("uri= "+r.uri+"<BR>")
    Apache.rputs("content_type= "+r.content_type+"<BR>")
    
    Apache.return(Apache::OK)
    ```

* access to http://example.com/

## Functions
* [Functions Page](https://github.com/matsumoto-r/mod_mruby/wiki/Functions)

## Data Structure
* [Data Structure Page](https://github.com/matsumoto-r/mod_mruby/wiki/Data-Structure)