**Import documents into Uwazi**
Uwazi currently only supports uploading PDF text. By only using PDF, Uwazi is able to carry out numerous functions on the document like conducting full text search, create a table of contents, text references and other functions.

Other text formats like ._doc, .txt, .odt, .jpg_ can be included in your document collection as an attachment to your PDF document. This can help you archive the original document. 

You can convert any Uwazi entity into a PDF by uploading a “main file”.


Once the PDFs are ready, you have to upload them. To do this;
Click on the upload icon, besides ‘setting’
You can either drag or drop your PDF files into the designated box or you can browse your local files and select which ones you want to upload 


Your files will be added to the upload section of Uwazi, but they will not be published until you assign a template and click publish.
 
Import documents and corresponding metadata from a CSV file 
It is useful to create a list (separate from the CSV file) of templates/formats that are to be migrated, mentioning type of field and name of field in Uwazi.

To import a CSV file, click on the "Private documents" icon and then "Import".



**Guidelines and Conventions**

Save your file as a CSV (Comma Separated Values). CSV files are easier for Uwazi to retrieve infromation from. 
Data Migration (from your computer to Uwazi) works most effectively when documents have the same name. It is important to create a structure in Uwazi with the same field names as the column headers in the CSV file. You are able to change the fields later if you choose. 
The order of columns is not important. Uwazi will import data into the correct columns automatically
“Title” is required and serves to identify your record It does not have to be unique.
The “Date Added” is filled automatically by Uwazi
Names of columns should not be left empty. They also should use the actual property name and key value of the template field
The pipe symbol: [|]  is to be used as a separator in a field with multiple values.
To import geolocation data, the coordinates data should be included in one column with the latitude coordinates first and the longitude coordinates next with no spaces, separated by the pipe symbol. In the CSV file, this column should be named 'geolocation'.
For links to external documents, use the convention [Name](link), for example [HURIDOCS Micro-thesauri](https://www.huridocs.org/resource/micro-thesauri/). These links are to be migrated to a Rich Text field in Uwazi.
It is possible to import different CSV files into the same template.

If the various columns in the CSV file are to be migrated to different templates in Uwazi one should split the CSV file so that the data for each template are in separate CSV files.
After an import has been done, editing of records should take place within Uwazi. A feature to update a set of imported records is under development.
If the source data is in different languages, these languages should be configured beforehand in Uwazi.
The data in different languages should be on their own columns with the column heading/title separated by a double underscore i.e title__en, title__fr, title__ar i.e 
Attachments can be imported as a ZIP file of PDFs. There should be a CSV file with the title of the record to which the attachment is to be linked and the name of the file.
Multiple dates within one field is not yet supported.

Related issues:
A feature under development is export of structure and export of all data.
Another feature is importing only thesauri as documented on https://github.com/huridocs/uwazi/wiki/Import-thesauri-from-CSV. This will also allow to import terminology lists in different languages. HURIDOCS has developed 48 micro-thesauri for the documentation of human rights violations. They are available in several languages as CSV files, see https://www.huridocs.org/resource/micro-thesauri/.
Different fields in Uwazi can be linked to the same thesaurus.
For exceptional situations occurring in particular instances we seek to make “work arounds” rather than new features which take more time.

**Upload supporting files to a document or entity**
To share information with users, you may want to attach files to your document or entity. Your users will see the attached document when they read the document. 

****To upload a file to your document or entity****:
Select the file you want to supplement
Select “add file” (* ensure that this is a file that will be accessible only for the current interface language)
Select Add to all languages if you want this file to be displayed in all interface languages for this document/entity?? *Note: The option Add to multiple languages will only be available if your instance has more than one UI Language.
Select what you would like to upload

Visitors will see the attached files under the Downloads section under the Information tab.
Publish documents
In order to publish your documents, there needs to be a template and some metadata assigned to it.
Select the document you want to edit
Make your edits in the Right Sidebar
Click Save

Once you have finished adding properties to your unpublished documents, you can choose to publish or unpublish a document by clicking on the “publish/unpublish” button:










**Create entities**
In Uwazi, creating entities will enable you to create entities that include:
* A specific person
* A specific event
* Courts
* Cases 

Before you create a new entity, make sure you have created your entity template already.

****To create a new entity,****
Click on the ‘upload’ button
Give the entity a title, indicate the kind of entity and add other characteristics you want to include
Click the Save button once you are finished. 


Now you’re ready to start configuring Uwazi to organise your information! 
 
The first thing to do is create an entity template. Templates serve as “containers” for your information and they are based on your data model. 

**** To create a template****; 
click on settings
Click on ‘templates’ under the Metadata section
click on “add template”
Each template needs “properties.” These properties represent a type of metadata that you want to capture and potentially analyse.
 There are 15 different properties for you to select from. 
 To see more information on creating a template, please visit: https://github.com/huridocs/uwazi/wiki/Create-templates

**Configure filters**
To determine which types of documents and entities are going to be displayed atop the filtering options in the library,
Click on “settings”
Click on “Filters”

For each document or entity you want your users to be able to filter; drag and drop that item from the “Document and Entity types”  to the Filters.
You can further organize filters by creating Groups of Filters under one label. 
Users of your collection will be able to use the filters you have defined now. 



**Default filters**
You can edit the default filters in your documents and entities by;
Click on settings
Click on Filters
Open the file you want to edit the filter. You will see “Default Filter”




These filters are presented to the users of your collection when no document or entity is selected. This option is best used when you want to apply relevant filters to several documents and entity types. 

**Filter**
Filters are a great way to manage your collection of documents as they make it easier for the user to find the documents they are searching for. Filters are based on the properties assigned to each document or entity. 
To use the filters;
Click on a document or property type from the filter menu. This will search for every document or entity that belongs to that fitler

The side panel will update with additional filters to further expand your search.
These additional filters are properties assigned to each document or entity in the “settings”
You can review how to create document templates or how to create entity templates for further information about adding properties into a template.
Note: if you filter more than one document or entity type, the system will find the common properties present in all these types and let you filter based on these common properties.

**And/OR Toggle**
Users can toggle between using an AND operator for the filter or using the OR operator. Using the AND operator will display the documents or entities that contain all the properties for which you are filtering. Using the OR operator will display the documents or entities that contain at least one of the properties for which you are filtering.





