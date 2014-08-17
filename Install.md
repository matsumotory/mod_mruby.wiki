## Quick Install using Docker
### Use docker images example
```bash
docker pull matsumotory/mod-mruby
docker pull matsumotory/ngx-mruby
docker run -d --name name1 matsumotory/mod-mruby
docker run -d --name name2 matsumotory/mod-mruby
docker run -d --name name3 matsumotory/mod-mruby
docker run -d -p 80:80 --link name1:proxy1 --link name2:proxy2 --link name3:proxy3 matsumotory/ngx-mruby
curl http://127.0.0.1/mruby-proxy
```
### Use docker build
```bash
git clone git@github.com:matsumoto-r/mod_mruby.git
cd mod_mruby
# Edit apache config and Ruby script
vi docker/conf/mruby.conf
vi docker/hook/$(your_script).rb
docker build -t local/mod-mruby .
docker run -d -p 80:80 local/mod-mruby
curl http://127.0.0.1/mruby-hello
```
### Others
- [Install ngx_mruby and mod_mruby using docker (in Japanese)](http://blog.matsumoto-r.jp/?p=4326)
- [Install mod_mruby using Docker (in Japanese)](http://inokara.hateblo.jp/entry/2014/02/28/235428)
- [Install mod_mruby using Test-Kitchen into Vagrant (in Japanese)](http://qiita.com/sawanoboly/items/70dc750858e426566a41)
- [Install mod_mruby on AWS (in Japanese)](http://qiita.com/hkusu/items/09d0515c80206d264bee)

## Install
### 1. Download
    git clone git://github.com/matsumoto-r/mod_mruby.git

- if you want __more features__, you can get [mrbgems](https://github.com/mruby/mruby/wiki/Related-Projects) and write to [build_config.rb](https://github.com/matsumoto-r/mod_mruby/blob/master/build_config.rb)
- for example, use mruby-io and implement [file base access check like .htaccess](https://gist.github.com/matsumoto-r/7150832).
- default mrbgems
  - gembox: mruby/mruby default mrbgems, mruby-randoma, mruby-env, mruby-print...
  - mruby-process: Process ::fork, ::kill, ::pid, ::ppid, ::waitpid...
  - mruby-pack: pack, unpack...
  - mruby-env: use environment value
  - mruby-dir: Dir class
  - mruby-digest: MD5, RMD160, SHA1, SHA256, SHA384, SHA512 and HMAC Digests
  - mruby-json: JSON::parse, JSON::stringify
  - mruby-redis: Redis#set, get, [], []=...
  - mruby-vedis: Vedis#set, get, [], []=...
  - mruby-memcached: Memcached#set, get, [], []=...
  - mruby-sleep: sleep, usleep...
  - mruby-userdata: https://github.com/matsumoto-r/mruby-userdata
  - mruby-onig-regexp: regexp engine
  - mruby-io: https://github.com/iij/mruby-io
- __We should implement ngx_mruby/mod_mruby extensions as mrbgems, as possible.__
- __We recommend the contribute to mruby by implementing mrbgems.__

### 2. Auto Build
    cd mod_mruby
    sh build.sh
##### Or set apxs or apachectl path
    APXS_PATH_ENV='--with-apxs=/usr/local/apache/bin/apxs' APACHECTL_PATH_ENV='--with-apachectl=/usr/local/apache/bin/apachectl' sh build.sh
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