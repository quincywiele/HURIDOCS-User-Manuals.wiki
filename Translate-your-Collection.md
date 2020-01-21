Translate Your Collection
As an open source tool, we aim to maximize collaboration and personalization of your collections. All the content in Uwazi can be translated into any language. There are two different ways to translate content depending on what you want to have translated. 
Uwazi’s translation methodology
The Uwazi translation system works with a methodology called fallback. A fallback refers to an alternative document if the main (or intended) one is not available.
In the example below, we have an instance with three different languages: English, Spanish and French.

When you upload a document in English, that document serves as the fallback for the other languages. This is because a Spanish nor French translation of this document is available. In this way, the same document will be available in the collection regardless the language selected by the user.

If a translation of a document is available, the administrator can add that translation on that same document under its corresponding language, and the two documents will be linked.

As you can imagine, this methodology has some strengths and weaknesses. 
Strength of this methodology:
Users will be able to interact with your collection in any language you want: the interface,
 templates, 
Properties
 thesaurus and 
filters can be translated even though your documents are just available in one language.
Your data will be consistent between languages. All the languages will points to the same documents. No more orphan languages with just a few PDFs.
Weakness of this methodology:
Because the fallback approach shares documents through different languages, users may find a document written in a language different from the interface you are navigating.
As from version 1.4 (November 2018), you can add languages yourself - see https://github.com/huridocs/uwazi/wiki/Manage-languages
When languages are enabled, you will see the language abbreviation in the top right corner of the site.

Select a language
Uwazi currently supports over 100 languages. Administrators can configure the available languages by;
Click on “settings”
Click on “languages”


There is a default language for each collection. This means it cannot be deleted as it is used as the reference language for certain maintenance operations. If there is, for example, inconsistencies in the data, the default language will be used as reference. 

There are different levels of support depending on the language: 
UI level: in principle, all languages are supported and the UI can be translated including RTL languages. 
Search Engines: please refer to ElasticSearch's Language Analytizers page. We support all the languages supported by default. There are additional languages that can be accessed via plug-ins
Database level: all languages are supported by MongoDB
If you would like a language to be added, please get in touch with us. 

Some notes on internationalization model
When a user uploads a document or creates an entity, a copy of this information will be added to the other available languages. In order to have that piece of information translated, users must switch languages and update the information in the other languages. If the translation is not provided, the information will be displayed in the language it was uploaded regardless of the language the user is working on.

Some metadata is automatically synced across languages: 
Thesauri based properties (select and multi-select)
Relationships
Date based properties
Gelocation
Numbers
These properties can be automatically translated, so they just get synced when edited.

The Table of Content is also synced as long as the same source document is being used- this part is confusing :
Table of contents is also synced as long as we are using the same source document (since it depends on the contents of the documents). So if an admin uploaded a document in English and got copied to the Arabic version, and we never uploaded the Arabic document, creating table of contents entries will also create them in the Arabic version since it's the same text (yes, in English). The moment we upload the Arabic document, the table of contents won't be synced anymore.

Some fields are not synched across all languages on edition. These include;
Text references
Media
Text fields
However, they are synched along with other properties when they are created. They are also synched when initially uploading a document or creating an entity as all metadata added before the first save will be copied to other languages. Further editions won't
 update the fields that cannot be synchronized. 

Translate the Uwazi interface
The Uwazi interface contains all translations for every component you see in the application. To see what languages are available for your collection, click;
Click “settings”
Click “translations”
Once all the languages have been selected, you will still be able to add your own translations or modify default ones to fit your own criterias

To translate the interface of your Uwazi:
Click on settings
Click on “translations” and search for “System Translations”

A list of all the phrases used in this context will appear here. 
Base phrase: this phrase cannot be changed to help you remember which was the context in case you modify all the languages
All other phrases have been activated on your site.

	If you want to activate another language, please  contact the development team
Live Translations
You can translate the UI label while navigating an Uwazi instance. To do so;
Log in as Admin
Click on translation toggle at the top of the language link:




This will highlight all translatable items in your current view




Click on the item you want to translate, add the translations and save.


Translate the content
To change the language of your content, you may have to do it by;
Click on “settings”
Click “translations”
In other instances, easy as changing the language and modify the content there.
 
Check our guide to translate documents and our guide to translate metadata and filters for more information.
Upload translated documents

Before you can upload translated documents into Uwazi, there are some things you have to do;

Check the fallback by opening the document you want to translate and check both languages.
If the document appears in both languages, the fall back is working properties. 
If you already translated the properties and thesaurus, they will already be translated regardless of the language of the main document.
























Switch the Uwazi platform to the language of the translations you are uploading and open the document you want to translate
Go to “attachment” 
You will see three buttons, below the document’s name. Click on the second one: “Reuploading a Document”
This will replace the current documents with the translated one


The main document will remain in the original language and both PDFs will be linked. This will enable you to navigate between languages and see both documents. 
Once you confirm the upload, your new document will be uploaded and accessible to users via the language system option. 
Note: if you have already translated the properties and thesaurus, they will be automatically translated as well. 



Notice that replacing documents will reset the document’s Table of Content and References if they had been applied to the original document. This is because the new, translated document may have new content such as different paragraphs, and a different number of pages.
Translate metadata and filters
This segment will illustrate how to translate metadata and filters. You can also check how to upload translated documents or how to translate the interface.
 

You can create various content through the settings of the platform. They include:
document types for your collection, 
entities to connect with your documents
properties that shape all your content, 
thesaurus that will help you organize and filter them.
 
All this content can be translated easily. To do so:
Click on “settings”
Click on “translations” and click on the set of properties, dictionaries or content that you want to translate


A list of all the phrases used in this context will appear.
The first one is the base phrase. This can't be translated to help you remember which the context was in case you decide to modify all the languages. 
The second and subsequent phrases are related to the different language you have activated in your site.


Note: The base phrase and the English phrase are usually the same, but you can freely modify the English one in case you found another phrase that suits better with your way of communication.
























