**Manage Settings**
Edit account information

To edit account information like:
* Email address
* Password
* Log-out

Click on settings

![](https://github.com/quincywiele/HURIDOCS-User-Manuals/blob/master/settings_link.jpg)

Click on Account 

![](https://raw.githubusercontent.com/huridocs/uwazi-assets/master/wiki/screenshots/account.jpg)

**Recover Your Password**
If you forget your password, you can simply click 'forgot password' and follow the steps;

![](https://user-images.githubusercontent.com/56067374/72874751-019ce380-3cf3-11ea-812f-c0d23e464694.png)


***Manage user permissions*** 
Any visitor to an Uwazi instance is able to:
* View all the documents, entities, properties, connections, etc in Uwazi (but cannot edit, create, or delete anything)
* User the search and filter functionalities

A user with the role of editor is able to:
* Do all the things that a visitor can do
* Upload documents and create entities
* Delete documents and entities
* Organize the collection, including: apply properties, create connections and references, create a table of contents
* Add/edit translations

A user with the role of administrator is able to:

* Do all the things that an editor can do
* Manage settings
* Configure the information architecture, including: create document and entity types/templates, create dictionaries, name connections
* Configure filters
* Add and delete users
* Edit your site information

**Change the name of your collection**

If you would like to change the name of your collection; 

Click on “settings”

![](https://raw.githubusercontent.com/huridocs/uwazi-assets/master/wiki/screenshots/settings_link.jpg)

Click on “collection”

![](https://raw.githubusercontent.com/huridocs/uwazi-assets/master/wiki/screenshots/collection.jpg)

Change the name of your collection
Save



Make your collection private

If you are handling sensitive information or you just want your collection to be accessible only via login, you can configure Uwazi to do so. 
Click on “settings”
Click on “collection”
Click the checkbox to make the instance private


By activating this option, your information will not be crawled by search engines, and users will be prompted with a login screen when trying to access your documents or entities.
Set your landing page
The landing page is the first thing users will see when visiting your Uwazi instance. By default, your landing page is the Library, without any filter applied and a list with all documents and entities.
However you can use any page from your Uwazi instance as a landing page, just copying and pasting the URL on the text box below the custom page.
These are some examples:
A static page: /page/dicxg0oagy3xgr7ixef80k9
A library query: /library/?searchTerm=test
A document or entity: /document/4y9i99fadjp833di /entity/9htbkgpkyy7j5rk9
Always use URLs relative to your site, starting with / and skipping the https://yoursite.com.
Track web analytics
Uwazi supports both Google Analytics and Matomo so that you can track your collection visits. (If you are hosting your Uwazi with HURIDOCS, we provide Matomo as part of the hosting. Please contact us in order to activate your account.)

Find your unique ID (for example, if you want to use Google Analytics ID to track website visits).
Add your to Uwazi under Settings > then click Collection.


Mailer configuration
This is a JSON configuration object that should match the options values required by Nodemailer, as explained here.
This setting takes precedence over all other mailer configuration. If left blank, then the configuration file in /api/config/mailer.js will be used.
Public form configuration

Allow cookies on your site
 

