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

There will be two default properties: Title and Date Added. 

Add new properties by dragging and dropping them into the designated area.
Give the template a name.
Click Save.

Note:
In case the instance is planned to be in Arabic by default, the template and properties should be created in latin characters then translated into Arabic, otherwise it is going to trigger a bug. Developers are working to fix it.
When you add a select or multi-select property to a type, you will see a field titled Thesauri in which you can select a Thesaurus or a Template that you have already created. See the section on create thesauri for more information on how to create these thesauri.





****Create thesauri
A thesaurus in Uwazi is a list of terms that you have referenced as properties when creating your entity types. 
E.g: You may want to create a thesaurus for countries so you can refer to this list when you add the country property to your document template.  Using thesauri will make data entry and retrieval more precise, coherent and easy. 
You can use the same thesauri across the templates by calling a thesaurus from a property, thus creating connections between different types of information by a common property. 
To create a thesaurus;
Click on “settings”
Click on “thesauri” under the Metadata section

click on “add thesaurus
write the name of the thesaurus; e.g. Type of testimony
 Add some items to this thesauri like “testimony of victims” “testimony of family” etc. 
click ‘save’ when finished. 

 
Nested options in thesauri
For big thesauri, grouping values in groups makes information more accessible. In the thesauri creation interface, there is a "Create group" at the bottom action buttons and some controls to move items around:

 
Which gets render as a filter:


Importing new thesauri from CSV files
This feature allows you to import terminology lists in different languages from a CSV file into an Uwazi thesaurus. You can import data into a new or existing thesaurus.
 

Preparing the CSV file
The CSV file should have a separate column for each language you want to import, the language should be used as the name of the column. Each row contains a term and its translations in different languages.
Here's a sample CSV file viewed as plain text:
Here's a sample CSV file viewed as plain text:
English,French,German
Man,Homme,Mann
Woman,Femme,Frau
Child,Enfant,Kind
 
Here's the same file viewed in a spreadsheet program:

Importing data into an existing thesaurus
To import data from a thesaurus you have already created, first;
go to " settings"
click "thesauri"
Select the thesaurus you want to add data to.
At the bottom, you will see an import button
When you click the button, you'll be prompted to select the csv button to import.
 
 
 
 
 
 
 
 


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

