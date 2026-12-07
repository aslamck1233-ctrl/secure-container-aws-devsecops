# 1. Use the small, secure base
from nginx:1.25.3-alpine

#To update all application 
run apk update && apk upgrade 

# 2. Create your user
run addgroup -S tcsgroup && adduser -S tcsuser -G tcsgroup

# 3. Set the home folder and copy files
workdir /usr/share/nginx/html
copy --chown=tcsuser:tcsgroup . .

# 4. FIX EVERYTHING: Change port to 8080 AND move the PID file to /tmp
run sed -i 's/listen       80;/listen       8080;/g' /etc/nginx/conf.d/default.conf && \
    sed -i 's|/var/run/nginx.pid|/tmp/nginx.pid|g' /etc/nginx/nginx.conf && \
    chown -R tcsuser:tcsgroup /var/cache/nginx /var/log/nginx /tmp

# 5. Switch to your non-root user
user tcsuser

# 6. Expose 8080 port
expose 8080
