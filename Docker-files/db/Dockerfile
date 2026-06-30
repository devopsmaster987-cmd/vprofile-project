FROM mysql:8.4.10
LABEL "Name"="Abdul Samad"
LABEL "Project"="My Sql"
VOLUME /var/lib/mysql
COPY db_backup.sql /docker-entrypoint-initdb.d/db_backup.sql
ENV MYSQL_ROOT_PASSWORD=vprodbpass
ENV MYSQL_DATABASE=accounts