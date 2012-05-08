# Function syslogger

## Settings
* Add to /usr/local/apache/conf/httpd.conf

        mrubyHandler /usr/local/apache/htdocs/syslogger.mrb
        
* Apache Restart

        /usr/local/apache/bin/apachectl restart
        
* Create to /usr/local/apache/htdocs/syslogger.mrb

        require 'Apache'
        Apache.syslogger("notice", "error!")
        
## Execution
access to http://example.com/syslogger.mrb
    
## Result
output "error!" on /var/log/syslog

## Arguments
* argv1 is following priority list.

        "alert"     LOG_ALERT
        "crit"      LOG_CRIT
        "debug"     LOG_DEBUG
        "emerg"     LOG_EMERG
        "err"       LOG_ERR
        "error"     LOG_ERR
        "info"      LOG_INFO
        "notice"    LOG_NOTICE
        "panic"     LOG_EMERG
        "warn"      LOG_WARNING
        "warning"   LOG_WARNING
        "none"      INTERNAL_NOPRI
