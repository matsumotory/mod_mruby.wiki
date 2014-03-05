# Class for mod_mruby
### Default
- [Kernel Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-kernel)
- [Apache Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apache)
- [Apache::Request Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacherequest)
- [Apache::Notes Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachenotes)
- [Apache::Headers_in Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheheaders_in)
- [Apache::Headers_out Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheheaders_out)
- [Apache::Finfo Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachefinfo)
- [Apache::Server Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheserver)
- [Apache::Connection Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheconnection)
- [Apache::Env Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheenv)
- [Apache::Filter Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachefilter-class)
- [Apache::Scoreboard Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachescoreboard)
- [Apache::AuthnProvider Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheauthnprovider)
- [Process Class](https://github.com/iij/mruby-process)
- [IO Class](https://github.com/iij/mruby-io)
- [Array Class for pack](https://github.com/iij/mruby-pack)
- [Digest Class](https://github.com/iij/mruby-digest)
- [JSON Class](https://github.com/mattn/mruby-json)
- [Redis Class](https://github.com/matsumoto-r/mruby-redis)
- [Vedis Class](https://github.com/matsumoto-r/mruby-vedis)
- [Sleep Class](https://github.com/matsumoto-r/mruby-sleep)
- [Userdata Class](https://github.com/matsumoto-r/mruby-userdata)
- [mod_mruby Extended Class](https://github.com/matsumoto-r/mruby-mod-mruby-ext)
- [OnigRegexp Class and Regexp Engine](https://github.com/mattn/mruby-onig-regexp)

### Extra(commented out in build_config.rb)
- [Discout Class for markdown](https://github.com/matsumoto-r/mruby-discount)
- [Capability Class for Linux Capability](https://github.com/matsumoto-r/mruby-capability)
- [Cgroup Class for Linux Cgroups](https://github.com/matsumoto-r/mruby-cgroup)

## Kernel
### Method
#### server_name
## Apache
### Method
#### Apache.rputs
#### Apache.echo
#### Apache.return
#### Apache.errlogger
#### Apache.log
#### Apache.syslogger
#### Apache.syslog
#### Apache.module_name
#### Apache.module_version
#### Apache.server_version
#### Apache.server_build
#### Apache.remove_global_variable
#### Apache.count_arena
### Const
#### Const for log
Const | Description
------|------------
Apache::APLOG_EMERG|
Apache::APLOG_ALERT|
Apache::APLOG_CRIT|
Apache::APLOG_ERR|
Apache::APLOG_WARNING|
Apache::APLOG_NOTICE|
Apache::APLOG_INFO|
Apache::APLOG_DEBUG|

#### Const for Apache status
Const | Description
------|-----
Apache::OK|
Apache::DECLINED | 
Apache::HTTP_SERVICE_UNAVAILABLE | 
Apache::HTTP_CONTINUE | 
Apache::HTTP_SWITCHING_PROTOCOLS | 
Apache::HTTP_PROCESSING | 
Apache::HTTP_OK | 
Apache::HTTP_CREATED | 
Apache::HTTP_ACCEPTED | 
Apache::HTTP_NON_AUTHORITATIVE | 
Apache::HTTP_NO_CONTENT | 
Apache::HTTP_RESET_CONTENT | 
Apache::HTTP_PARTIAL_CONTENT | 
Apache::HTTP_MULTI_STATUS | 
Apache::HTTP_MULTIPLE_CHOICES | 
Apache::HTTP_MOVED_PERMANENTLY | 
Apache::HTTP_MOVED_TEMPORARILY | 
Apache::HTTP_SEE_OTHER | 
Apache::HTTP_NOT_MODIFIED | 
Apache::HTTP_USE_PROXY | 
Apache::HTTP_TEMPORARY_REDIRECT | 
Apache::HTTP_BAD_REQUEST | 
Apache::HTTP_UNAUTHORIZED | 
Apache::HTTP_PAYMENT_REQUIRED | 
Apache::HTTP_FORBIDDEN | 
Apache::HTTP_NOT_FOUND | 
Apache::HTTP_METHOD_NOT_ALLOWED | 
Apache::HTTP_NOT_ACCEPTABLE | 
Apache::HTTP_PROXY_AUTHENTICATION_REQUIRED | 
Apache::HTTP_REQUEST_TIME_OUT | 
Apache::HTTP_CONFLICT | 
Apache::HTTP_GONE | 
Apache::HTTP_LENGTH_REQUIRED | 
Apache::HTTP_PRECONDITION_FAILED | 
Apache::HTTP_REQUEST_ENTITY_TOO_LARGE | 
Apache::HTTP_REQUEST_URI_TOO_LARGE | 
Apache::HTTP_UNSUPPORTED_MEDIA_TYPE | 
Apache::HTTP_RANGE_NOT_SATISFIABLE | 
Apache::HTTP_EXPECTATION_FAILED | 
Apache::HTTP_UNPROCESSABLE_ENTITY | 
Apache::HTTP_LOCKED | 
Apache::HTTP_NOT_EXTENDED | 
Apache::HTTP_INTERNAL_SERVER_ERROR | 
Apache::HTTP_NOT_IMPLEMENTED | 
Apache::HTTP_BAD_GATEWAY | 
Apache::HTTP_VARIANT_ALSO_VARIES | 

#### Const for proxy type
Const | Description
------|-----
Apache::PROXYREQ_NONE | 
Apache::PROXYREQ_PROXY | 
Apache::PROXYREQ_REVERSE | 
Apache::PROXYREQ_RESPONSE | 



## Apache::Request
## Apache::Notes
## Apache::Headers_in
## Apache::Headers_out
## Apache::Finfo
## Apache::Server
## Apache::Connection
## Apache::Env
## Apache::Filter
## Apache::Scoreboard
## Apache::AuthnProvider
