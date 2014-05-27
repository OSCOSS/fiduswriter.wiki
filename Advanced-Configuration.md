# Advanced Configuration

## Running behind a proxy
Running fiduswriter locally is good for testing but for deployment it's often desirable to put a service behind a proxy.  There are various ways of doing this but the aim is similar, to turn the link:
`http://localhost:8000`
into something like:
`https://fiduswriter.mydomain.com`
You'll notice that in this example, the `http` has changed to `https`, giving an encrypted connection and that the address is internet accessible whereas before it was only accessible to the local computer (or subnet in some cases).  It is very useful to have your proxy encrypt the connection to stop passwords being sent in the clear.  Also notice that the port has changed from `:8000` to `:443` (this is implicit as https is over port 443.  This change is also important as it allows hosts behind firewalls to more easily access your site.

### Apache2
To run a proxy, we use the `Proxypass` and `ProxypassReverse` Syntax in Apache2.
Let's say that fiduswriter is running on `http://localhost:8000`.
To proxy, we would use the following virtualhost settings in Apache2 (example for SSL encryption given):

```
<VirtualHost *:443>
    ServerName fiduswriter.mydomain.com

    SSLProxyEngine On
    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
    SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key

    # Fiduswriter
    ProxyPass / http://localhost:8000/
    ProxyPassReverse / http://localhost:8000/

</VirtualHost>
```





