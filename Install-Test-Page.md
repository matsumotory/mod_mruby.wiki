## Test 1
* Added to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        AddHandler mruby-script .rb

* copy test/test.rb to documentroot

* access to http://example.com/test.rb

## Test 2
* Added to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        mrubyTranslateNameMiddle /usr/local/apache/htdocs/test.rb

* created /usr/local/apache/htdocs/test.rb

    ```ruby
    r = Apache::Request.new()
    r.content_type = "text/html"
    Apache.rputs("test<br>")
    Apache.rputs("filename= "+r.filename+"<BR>")
    Apache.rputs("uri= "+r.uri+"<BR>")
    r.filename = "/usr/local/apache2.4/htdocs/redirect.html"
    r.uri = "/redirect.html"
    Apache.rputs("---- request_rec changed ----<br>")
    Apache.rputs("filename= "+r.filename+"<BR>")
    Apache.rputs("uri= "+r.uri+"<BR>")
    Apache.rputs("content_type= "+r.content_type+"<BR>")
    
    Apache.return(Apache::OK)
    ```

* access to http://example.com/