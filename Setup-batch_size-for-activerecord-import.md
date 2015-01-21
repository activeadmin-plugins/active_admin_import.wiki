# Setup batch_size for activerecord-import 
```ruby
ActiveAdmin.register Post  do
       active_admin_import  validate: false,
                            csv_options: {col_sep: ";" },
                            batch_size: 1000

end
```