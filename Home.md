# Welcome to the mod_mruby wiki!
## What's mod_mruby
mod_mruby - to provide an alternative to mod_lua.

Apache modules can be implemeted by mruby scripts on Apache HTTP Server 2.2/2.4 installed mod_mruby.

## How to use
### 1. Download
    git clone git://github.com/matsumoto-r/mod_mruby.git

### 2. Compile
    make

### 3. Install
    make install

### 4. Settings
* Add to /usr/local/apache/conf/httpd.conf

        LoadModule mruby_module modules/mod_mruby.so
        # remove comment out if you use .mrb as Web contens
        # AddHandler mruby-script .mrb

    * hook mrb-script on ap_hook_translateName Middle phase

             mrubyTranslateNameMiddle /path/to/file.mrb

### 5. Apache Restart
    /etc/init.d/httpd restart

### 6. Install Test
* [Install Test Page](https://github.com/matsumoto-r/mod_mruby/wiki/Install-Test-Page)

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

* access checker by traffic rate(kbyte/sec)
    ```ruby
    # LoadModule mruby_module modules/mod_mruby.so
    # ExtendedStatus On
    # mrubyAccessCheckerMiddle /var/www/html/traffic_rate_limit.rb

    class Traffic
        def initialize(rate)
            @rate = rate
        end
        def kbcheck
            sb = Apache::Scoreboard.new()
            kbpersec = sb.total_kbyte / sb.uptime * 100
            Apache.errlogger(4, "kbpersec: " + kbpersec.to_s)
            if kbpersec > @rate
                true
            else
                false
            end
        end
    end

    # traffic kbyte / sec is 10000(10MB/sec)
    t = Traffic.new(10000)
    if t.kbcheck
        Apache::return(Apache::HTTP_SERVICE_UNAVAILABLE)
    else
        Apache::return(Apache::DECLINED)
    end
    ```

* access checker by busy worker thread rate or request rate(request/sec)
    ```ruby
    # LoadModule mruby_module modules/mod_mruby.so
    # ExtendedStatus On
    # mrubyAccessCheckerMiddle /var/www/html/worker_rate_limit.rb

    class Worker
        def initialize(rate, count)
            @sb = Apache::Scoreboard.new()
            @myrate = rate
            @mycount = count
        end
        def busycheck
            busyrate = @sb.busy_worker / (@sb.server_limit * @sb.thread_limit) * 100
            Apache.errlogger(4, "busy worker rate: " + busyrate.to_s)
            if busyrate > @myrate
                true
            else
                false
            end
        end
        def accesscheck
            accesspsec = @sb.total_access / @sb.uptime
            Apache.errlogger(4, "access per sec: " + accesspsec.to_s)
            if accesspsec > @mycount
                true
            else
                false
            end
        end
    end

    # busy worker thread rate is 90 and access per sec is 1000
    w = Worker.new(90, 1000)
    if w.busycheck
        Apache::return(Apache::HTTP_SERVICE_UNAVAILABLE)
    elsif w.accesscheck
        Apache::return(Apache::HTTP_SERVICE_UNAVAILABLE)
    else
        Apache::return(Apache::DECLINED)
    end
    ```

## Directive
* [Directive Page](https://github.com/matsumoto-r/mod_mruby/wiki/Directive)

## Functions
* [Functions Page](https://github.com/matsumoto-r/mod_mruby/wiki/Functions)

## Data Structure
* [Data Structure Page](https://github.com/matsumoto-r/mod_mruby/wiki/Data-Structure)