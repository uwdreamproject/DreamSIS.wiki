To create a new tenant:

```sql
create database TENANT_NAME;
grant all privileges on `TENANT_NAME`.* to 'USERNAME'@'HOST';
flush privileges;
```

Then initialize the database:

```ruby
Apartment::Tenant.switch "TENANT_NAME"
Apartment::Tenant.adapter.send :import_database_schema  # need to call private method because we're not following regular procedure here
Apartment::Tenant.adapter.seed  # seed the data from seeds.rb (optional)
```