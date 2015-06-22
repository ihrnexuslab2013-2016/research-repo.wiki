# How to write metadata YAML files

In Karkinos, YAML files specify which metadata fields are displayed for certain resource types. YAML files are recognized by their names: for the resource type "Article", the YAML file has to be called article.yml, for "Book Chapter" the file is called book_chapter.yml, etc.

Metadata YAML files are stored in the folder: `/metadata/type`.

Metadata YAML files have two first level elements: `type_name` and `fields`. `type_name` specifies the type a file describes (e.g. "Article" or "Book Chapter"). `fields` specifies a list of metadata fields that should be displayed for a certain resource type. Each element in the list has to have an attribute `name` that defines the metadata field to display. The metadata fields has to be one of the properties defined for the generic file object. The following properties can be used:

* `resource_type`
* `use`
* `title_principals`
* `title_uniforms`
* `abstract`
* `access_condition`
* `genres`
* `language_of_resources`
* `location_of_resources`
* `names`
* `notes`
* `statement_of_responsibility`
* `note_groups`
* `edition`
* `frequency`
* `date_issued`
* `parts`
* `form`
* `reformatting_quality`
* `media_type`
* `related_hosts`
* `related_referenced_by`
* `related_originals`
* `related_formats`
* `related_versions`
* `related_precedings`
* `related_references`
* `related_reviews`
* `related_series`
* `related_succeedings`
* `subject_topics`
* `subject_geographics`
* `subject_temporals`
* `subject_titles`
* `subject_geographic_codes`
* `subject_hierarchical_geographics`
* `cartographics`
* `subject_occupations`
* `subject_genres`
* `table_of_contents`
* `target_audience`

In addition to the `name` attribute, you can specify a `label` attribute that defines what label should be used when displaying the metadata field:

    - name: resource_type
      label: Type of Resource

There are two metadata fields that have an extra attribute: `names` and `note_groups`. Those attributes provide information that is usually defined through attributes or subelements in MODS XML. The `names` element has an additional property called `role` that should contain a value from the [MARC code list for relators] (http://id.loc.gov/vocabulary/relators.html) (e.g. "Creator" or "Composer"). `note_groups` has an additional attribute called `type` that specify the type of a note (e.g. "bibliography").

    - name: names
      label: Creator
      role: Creator
    
    - name: note_groups
      label: Bibliography notes
      type: bibliography

## Example YAML file

    ---
    type_name: Article
    
    fields:
      - name: resource_type
        label: Type of resource
      
      - name: use
        label: Conceptual Use
      
      - name: title_principals
        label: Principal Title
      
      - name: abstract
        label: Article abstract
      
      - name: cartographics
      
      - name: names
        label: Creator
        role: Creator
    
      - name: note_groups
        label: Director
        type: director
    ...

## Notes

* Make sure to include the `resource_type` attribute in every metadata scheme. Otherwise you won't be able to see the type of a resource in the details page, nor will you be able to change it.