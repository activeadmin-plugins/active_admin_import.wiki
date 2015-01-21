```ruby
    ActiveAdmin.register Post  do
        active_admin_import validate: true,
            template_object: ActiveAdminImport::Model.new(
                hint: "file encoded in ISO-8859-1",
                force_encoding: "ISO-8859-1"
            )
    end

```