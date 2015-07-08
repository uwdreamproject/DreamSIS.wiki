To create a new tenant:

```sql
create database TENANT_NAME;
grant all privileges on `TENANT_NAME`.* to 'USERNAME'@'HOST';
flush privileges;
```