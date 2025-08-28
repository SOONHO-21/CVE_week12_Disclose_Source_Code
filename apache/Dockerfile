FROM httpd:2.4.59

# htpasswd 유틸 설치 (필요없으면 빼도 됨)
RUN apt-get update && apt-get install -y apache2-utils && rm -rf /var/lib/apt/lists/*

COPY vulnerable.conf /usr/local/apache2/conf/extra/vulnerable.conf

RUN echo "ServerName localhost" >> /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule rewrite_module/LoadModule rewrite_module/' /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule proxy_module/LoadModule proxy_module/' /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule proxy_fcgi_module/LoadModule proxy_fcgi_module/' /usr/local/apache2/conf/httpd.conf \
 && echo "Include conf/extra/vulnerable.conf" >> /usr/local/apache2/conf/httpd.conf

EXPOSE 80
CMD ["httpd-foreground"]