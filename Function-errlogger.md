# Function errlogger

## Settings
* Add to /usr/local/apache/conf/httpd.conf

        mrubyHandler /usr/local/apache/htdocs/errlogger.mrb

* Apache Restart

        /usr/local/apache/bin/apachectl restart

* Create to /usr/local/apache/htdocs/errlogger.mrb

        require 'Apache'
        Apache.errlogger(5, "this is error")

## Execution
access to http://example.com/errlogger.mrb

## Result
output "this is error" on /usr/local/apache/logs/error_log

## Arguments
* argv1 is the following priority list.

        0   APLOG_EMERG     /* system is unusable */
        1   APLOG_ALERT     /* action must be taken immediately */
        2   APLOG_CRIT      /* critical conditions */
        3   APLOG_ERR       /* error conditions */
        4   APLOG_WARNING   /* warning conditions */
        5   APLOG_NOTICE    /* normal but significant condition */
        6   APLOG_INFO      /* informational */
        7   APLOG_DEBUG     /* debug-level messages */
