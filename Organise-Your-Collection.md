**Open and view documents**

In the “library” segment of your Uwazi Interface, you will find your entire document collection. Each document is displayed as a “card”. To open and view the contents of the Card, you can either;
* Hover over the document card and click on the document icon

![](https://github.com/quincywiele/HURIDOCS-User-Manuals/blob/master/organize1.png)

* Or, you can click on the card to open the side panel to your right. From here, you can click on the “document” icon

![](https://github.com/quincywiele/HURIDOCS-User-Manuals/blob/master/organize%202.png)


Create a table of contents for your document
Most documents have a predefined structure throughout their pages. With Uwazi, you will be able to replicate this by creating a table of contents that will allow users to quickly navigate through the document’s content. 
You can also create your own table of content which will be most useful for your users. 

To create your own Table of Content:
Click on the document you want to add the table of content to
Click on the “table of content” button


Now, highlight the text you want to add to the table of content

Three blue icons will appear. Choose “Add to Table of Content”
You can add as many headings and subheadings to the table of content. 
You can add indentations to your table of contents. Uwazi supports 6 levels of indentations, enabling you to have headings and subheadings. 
Once you are done, click ‘save’ 
The table of content will now be showing.  Users can click on the heading and they will be directed to the relevant segment


Add video and audio content
Uwazi supports several embedded and native media types including:
YouTube, 
FaceBook, 
SoundCloud, 
Streamable,
Vidme, 
Vimeo, 
Wistia, 
Twitch,
DailyMotion, 
mp3, 
Mp4,
wave, and others.

To use this feature, add an image or media file to your documents and entities.


You will notice several visualizations options are supported by Uwazi. They are:
Hide label: if checked, it won’t display this field’s label in the Library Card
Full width: will remove the margins to the card’s border, allowing for richer visuals
Show in cards: media will be displayed in the Library Card
Style
“Fit”- which will show the entire media inside the container
“Fill”- will attempt to fill the entire container with the media, 
In a Card, selecting Fill will likely result in cropping.
Uploading your own media files
You can upload and display your own files directly into Uwazi. To do so,
Add your file as an attachment to an entity,
Copy the URL provided by Uwazi after the upload is completed
Use the copied URL in the media or markdown field. 
Embedding media into rich text fields
To embed a media file into your Uwazi, add a rich field to a document or entity and use the following: {media} followed by the hyperlink of the video
Example: 
{media} (https://player.vimeo.com/video/67430069)

Video embeddings are displayable and fully functional in library cards, side panel and full width view:
Example


Search within your collection
A simple way to search documents or entities in your collection is using the Search box on the top left side of your screen.

You can perform a generic search, which will show any terms mentioned in the search query.

 
 
Or you can search for a specific term or phrase using “...” to find the exact match.

It is also possible to search for a word or a phrase in a particular document. To do so:
Select the document you want to search
Click on search text function and input what you are looking for


The results of your search will be displayed in chronological order as they appear in the document. You can click on the number under document content to take you to the correct segment of the text. 

Query string searches
You can now search for specific info using wildcards, boolean search and query strings.
* for wildcard search. Ie: "juris*" will match words such as jurisdiction, jurisdictional, jurists, jurisprudence, etc.
? for one character wildcard. Ie: "198?" will match 1980 to 1989 and also 198a, 198b, etc.
Exact term match by enclosing your search string with quotes. Ie. "Costa Rica" will toss different results compared to Costa Rica without quotes.
~ for proximity searches. Ie: "the status"~5 will find anything having "the" and "status" within a distance of 5 words, such as "the procedural status", "the specific legal status".
AND, OR and NOT for boolean searches. Ie. "status AND women NOT Nicaragua" will match anything containing both the words status and women, and necessarily not containing the word Nicaragua.

Please refer to ElasticSearch's the query string syntax page for more information on search options.




