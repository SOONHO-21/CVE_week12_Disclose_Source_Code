FROM httpd:2.4.59

# 유틸 설치 (테스트 편의용)
RUN apt-get update && apt-get install -y apache2-utils perl && rm -rf /var/lib/apt/lists/*

# 취약/방어 conf 복사
COPY vulnerable.conf /usr/local/apache2/conf/extra/vulnerable.conf

# Apache 기본 설정 조정 + 필요한 모듈 강제 활성화
RUN echo "ServerName localhost" >> /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule rewrite_module/LoadModule rewrite_module/' /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule proxy_module/LoadModule proxy_module/' /usr/local/apache2/conf/httpd.conf \
 && sed -i 's/^#LoadModule proxy_fcgi_module/LoadModule proxy_fcgi_module/' /usr/local/apache2/conf/httpd.conf \
 && echo "LoadModule cgid_module modules/mod_cgid.so" >> /usr/local/apache2/conf/httpd.conf \
 && echo "Include conf/extra/vulnerable.conf" >> /usr/local/apache2/conf/httpd.conf

# PoC용 CGI 스크립트 생성
RUN mkdir -p /usr/lib/cgi-bin \
 && printf '#!/usr/bin/perl\nprint "Content-Type: text/html\\n\\n";\nprint "Hello from Perl CGI\\n";\n' \
    > /usr/lib/cgi-bin/test.cgi \
 && chmod +x /usr/lib/cgi-bin/test.cgi

EXPOSE 80
CMD ["httpd-foreground"]