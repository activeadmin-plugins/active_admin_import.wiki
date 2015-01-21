```ruby
 ActiveAdmin.register Post  do
        active_admin_import validate: true,
            template_object: ActiveAdminImport::Model.new(
                force_encoding: :auto
            )
 end
```