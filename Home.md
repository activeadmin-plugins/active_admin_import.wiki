Wiki contains miscellaneous examples of active_admin_import usage.

For default options

```ruby    
    back: {action: :import},
    csv_options: {},
    template: "admin/import",
    fetch_extra_options_from_params: [],
    resource_class: config.resource_class,
    resource_label:  config.resource_label,
    plural_resource_label: config.plural_resource_label,
```    

call without arguments

```ruby
 ActiveAdmin.register Post  do
    active_admin_import
 end
```

FYI, current user should be authorized to perform impiorts


Cancan(can) Example

```ruby
class Ability
  include CanCan::Ability
  def initialize(user)
    ...
    can :import, Payment
    ...
  end
end

```


