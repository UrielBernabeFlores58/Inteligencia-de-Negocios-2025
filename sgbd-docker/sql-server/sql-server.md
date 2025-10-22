docker run -e  "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Mipassw0rd123" \
-p 1450:1433 --name mysqlBi \
-v sqlserver-volume:/var/opt/mssql  \
-d  mcr.microsoft.com/mssql/server:2022-latest


-- este es el que use yo

```sql
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P@ssw0rd123! `
   -p 1450:1433 --name mysql1 `
   -d mcr.microsoft.com/mssql/server:2022-latest
``` 

variante
```sql
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P@ssw0rd123! `
   -p 1450:1433 --name mysql1 `
   -d d1d2f 
``` 