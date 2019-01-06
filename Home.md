coming soon.

This system has powerful proxy functions. Apart from that, this system divides client---web-server connection like below,  
[client] ---conn#1--- [Skipper] ---conn#2--- [Server]  
This means that we can customize with conn#2. for example, we can apply MPLS-path, NG-TCP, other else as gateway of overlay-net.  In other words, This system will be Next Generation Variable Gateway with security. so that I need new idea as new variable gateway and working member with me to provide New Value to the world.   

    1. Summary
      Skipper is Valued-Secure Web Gateway and has specific any function below.

      1) Supported HTTP/2 intercept(decode) and WebSocket, of couse HTTP/1, FTP.  
      2) To enbbed User Library is possible.   
      3) Filterling  
        - Now Skipper dont have URL-Filtering DB, But Skipper can filter WebRequest by ACL that Client set, 
          Filter Target:  below ACL
        - Skipper can filter WebRequest by [Snort] Rules and Reputation.
            as forward-proxy: upstream-direction only(home_net->external_net),   
            as reverse-proxy: upstream-direction only(external_net->home_net)  
        * When blocking, this system doesnot display blocking-page, only disconnecting.
      4) Multiple Authentiations(LDAP/NTLM/Private)    
      5) Detailed Logging for SIEM.  
      6) Cache for static contents.  
      7) Rich Setting GUI.  
      8) Multi-environment as Windows, Linux.  
      9) [New R02] Preverse Proxy function!  


    2. Connection Types
    ----------------------------------------------------------------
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
        and can use some upstream own address(outgoing address) by ACL.
        so that at upstream swith, can operate routing.
    *2) Forward and Reverse Proxy can provide "simultaneously".
        When using ReverseProxy, it are distributed by ACL, for exmaple OwnPort and host.
    *3) Supported HTTP/1, HTTP/2, WebSocket, Ftp on HTTP.
    **) Of course, can Filtering by ACL, Authentification of proxy, SSL Intercept.
        and can change HTTP header.


    3. Plugin for User Library
    ----------------------------------------------------------------
      you can have hook functions below.

    3-1. http request
      1) receive http-request-header.
      2) [hook] requestHttpPreFtr(ProxyRequest *req, int &res)
           you can intercept this request, and can continue to (3) operation by return code.
      3) filter http-request-header
      4) [hook] requestHttpPostFtr(ProxyRequest *req, int &res)
           you can intercept this request, and can continue to (5) operation by return code.
      5) receive http-request-body.
         :

    3-2. web socket
         :
         : header opreation
         :
      1) [hook] recvWebSocketClt(ProxyRequest *req, int &res)
           when receiving datas from client.
           you can intercept this message, and can continue to proxy operation by this system.
      2) [hook] recvWebSocketSrv(ProxyRequest *req, int &res)
           when receiving datas from web-server.
           you can intercept this message, and can continue to proxy operation by this system.

    3-3. when not decoding https
      1) [hook] recvTcpClt(ProxyRequest *req, int &res)
           after exchanging CONNECT, you can receive raw datas from client.
           you can intercept this message, and can continue to proxy operation by this system.
      2) [hook] recvTcpSrv(ProxyRequest *req, int &res)
           after exchanging CONNECT, you can receive raw datas from web server.
           you can intercept this message, and can continue to proxy operation by this system.

    3-4. timeout
      1) [hook] timeoutCom(time_t lastAccessTime)
           when there's no receiving data from client and web-server.
           you can intercept this event, and can continue to proxy operation by this system.

    3-5. initialize and terminate
      1) [hook] proxylet_init(const char *curdir)
        you can initialize for your function. for example, you can also load library.
      2) [hook] proxylet_term()
        you can handle at terminating this system.

    3-6. Basic
      1) you can continue to next operation by this system and terminate your operation.
      2) you have function of receiving and sending by ProxyRequest class.
       for example,
          bool recvFromClt(int rlen, bool partial, int timeoutmili, char **recvbuf, int &recvlen)
          bool recvFromSrv(int rlen, bool partial, int timeoutmili, char **recvbuf, int &recvlen)
          bool sndToClt(char  *buf, int sndlen, int timeoutmili)
          bool sndToSrv(char  *buf, int sndlen, int timeoutmili)
          bool recvWebSockHdrFromClt(int timeoutmili, WebSockHdr &hdr)


    4. Condition types of ACL
    ----------------------------------------------------------------
      srcipv4       A.B.C.D
      srcipv4scp    A.B.C.D-A.B.C.D
      srcipv6       X:X::X:X
      srcipv6scp    X:X::X:X-X:X::X:X
      srcgeo        Country code (2 charctor)
      dstipv4       A.B.C.D
      dstipv4scp    A.B.C.D-A.B.C.D
      dstipv6       X:X::X:X
      dstipv6scp    X:X::X:X-X:X::X:X
      dstport       Number(0-65535)
      dstgeo        Country code (2 charctor)
      ownipv4       A.B.C.D
      ownipv6       X:X::X:X
      ownport       Number(0-65535)
      protocol      http|https|ftp
      url           string
      host          string
      reqhdr        http/1 request header
      reshdr        http/1 response header
      reqhdr2       http/2 request header
      reshdr2       http/2 rexponse header
      query         string for filtering http request query
      reqbody       string for http request body
      resbody       string for http response body
      wday          0-6 for Sunday,...,Saturday
      daytime       day time
      reqwebsock    now making, coming soon.  
      reswebsock    now making, coming soon.  