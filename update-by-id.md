before each bulk insert we're deleting records with the same ids
```ruby
     ActiveAdmin.register Post  do
        active_admin_import({
            before_batch_import: ->(importer) {
                Post.where(id: importer.values_at('id')).delete_all
            }
        })
     end
```