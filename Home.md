coming soon.

  
    1. Connection Types

      Web Servers       OwnServers           Web Servers     OwnServers
       on Internet      on Internet           on Internet    on Internet
         ^                 ^                         ^       ^
         |                 | on Local                |       | on Local
         |                 | ^                       |       | ^
         |  Type:          | |          Type:        |       | |
         | [Proxy]         | |         [Transparent] |       | |
         |   +----------+  | |                 +----------+  | |
         +---|          |  | |                 |          |  | |
             | skipper  |==+ |                 | skipper  |==+ |
             | Gatewy   | :  |                 | Gatewy   | :  |
         +-->|          |====+                 |          |====+
         |   +----------+                      +----------+
         |         <reverse proxy>                   ^   <reverse proxy>
         |                                           |
         |                                           |
         |                                           |

    *1) This system has 2 connection types.
        and can has some accepted IPaddr/Port if server has multi IP-address,
        and can use some upstream own address by ACL. so that at upstream swith, can operate routing.
    *2) Forward and Reverse Proxy can operate "simultaneously".
        When using ReverseProxy, it are distributed by ACL, for exmaple OwnPort and host.
    *3) Supported HTTP/1, HTTP/2, WebSocket, Ftp on HTTP.
    **) Of course, can Filtering by ACL, Authentification of proxy, SSL Intercept.
        and can change HTTP header.

    2. Plugin for User Library
    
