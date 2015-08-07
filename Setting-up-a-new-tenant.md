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
Apartment::Tenant.seed  # seed the data from seeds.rb (optional)
```

If you need to populate sample data:
```ruby
PopulateSampleData.generate_all(10) # change number to define how many random participants to create
```

Other configuration needed:
* Add subdomain to load balancer config
* Add callback URL to OAuth providers