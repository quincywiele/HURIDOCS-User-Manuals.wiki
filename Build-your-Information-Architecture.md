**Create templates**
Templates are the foundation of your Uwazi platform as they allow you to attribute consistent, structured metadata to your documents and entities. Within each template, you can assign a variety of properties like:
* Text
* Numerics
* Select (needs thesaurus)
* Multi-select (needs thesaurus)
* Date, date range, multi date, multi date range
* Rich text
* Geo-location
* External links
* Media (for video and audio embedding or self hosting)
* Relationship - allow you to use items from another template as thesaurus items

****To create a template:****
1. Click on “settings”
2. Click on Templates in the Metadata section
3. Click “add templates”

![](https://github.com/quincywiele/HURIDOCS-User-Manuals/blob/master/119.png)

There will be two default properties: Title and Date Added. 

Add new properties by dragging and dropping them into the designated area.
Give the template a name.
Click Save.

Note:
In case the instance is planned to be in Arabic by default, the template and properties should be created in latin characters then translated into Arabic, otherwise it is going to trigger a bug. Developers are working to fix it.
When you add a select or multi-select property to a type, you will see a field titled Thesauri in which you can select a Thesaurus or a Template that you have already created. See the section on create thesauri for more information on how to create these thesauri.


Create relationship types
Connections in Uwazi link two pieces of information in your collection. It could link a paragraph in one document to a separate document or a word to an entity. 

To name your connections; 
Click “settings”
Click on “relationship types” 
Add the type of connections. Once you have named them, you can begin to create connections.

Connect properties in two different templates
Uwazi uses a relationship field in templates. This has some clear advantages like
The allowed targeted entities can be used to ensure only connections to one type of template can be made
For example: We have a type “country” and we want to add that property to another type- a person. By specifying the select list “Country”, your users will only be able to use country for this field. 
A relationship type can be defined as well now. 


Relationship fields will now behave as a regular multi select while at the same time, create particular relationships that will be displayed like this:

 

You can configure your relationship fields for existing sets of connections to be displayed as a multiselect field like this;
 these connections were added as they were signatories of a document.

