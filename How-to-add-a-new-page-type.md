When adding a new basic page type (has only name, description, and content fields) these are the files which need to be updated to make everything work:

### After scaffolding a new type... 
For example, after running: ```rails g scaffold Encounter name:string description:text content:text user:references``` you would need to update:

**(type)_controller.rb**

This needs to be updated such that it uses the shared templates in the ```index```, ```show```, ```new```, and ```edit``` functions and builds a link on create when the correct params are present. It will also need to have the referrer params added to the list of trusted params and a function which sets the related instance variables. ```load_and_authorize_resource``` with CanCanCan.

Since shared templates are used, the corresponding ones in the views folder for that type may be deleted.

**(type).rb**

In the model: include the ```Linkable``` concern, add the ```belongs_to``` relationship, and define ```MOTIF_COLOR```.
```ruby
class Encounter < ApplicationRecord
  include Linkable
  belongs_to :user

  MOTIF_COLOR = 'red'
end
```

**ability.rb**

Add the new model to the list of Models a user can ```:manage```.
```ruby
can :manage, Encounter, user_id: user.id
```

**user.rb**

Add the ```has_many``` relationship.
```ruby
has_many :encounters, dependent: :destroy
```

**Linkable.rb**

Add the ```has_many``` incoming and outgoing relationships.
```ruby
has_many :outgoing_encounters, through: :outgoing_links, source: :linkable, source_type: "Encounter"
has_many :incoming_encounters, through: :incoming_links, source: :origin, source_type: "Encounter"
```

**_modal_form.html.erb**

Add an ```<option>``` to the ```.custom-select``` select element using the pluralized form of the type's name.
```html
<option value="encounters">Encounters</option>
```

**_referred_new_modal.html.erb**

Add an element for the new type to the ```.modal-body```. You might have to make a new parent ```.row``` element. Try to keep the standard Note type at the bottom of the file.
```html.erb
<div class="col">
  <%= link_to new_encounter_path(referrer_id: referrer_id, referrer_type: referrer_type), class: 'new-bubble' do %>
    <div class="card link-card encounter-card card-motif-<%= Encounter::MOTIF_COLOR %>">
      <div class="card-body">Encounter<i class="material-icons">add</i></div>
    </div>
  <% end %>
</div>
```

**_related_left.html.erb** or **_related_right.html.erb**

Render the ```related_list_card``` partial in one of these.
```erb
<% if local_assigns.has_key?(:encounters) && !encounters.empty? %>
  <%= render 'shared/related_list_card', type_class: Encounter, objects: encounters, path: encounters_path, new_path: new_encounter_path,
                                         referrer_id: referrer_id, referrer_type: referrer_type, show_unlink: show_unlink %>
<% end %>
```

**show.html.erb** and **edit.html.erb**
Update the

**home.html.erb**

Add the ```.stat-pair``` element and render the ```related_list_card``` partial inside the ```.center-col```.
```html.erb
<div class="stat-pair">                    
  <div class="stat-bubble bg-<%= Encounter::MOTIF_COLOR %>">Encounters</div>
  <div class="stat-bubble bg-<%= Encounter::MOTIF_COLOR %>"><%= current_user.encounters.count %></div>
</div>
```
```html.erb
<%= render 'shared/related_list_card', type_class: Encounter, objects: current_user.encounters.order(updated_at: :desc).last(5), path: encounters_path, new_path: new_encounter_path %>
```


***
Any work done to reduce this list is valuable.