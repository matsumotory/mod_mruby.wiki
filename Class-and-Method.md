# Class for mod_mruby
### Default
- [Kernel Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-kernel-class)
- [Apache Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apache-class)
- [Apache::Request Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacherequest-class)
- [Apache::Notes Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachenotes-class)
- [Apache::Headers_in Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheheaders_in-class)
- [Apache::Headers_out Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheheaders_out-class)
- [Apache::Finfo Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachefinfo-class)
- [Apache::Server Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheserver-class)
- [Apache::Connection Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheconnection-class)
- [Apache::Env Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheenv-class)
- [Apache::Filter Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachefilter-class)
- [Apache::Scoreboard Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apachescoreboard-class)
- [Apache::AuthnProvider Class](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-apacheauthnprovider-class)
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

## Kernel Class
#### server_name
get server software name.
```ruby
if server_name == "NGINX"
  Server = Nginx
elsif server_name == "Apache" 
  Server = Apache
end
Server.echo "hello world"
```

## Apache Class
### Method
#### Apache.rputs
/path/to/hello.rb
```ruby
r = Apache::Request.new

r.content_type = "text/plain"
Apache.rputs "hello world!¥n"
```
httpd.conf
```apache
<Location /hello>
    mrubyHandlerMiddle /path/to/hello.rb
</Location>
```
run curl
```bash
$ curl http://127.0.0.1/hello
hello world!
```
#### Apache.echo
create response text which is terminated with a newline
```ruby
Apache.echo "hello world!"
```
is equal to
```ruby
Apache.rputs "hello world!¥n"
```
#### Apache.return
return [Apache status code](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-const-for-apache-status)
```ruby
return Apache::HTTP_SERVICE_UNAVAILABLE
```
#### Apache.errlogger
logging to error_log with [log priority](https://github.com/matsumoto-r/mod_mruby/wiki/Class-and-Method#wiki-const-for-log)
```ruby
Apache.errlogger Apache::APLOG_ERR, "mod_mruby error!"
```
error.log example
```
[Wed Mar 05 20:14:50.760152 2014] [:error] [pid 63231:tid 139940989998848] mod_mruby error!
```
#### Apache.log
aliase ``Apache.errlogger``
#### Apache.syslogger

#### Apache.syslog
aliase ``Apache.syslogger``
#### Apache.module_name
```ruby
Apache.echo Apache.module_name # => mod_mruby
```
#### Apache.module_version
```ruby
Apache.echo Apache.module_version # => 0.9.5
```
#### Apache.server_version
```ruby
Apache.echo Apache.server_version # => Apache/2.4.6 (Unix)
```
#### Apache.server_build
```ruby
Apache.echo Apache.module_name # => Nov  7 2013 10:56:11
```
#### Apache.remove_global_variable
```ruby
$a = 1
Apache.echo global_variables #=> [:$stdout, :$$, :$/, :$stdin, :$?, :$a, :$stderr, :$1, :$2, :$3, :$4, :$5, :$6, :$7, :$8, :$9]
Apache.remove_global_variable :$a
Apache.echo global_variables #=> [:$stdout, :$$, :$/, :$stdin, :$?, :$stderr, :$1, :$2, :$3, :$4, :$5, :$6, :$7, :$8, :$9]
```
### Const
#### Const for log
Const | Value
------|------------
Apache::APLOG_EMERG|0
Apache::APLOG_ALERT|1
Apache::APLOG_CRIT|2
Apache::APLOG_ERR|3
Apache::APLOG_WARNING|4
Apache::APLOG_NOTICE|5
Apache::APLOG_INFO|6
Apache::APLOG_DEBUG|7

#### Const for Apache status
Const | Value
------|-----
Apache::OK|0
Apache::DECLINED | -1
Apache::HTTP_CONTINUE | 100
Apache::HTTP_SWITCHING_PROTOCOLS | 101
Apache::HTTP_PROCESSING | 102
Apache::HTTP_OK | 200
Apache::HTTP_CREATED | 201
Apache::HTTP_ACCEPTED | 202
Apache::HTTP_NON_AUTHORITATIVE | 203
Apache::HTTP_NO_CONTENT | 204
Apache::HTTP_RESET_CONTENT | 205
Apache::HTTP_PARTIAL_CONTENT | 206
Apache::HTTP_MULTI_STATUS | 207
Apache::HTTP_MULTIPLE_CHOICES | 300
Apache::HTTP_MOVED_PERMANENTLY | 301
Apache::HTTP_MOVED_TEMPORARILY | 302
Apache::HTTP_SEE_OTHER | 303
Apache::HTTP_NOT_MODIFIED | 304
Apache::HTTP_USE_PROXY | 305
Apache::HTTP_TEMPORARY_REDIRECT | 307
Apache::HTTP_BAD_REQUEST | 400
Apache::HTTP_UNAUTHORIZED | 401
Apache::HTTP_PAYMENT_REQUIRED | 402
Apache::HTTP_FORBIDDEN | 403
Apache::HTTP_NOT_FOUND | 404
Apache::HTTP_METHOD_NOT_ALLOWED | 405
Apache::HTTP_NOT_ACCEPTABLE | 406
Apache::HTTP_PROXY_AUTHENTICATION_REQUIRED | 407
Apache::HTTP_REQUEST_TIME_OUT | 408
Apache::HTTP_CONFLICT | 409
Apache::HTTP_GONE | 410
Apache::HTTP_LENGTH_REQUIRED | 411
Apache::HTTP_PRECONDITION_FAILED | 412
Apache::HTTP_REQUEST_ENTITY_TOO_LARGE | 413
Apache::HTTP_REQUEST_URI_TOO_LARGE | 414
Apache::HTTP_UNSUPPORTED_MEDIA_TYPE | 415
Apache::HTTP_RANGE_NOT_SATISFIABLE | 416
Apache::HTTP_EXPECTATION_FAILED | 417
Apache::HTTP_UNPROCESSABLE_ENTITY | 422
Apache::HTTP_LOCKED | 423
Apache::HTTP_NOT_EXTENDED | 510
Apache::HTTP_INTERNAL_SERVER_ERROR | 500
Apache::HTTP_NOT_IMPLEMENTED | 501
Apache::HTTP_BAD_GATEWAY | 502
Apache::HTTP_SERVICE_UNAVAILABLE | 503
Apache::HTTP_VARIANT_ALSO_VARIES | 506

#### Const for proxy type
Const | Value
------|-----
Apache::PROXYREQ_NONE | 0
Apache::PROXYREQ_PROXY | 1
Apache::PROXYREQ_REVERSE | 2
Apache::PROXYREQ_RESPONSE | 3

## Apache::Request Class
### Method
#### Apache::Request#run_handler
create response. For example, fork and run script.
```ruby
pid = Process.fork {
  r = Apache::Request.new
  r.run_handler
  Apache.errlogger Apache::APLOG_NOTICE, "exec for #{r.filename}."
}

Process.waitpid pid
```
#### Apache::Request#body
#### Apache::Request#error_log
```ruby
r = Apache::Request.new

r.error_log Apache::APLOG_NOTICE, "r.error_log"
```
error_log
```
[Wed Mar 05 22:26:27.083434 2014] [:notice] [pid 63254:tid 139940889286400] [client 127.0.0.1:46519] r.error_log
```
#### Apache::Request#error_log_into
```ruby
r = Apache::Request.new

r.error_log Apache::APLOG_NOTICE, "r.error_log"
r.error_log_into "/tmp/error_log2"
```
/tmp/error_log2
```
[Wed Mar 05 22:32:39.733478 2014] [:notice] [pid 63254:tid 139940872500992] [client 127.0.0.1:46521] r.error_log
```
#### Apache::Request#log
alias ``Apache::Request#error_log``
#### Apache::Request#the_request
```ruby
r = Server::Request.new
Apache.echo r.the_request # => GET /hello HTTP/1.1
```
#### Apache::Request#the_request=
```ruby
r = Server::Request.new

Apache.echo r.the_request # => GET /hello HTTP/1.1
r.the_request = r.the_request.gsub /GET/, 'POST'
Apache.echo r.the_request # => POST /hello HTTP/1.1
```
#### Apache::Request#protocol
```ruby
r = Server::Request.new
Apache.echo r.protocol # => HTTP/1.1
```
#### Apache::Request#protocol=
```ruby
r = Server::Request.new

Apache.echo r.protocol # => HTTP/1.1
r.protocol = r.protocol.gsub /1.1/, '1.0'
Apache.echo r.protocol # => HTTP/1.0
```
#### Apache::Request#vlist_validator
variant list validator (if negotiated)

#### Apache::Request#vlist_validator=
update variant list validator (if negotiated)

#### Apache::Request#user
If an authentication check was made, this gets set to the user name.

#### Apache::Request#user=
If an authentication check was made, this gets set to the user name.

#### Apache::Request#ap_auth_type
If an authentication check was made, this gets set to the auth type.

#### Apache::Request#ap_auth_type=
If an authentication check was made, this gets set to the auth type.

#### Apache::Request#unparsed_uri
```ruby
r = Apache::Request.new

# curl -v http://127.0.0.1/hello?a=1
Apache.echo r.unparsed_uri # => /hello?a=1
```

#### Apache::Request#unparsed_uri=
set string to ``r->unparsed_uri`` in request_rec

#### Apache::Request#uri
```ruby
r = Apache::Request.new

# curl -v http://127.0.0.1/hello?a=1
Apache.echo r.uri # => /hello
```
#### Apache::Request#uri=
set string to ``r->uri`` in request_rec
#### Apache::Request#filename
```ruby
r = Apache::Request.new

# curl -v http://127.0.0.1/
r.filename # => /path/to/index.html
```
#### Apache::Request#filename=
```ruby
r = Apache::Request.new

if /^.*¥.php$/ =~ r.filename
  r.filename = "/path/to/redirect.php"
end
```

#### Apache::Request#canonical_filename
The true filename, we canonicalize r.filename if these don't match.
```ruby
r = Apache::Request.new

# curl -v http://127.0.0.1/
r.canonical_filename # => /path/to/index.html
```
#### Apache::Request#canonical_filename=
set string into ``r->canonical_filenam`` in request_rec
#### Apache::Request#path_info
The PATH_INFO extracted from this request.
#### Apache::Request#path_info=
set string into ``r->path_info`` in request_rec
#### Apache::Request#args
The QUERY_ARGS extracted from this request.
```ruby
r = Apache::Request.new

# curl -v http://127.0.0.1/hello?a=1
Apache.echo r.args # => a=1
```
#### Apache::Request#args=
set string into ``r->args`` in request_rec
#### Apache::Request#hostname
#### Apache::Request#hostname=
#### Apache::Request#document_root
#### Apache::Request#document_root=
#### Apache::Request#status_line
#### Apache::Request#status_line=
#### Apache::Request#method
#### Apache::Request#method=
#### Apache::Request#range
#### Apache::Request#range=
#### Apache::Request#content_type
#### Apache::Request#content_type=
#### Apache::Request#content_length
#### Apache::Request#content_length=
#### Apache::Request#assbackwards
#### Apache::Request#proxyreq
#### Apache::Request#proxyreq=
#### Apache::Request#header_only
#### Apache::Request#proto_num
#### Apache::Request#status
#### Apache::Request#status=
#### Apache::Request#method_number
#### Apache::Request#chunked
#### Apache::Request#read_body
#### Apache::Request#read_chunked
#### Apache::Request#used_path_info
#### Apache::Request#eos_sent
#### Apache::Request#no_cache
#### Apache::Request#no_local_copy
#### Apache::Request#notes
#### Apache::Request#headers_in
#### Apache::Request#headers_out
#### Apache::Request#finfo

## Apache::Notes Class
#### Apache::Notes#[]
#### Apache::Notes#[]=

## Apache::Headers_in Class
#### Apache::Headers_in#[]
#### Apache::Headers_in#[]=
#### Apache::Headers_in#all

## Apache::Headers_out Class
#### Apache::Headers_out#[]
#### Apache::Headers_out#[]=
#### Apache::Headers_out#all

## Apache::Finfo Class
### Method
#### Apache::Finfo#permission
#### Apache::Finfo#filetype
#### Apache::Finfo#group
#### Apache::Finfo#user
#### Apache::Finfo#device
#### Apache::Finfo#inode
#### Apache::Finfo#nlink
#### Apache::Finfo#size
#### Apache::Finfo#csize
#### Apache::Finfo#atime
#### Apache::Finfo#ctime
#### Apache::Finfo#mtime

### Const
Const|Description
-----|------
Apache::Finfo::APR_NOFILE | 
Apache::Finfo::APR_REG | 
Apache::Finfo::APR_DIR | 
Apache::Finfo::APR_CHR | 
Apache::Finfo::APR_BLK | 
Apache::Finfo::APR_PIPE | 
Apache::Finfo::APR_LNK | 
Apache::Finfo::APR_SOCK | 
Apache::Finfo::APR_UNKFILE | 

## Apache::Server Class
#### Apache::Server#error_fname
#### Apache::Server#error_fname=
#### Apache::Server#document_root
#### Apache::Server#loglevel
#### Apache::Server#loglevel=
#### Apache::Server#hostname
#### Apache::Server#path
#### Apache::Server#pathlen
#### Apache::Server#admin
#### Apache::Server#scheme
#### Apache::Server#defn_name
#### Apache::Server#is_virtual
#### Apache::Server#keep_alive_max
#### Apache::Server#keep_alive
#### Apache::Server#limit_req_line
#### Apache::Server#limit_req_fieldsize
#### Apache::Server#limit_req_fields
#### Apache::Server#timeout
#### Apache::Server#keep_alive_timeout
#### Apache::Server#port
#### Apache::Server#defn_line_number

## Apache::Connection Class
#### Apache::Connection#remote_ip
#### Apache::Connection#remote_port
#### Apache::Connection#remote_host
#### Apache::Connection#remote_logname
#### Apache::Connection#local_ip
#### Apache::Connection#local_port
#### Apache::Connection#local_host
#### Apache::Connection#keepalives
#### Apache::Connection#data_in_input_filters

## Apache::Env Class
#### Apache::ENV#[]
#### Apache::ENV#[]=
#### Apache::ENV#all

## Apache::Filter Class
#### Apache::Filter#puts
#### Apache::Filter#insert_tail
#### Apache::Filter#insert_head
#### Apache::Filter#insert_eos
#### Apache::Filter#destroy
#### Apache::Filter#cleanup
#### Apache::Filter#flatten
#### Apache::Filter#length
#### Apache::Filter#empty?
#### Apache::Filter#first_bucket

## Apache::Scoreboard Class
#### Apache::Scoreboard#status
#### Apache::Scoreboard#counter
#### Apache::Scoreboard#pid
#### Apache::Scoreboard#cpu_load
#### Apache::Scoreboard#loadavg
#### Apache::Scoreboard#server_limit
#### Apache::Scoreboard#thread_limit
#### Apache::Scoreboard#access_counter
#### Apache::Scoreboard#total_kbyte
#### Apache::Scoreboard#total_access
#### Apache::Scoreboard#uptime
#### Apache::Scoreboard#restart_time
#### Apache::Scoreboard#idle_worker
#### Apache::Scoreboard#busy_worker

## Apache::AuthnProvider Class
### Method
#### Apache::AuthnProvider#user
#### Apache::AuthnProvider#password
#### Apache::AuthnProvider#realm
#### Apache::AuthnProvider#rethash
#### Apache::AuthnProvider#rethash=

### Const
Const | Description
------|-----
Apache::AuthnProvider::AUTH_DENIED | 
Apache::AuthnProvider::AUTH_GRANTED | 
Apache::AuthnProvider::AUTH_USER_FOUND | 
Apache::AuthnProvider::AUTH_USER_NOT_FOUND | 
Apache::AuthnProvider::AUTH_GENERAL_ERROR | 