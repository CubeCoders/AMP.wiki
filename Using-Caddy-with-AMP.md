To use Caddy with AMP you can download the latest version from https://caddyserver.com/ or compile it yourself.

The configuration file below is experimental but should work, just change the domain at the top to yours.  Caddy automatically handles Let's Encrypt certificates and requires port 80 or 443 to complete the challenge.


Example Configuration
```
amp.yourdomain.com {
    @proxyamp {
        not path /shared/*
    }
    reverse_proxy @proxyamp localhost:8080

    route /shared/* {
        root * /opt/cubecoders/amp/shared/WebRoot/
        uri strip_prefix /shared
        file_server
    }
    
    handle_errors {
        @502 {
            expression {http.error.status_code} == 502
        }
        root * /opt/cubecoders/amp/shared/WebRoot
        rewrite @502 /NotRunning.html
        file_server
    }
}
```
