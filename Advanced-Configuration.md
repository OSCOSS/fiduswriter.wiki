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
To proxy, we would use the following virtualhost settings in Apache2 (example for SSL encryption given, if you only want http protocol then replace `*:443` with `*:80` and leave out the SSL config variables):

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

Now your site will be accessible from `https://fiduswriter.mydomain.com`, assuming that you have configured your firewall and DNS correctly.  You will probably need an SSL certificate (StartSSL has them for free) so that your users are not bugged by browser warnings.

It should also be possible to proxy fiduswriter as a subdirectory, rather than a subdomain.  In this case you'd use something like this (not fully working, image links broken with following config).

```
<VirtualHost *:443>
    ServerName mydomain.com

    ... # SSL stuff

    # Fiduswriter
    ProxyPass /fiduswriter/ http://localhost:8000/
    ProxyPassReverse /fiduswriter/ http://localhost:8000/
    RedirectMatch permanent ^/fiduswriter$ /fiduswriter/
    RewriteRule ^/fiduswriter/(images|javascripts|stylesheets)(.*) /fiduswriter/$1$2

</Virtualhost>
```



