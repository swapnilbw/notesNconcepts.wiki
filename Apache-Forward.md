Below is the Configuration added in E2 solr region.
This configuration redirect request from apache to two different solr servers ( old and new) based on url context.
The highlighed text in BLUE is the key configuration.
#########################
# mod_ssl configuration #
#########################
Listen 10.16.140.61:443
<VirtualHost 10.16.140.61:443>
ServerName LPQCLDWA00682.phx.aexp.com
ServerAlias mlesolrms-qa.app.aexp.com
ProxyPreserveHost On
ProxyRequests Off
ProxyPass /mle/solrmaster http://LPQCLDWA00682.phx.aexp.com:18080/mle/solrmaster
ProxyPassReverse /mle/solrmaster http://LPQCLDWA00682.phx.aexp.com:18080/mle/solrmaster
ProxyPass /solr http://LPQCLDWA00682.phx.aexp.com:8983/solr
ProxyPassReverse /solr http://LPQCLDWA00682.phx.aexp.com:8983/solr
CustomLog /logs/httpd-intranet-443/access combined
ErrorLog /logs/httpd-intranet-443/error
DocumentRoot /amex/webroot
SSLEngine on
#SSLProtocol all -SSLv2
SSLProtocol all -SSLv2 -SSLv3
SSLCipherSuite HIGH:MEDIUM
SSLCertificateFile /etc/httpd/conf/mlesolrms-qa.ssl.2015/mlesolrms-qa.app.aexp.com.CRT
SSLCertificateKeyFile /etc/httpd/conf/mlesolrms-qa.ssl.2015/mlesolrms-qa.key
SSLCertificateChainFile /etc/httpd/conf/mlesolrms-qa.ssl.2015/intermediate.crt
</VirtualHost>