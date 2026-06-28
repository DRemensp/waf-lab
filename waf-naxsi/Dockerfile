# 1. Nimm ein nacktes Ubuntu (oder Debian/Alpine)
FROM alpine:latest

RUN apk add --no-cache nginx nginx-mod-http-naxsi openssl && \
    mkdir -p /etc/nginx/ssl /run/nginx

COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 443

CMD ["nginx", "-g", "daemon off;"]
