FROM nginx:1.27-alpine
ENV TZ=Asia/Shanghai
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
RUN chmod 755 /usr/share/nginx/html && chmod 644 /usr/share/nginx/html/index.html
EXPOSE 5200
