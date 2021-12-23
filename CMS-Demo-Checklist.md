# Features

## Departments
- hierarchical (parent)
-- organization chart will be generated depending on the order
- order
- icon


## Users
- Filters
-- Locked out (if a user enters a password too many times [5 times by default] he will be locked out, status kari innaane locked out and can filter)
--- To unlock them have to reset the password from the admin side, by someone who has the permission
- Email verification (when new user, email has to be verified before he/she can log in the first time) (admin side can set verified as well) (If changing email, if you changing your own email, you have to verify your new email again, but if changing someone else's then email will be changed immediately)
- Can assign role, to users with permission to assign role
- Can assign department, by users with permission
-- explain how department assigning works (if you have edit all permission for departments then you can edit all and see all, if you have edit own department then only edit your own dep stuff [other stuff like viewing, deleting, etc. depends on the permission set in the roles page of that role of the user])
- Changing password
-- if changing own pass, you have to enter your current pass as well. if for someone else, dont need to enter current just can enter new pass, and you'll be able to require them to enter new password in next login and email their password as well.


## Downloads / Default Post Types

#### Index Page
- Index Filters 
-- Department, Category, Primary Language, Status, IsTranslated
- Primary Language Highlight, if no translation then plus sign under flag
- Export Posts
- Deleted Items
- Restoring Items
- Permanently Deleting

#### Edit Page
Title
- Title
- Editing Slug

Publish
- Primary Language
- Assign to Department (If user has right to edit all department stuff, they can select any department, otherwise they can only select their own departments, it all depends on the permissions) (It will show up in the departments page sorted, depending on the latest items)
- Published Date (if no published date, then defaults to current date and time. if its a future date then it will appear on the website after that time)
- Status (can be published, rejected, pending, draft. if the user doesnt have right to publish then it will go to pending when they try to publish. if there are any pending items it will show the pending number of items in the sidebar for user who has the publish permission)
- Quick action buttons to publish or save as draft. Save or update button will save it in the current state user has selected. Cancel will go to the index page
- Mark as recently updated


Featured Image
- Setting the featured image
- Select the featured image
- Media Library
-- Upload image
-- Mention that it would be available for later and for other posts
-- Demonstrate selecting an existing image
- Removing the featured image
- Will show up when sharing in social media. For news and galleries, the featured image will show in the index page


Tags
- Write own tags
- Existing tags will show up as suggestions and can select those
- Explain that tags are used to determine related content.


Categories
- Can add new categories (if user has right to edit categories) (when a new one is added, it will be automatically selected)
- Select categories, can select multiple
- Filter categories


Content Editor Blocks
- Text Block
-- Shift enter for new line in the same block
-- Convert to, Bold, italic, link
-- moving blocks up and down, removing blocks
-- press tab to open block tuner

- Heading Block
-- Tune to H1-H6

- Raw HTML

- List
-- Tune list type

- Quote
-- Qoute and Author

- Table
-- Adding columns and rows
(cant remove columns and rows... limitation.. If you want more customizable tables then can use raw html)

- Image
-- Select from media library
-- Enter title and caption
-- Tuner can make image Left side with text, right side with text, page divider with text overlay, full width

- Action Card
-- For highlighting some content and/or link it to another page
-- Side image, title, text, button url with custom text

- Related Posts
-- Title, can select which type of post and how many to show. Will use tags to determine relatedness. And if there are no related posts, it wont show

- Embed Document
-- Select document, give a title


- Youtube Video Embed
-- Paste youtube link in the editor and the player will embed


- Statistics
-- Can select existing statistic
-- Add new statistic from new page
->> take a detour to the stats section (demonstrate the process of download the template and then uploading the data. mention that you can have multiple series for bar charts, line charts. for donut and pie chart, would only use the first series, if there are any other series those would be ignored. Demonstrate how to add translation during import) (after uploading, can also edit translation in the UI)


Excerpt
- Can write custom excerpt
- Will show up when sharing in social media. For news, the excerpt will show in the index page


Attaching Documents
- Select multiple documents from media library
- For translation can add separately
- If there is only one document, it would be automatically embedded in the content

Save using the quick publish buttons or the floating save button


After saving, from top right action buttons;
- can delete the post (will move to trash). 
- Can check edit history log. Demonstrate a log, previous values and updated values
- Preview button, shows a post on the website


### Download Categories

#### Index Page
- Will be shown in hierarchal order

#### Edit Page
-  Name, slug
- Can set parent category (Demo from the index, the heirarchy)
- Can set icon
- Can add translation
- Can set the order within the same hierarchical level


Mention other post types would be similar. Highlight unique aspects of other post types.
Unique aspects:
- Announcements and Jobs
-- expiry date, iulaan number (document number)

- Publications
-- featured image in the index 

- Galleries
-- Gallery types (video and photo)
--- For photo, can select multiple images
--- For video, can add youtube link


## Pages
- Explain that it is for static pages
- Page templates, narrow and full-width
-- For narrow template, can select menu that will be shown in the sidebar. This can be used to create like a custom section of the website. (demonstrate to them from their existing site, how this could be used)

## Media Library
Index View
- Viewing uploaded media
-- list view
-- grid view
Edit view
- Editing media
- translating media (translating the name, and description) (mention that those would be used when displaying attachments)
- can see uploaded media details and who uploaded it

## Staff
Index
- view all staff
- filter by department
Edit
- name
- contact details, designation, social media usernames
- profile information (content) currently not being used
- featured image for the photo
- ordering, states which order the staff will be displayed under the department in the staff directory page (//todo: remove staff categories and add departments to the edit view)

## Executives
Index
- filter by executive type

Edit
- name, contact details, social media usernames, profile information, photo

### Executive types
- explain for example, board members, committees

Edit 
- have name, description, slug, publish it.
- add members to the type
-- select an executive
-- set the designation, appointed date, removed date
-- drag and drop sorting
-- add translation for designation when editing the translation for executive type

## Slides
- explain this is for the frontend homepage
Edit
- title
- featured image (recommended size)
- can add published at date and expiry date (it will disappear after expiry date) or set it to never expire
- linking, can select post type and the post, or define custom link
- have slide text and customize button text


## Menu Builder
- First explain all the menu locations
-- demo from the frontend where each location is
-- mention that you can assign a menu to a location (can assign the same menu to multiple locations, different location will support different levels of the menu [by levels meaning one level or two levels etc.], meaning it will look and behave different)
Edit page
- name (sometimes name would be used depending on the menu location, sometimes just for ref., show example maybe in footer)
- slug
- can also assign menu location
- if menu has a translation and change the location from the translations edit view, both languages will change the location
- how to add a menu item
(showing the different options, 2 main: custom url and linking to a post type)
-- using custom url, in that case you need a custom title and a custom url (it could be a fully
-- linking to a post type, so if post type is selected you get more options, and depending on the post type you can link it to the post index page (you have explain what the index page is, show in frontend. some post types dont have an index page so you cant link it)
-- after selecting  a post type, you can select a specific post, start typing to get the post
-- by adding post type, the title by default will be post title, otherwise add custom title
-- adding a link class that would be if you had some custom css and you wanted to customize the link style (hint: you can use bootstrap utility classes if they want)
-- link target (can make it open for an external link like new tab etc.)
- editing stuff and removing
- change menu items order (drap and drop, the arrows)
- make menu item child of another menu item