There is an input element that creates a pop up dialog for the user to select a generic file, which is linked through a property. Use it as follows:

1. In the edit partial for the property that should link to other generic file, put as input type `:select_generic_file`:   
`<%= f.input :related_referenced_by, as: :select_generic_file %>`
2. Add a module defining permitted parameters and a set attribute method for the nested attribute, similar to the following example.   
   ```
   module NestedRelatedOriginals
     extend ActiveSupport::Concern 
      
     module ClassMethods  
       def build_permitted_params
         permitted = super
         permitted << { related_originals_attributes: permitted_related_originals_params }
         permitted
       end      
       def permitted_related_originals_params
         [:id]
       end       
     end 
   
     def related_originals_attributes= attributes
       # do nothing, we don't want to change a linked generic file
     end
   end
   ``` 
3. In `app > forms > karkinos_file_edit_form.rb` add the module as include:  
   
   ```  
   class KarkinosFileEditForm < KarkinosGenericFilePresenter  
     include HydraEditor::Form  
     include HydraEditor::Form::Permissions  
     include AttributeHelper  
     include NestedTitlePrincipals  
     ...  
     include NestedRelatedOriginals  
     ...  
   end
   ```
4. In `app > actors > generic_file_actor.rb` add the property that links to a generic file with `_attributes` added at the end to `ref_attrs`:
   ```
   class GenericFileActor < Sufia::GenericFile::Actor
     
     def update_metadata(attributes, visibility)
       ref_attrs = [:related_hosts_attributes, :related_referenced_by_attributes, :related_originals_attributes]
       ref_attrs.each{ |attr| set_referenced_files(attr, attributes) }
        
       super(attributes, visibility)
     end
     
     ...
   end
   ```

  