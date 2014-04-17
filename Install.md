## Quick Install using Docker

- [Build mod_mruby using Docker (in Japanese)](http://inokara.hateblo.jp/entry/2014/02/28/235428)

## Install
### 1. Download
    git clone git://github.com/matsumoto-r/mod_mruby.git

### 2. Auto Build
    cd mod_mruby
    sh build.sh

### 3. Test Settings
* Add to httpd.conf

    ```apache
    LoadModule mruby_module modules/mod_mruby.so
    AddHandler mruby-script .rb  
    ```
or hook from a handler phase
    ```apache
    LoadModule mruby_module modules/mod_mruby.so
    <Location /mruby-test>
        mrubyHandlerMiddle /path/to/test.rb
    </Location>
    ```
or cache enabled
    ```apache
    LoadModule mruby_module modules/mod_mruby.so
    <Location /mruby-test>
        mrubyHandlerMiddle /path/to/test.rb cache
    </Location>
    ```
        
* test.rb copy   

        cp -p test/test.rb $(APACHE_DOCMENT_ROOT)/.

### 4. Apache Restart
    service httpd restart

### 5. Access URL by Browser
```
curl http://127.0.0.1/test.rb
```
or
```
curl http://127.0.0.1/mruby-test
```

### Manual Build      
* mruby/mruby build

        cd mod_mruby
        git submodule init
        git submodule update
        cd mruby
        rake
        cd ..

* configure

        ./configure

* using mruby/mruby

        make
        make install

## Example
* Selecting vhost area like mod_vhost_alias(hook on translatename)
    ```ruby
    r = Apache::Request.new()
    s = Apache::Server.new()

    r.filename = s.document_root + "/" + r.hostname + "/" + r.uri

    Apache::return(Apache::OK)
    ```
* Proxy balancer like mod_proxy_balancer(hook on translatename)
    ```ruby
    backends = [
        "http://192.168.0.101:8888/",
        "http://192.168.0.102:8888/",
        "http://192.168.0.103:8888/",
        "http://192.168.0.104:8888/",
    ]
 
    # write balancing algorithm here.
 
    r = Apache::Request.new()
 
    r.handler  = "proxy-server"
    r.proxyreq = Apache::PROXYREQ_REVERSE
    r.filename = "proxy:" + backends[rand(backends.length)] + r.uri
 
    Apache::return(Apache::OK)
    ```
