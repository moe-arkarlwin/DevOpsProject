FROM mysql/mysql-server:latest
LABEL authors="Dr. Moe Ar Kar Lwin"
COPY test_db.sql /docker-entrypoint-initdb.d
COPY user.sql /docker-entrypoint-initdb.d
WORKDIR /tmp
ENV MYSQL_ROOT_PASSWORD root