```ruby   
 ActiveAdmin.register Post  do
        active_admin_import validate: true,
            template_object: ActiveAdminImport::Model.new(
                hint: "upload csv file with posts"
                allow_archive: false
            )
 end
```