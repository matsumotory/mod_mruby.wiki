# Function rputs

## Settings
* Add to /usr/local/apache/conf/httpd.conf

        mrubyHandler /usr/local/apache/htdocs/hello.mrb

* Apache Restart

        /usr/local/apache/bin/apachectl restart

* Create to /usr/local/apache/htdocs/hello.mrb

        require 'Apache'
        Apache.rputs("<h5>hellow mod_mruby world!</h5>")

## Execution
access to http://example.com/hello.mrb

## Result
output "hellow mod_mruby world!" by h5 tag on your browser.
