# Function Sleep

## Settings
* Add to /usr/local/apache/conf/httpd.conf

        mrubyHandler /usr/local/apache/htdocs/sleep.mrb

* Apache Restart

        # /usr/local/apache/bin/apachectl restart

* Create to /usr/local/apache/htdocs/sleep.mrb

        require 'Apache'
        Apache.sleep(5)

## Execution
access to http://example.com/sleep.mrb

## Result
sleeping 5 sec is success.
