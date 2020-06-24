Welcome to the BEFdata documentation wiki
==

BEFdata is a web based research database and data management system. It makes
it easy to store and harmonize data which is originating from different but
related research groups. It comes with an integration into the R statistical
environment for analysing the data (rBEFdata). Thus it allows a research unit
to host, share, document, and analyse its data. In this wiki you find all
information required to setup and use BEFdata.

Setup
===

The following sections detail how to setup a BEFdata instance. It is
distinguished between a development environment installed on a local computer
and a production system serving the application to the public via a web-server.

Development
====

This sections describes how to set up a development environment for BEFdata on
a Linux machine.

1. Prerequisites

Install the following on your system.

* Ruby 2.3.8 (You can use a ruby version manager e.g. rvm)
* PostgreSql (version <= 9.6.15)
* ImageMagick
* Node.js

2. Download the source code

* You can e.g. use the `git clone` command or the
  [download](https://github.com/cpfaff/befdata/archive/master.zip) button to
  retrieve the source of the project

You can find the latest stable version on the branch with the greatest version
number (e.g. v1.6.1) After you cloned the project you should checkout that
branch (e.g. `git checkout v1.6.3`).

3. Install the bundle

When you have setup ruby you can install the bundler gem.

```
gem install bundler
```

If you are in the root folder of the BEF-Data application you can issue the
command below which will install all required libraries.

```
bundle install
```

4. Configure the software

You can use the template configuration files in the project `config/` folder.
The template files are all named with the appendix `.dist`. When you remove the
`.dist` from the name of the file, the application will start to use it for it
for configuration. You need to rename these:

```
configuration.yml.dist -> configuration.yml
database.yml.dist -> database.yml
application.yml.dist -> appication.yml
mailer.yml.dist -> mailer.yml
secrets.yml.dist -> secrets.yml
```

Afterwards you need to open them and make your changes to the configuration
according to your needs. The files are commented so you can understand what the
separate options do.

* Create a secret key for the default local environment (development)

```
bundle exec rake secret
```

You copy and paste it into the configuration file in the appropriate
section (development)
`config/secrets.yml`

* Set up the database

We are using postgres as database backend. First you need to configure your
local postgres installation. You should change the password of the root user in
postgres which is named postgres. When you have done this create a new user for
your BEFadta instance and a database you want to use in our application. Make
the new user the owner of the database.

* Connect to the database

In the configuration file `config/database.yml` you can set the `host` the
`database` the `username` and `password` for different environments
(`production`, `test`, `development`). As we are running this on a local
computer we, for now you use the `development` settings. Add all information to
the section from the your postgres database setup.

4. Configure ImageMagick

The ImageMagick `convert` command is used to create thumbnails of the user
uploaded avatar images in conjunction with the paperclip gem. Thus convert
needs to be accessible by paperclip. You have to set the path to the executable
in the configuration file of the environment you are running BEFdata in. For
example in production `config/environments/development.rb`.

```
# setup paperclip
Paperclip.options[:command_path] = '/usr/bin'
Paperclip.options[:log] = false
```

5. Initialize the database

Now you are ready to initialize the database. For this you can use the commands
below.

```
# setup the database
bundle exec rake db:setup

# fill the database with default values
bundle exec rake db:seed
```

6. Run a local server

Afterwards you can point your favorite browser to `localhost:3000` in the
address bar. should find your very own BEFdata instance. You can login with the
username "Admin" and the password "test". You should change that password in
the profile of the user.

```
bundle exec rails server
```


Production
====

* ... (will come later)



First login
====

BEFdata comes with a predefined administrator account. After the setup you can
use this login with its default password. It is advised to change the password
of the administrator account right on the first login. You can do this on the
user profile page.

Default:

* username: `admin`
* password: `test`

Change:

* Click > User Icon (in the top right)

[[assets/images/top_navigation_bar.png]]

* Click > Metadata Icon (in the right bar under the Pen)

[[assets/images/right_user_action_bar.png]]

* Edit the User (scroll down to login information)

[[assets/images/user_form_edit_password.png]]

* Save User


Create accounts (admin)
====

At the moment there is no user self registration. Administrators can create
accounts for other users in the project. The steps below create a new user:

Click on staff:

You get the index of your staff. On the right hand side you find the action
bar. Here you find a plus button which you can click on to add a user.

[[assets/images/staff_add_user.png]]

Fill out the form for the user.

[[assets/images/staff_add_user_form.png]]

Select Roles:

BEFdata has a role system to adjust rights of logged in users. Depending on the
role of the user the user-interface will offer more or less options (e.g.
managing datasets of others and voting for new projects). The currently
available roles are listed below and described below:

[[assets/images/user_form_edit_roles.png]]

Admin

The administrator is the super-user account and has the right to do anything
from adding and manging users, managing projects and dataset up to project
board related tasks. Here he can decide and vote vote for new projects, or take
action and vote in the name of other users.

Data Admin

The data administrator is allowed to manage the data of all users. He can add
new datasets, mange the data and the metadata of other users.

Project Board

Members of the project board take a leading role in guiding the overall
project. When a new proposal is created in the project, they have the first
vote if this proposal is going to be accepted or not (or under which
conditions, see also the paper proposals section).

Alumni

They have no special rights. This role keeps old project members for reference
purposes.

You can adjust these roles while creating or editing a user profile.

Add Data
====

Datasets can be added in several ways. BEFdata accepts data in Excel (2013) and
CSV format. For the best results and convenience It provides a predefined
spreadsheet which stores metadata and data of a single research project in one
place. The template can be downloaded (see below) from your Instance of BEFdata
and you can use it for your own data and metadata!

* Get a template Spreadsheet:

First click on datasets in the main navigation. On the right hand side you find
the action bar. Here you find a download section with a button that lets you
download a template datasets.

[[assets/images/datasets_add_dataset.png]]

You download a spreadsheet workbook with 5 sheets. The fields in the
spreadsheet come with help text associated so to guide you through the
documentationh process.

The first sheet contains general metadata. Here you can fill in a title People,
study design and time related information. Always fill your information into
the black boxed fields.

[[assets/images/workbook_sheet_one.png]]

The second contains acknowledgements. Here you can mention people that helped
you with part of your data collection. For example if you had help identifying
species you can mention the people and reference them to the according part of
the data by providing the column header from your raw data.

[[assets/images/workbook_sheet_two.png]]

The third sheet contains a detailed description for the columns in your raw
data sheet. You can fill out e.g. units, keywords or data groups (More on this
later), etc.

[[assets/images/workbook_sheet_three.png]]

The fourths sheet contains metadata about the categorical columns in your
dataset. You can store used abbreviations, thier long forms and category
descriptions. This is useful to make your categories meaning transparent.

[[assets/images/workbook_sheet_four.png]]

The last sheet in the workbook is an empty one which you can fill with your raw
data. The first row stores the header.

* Upload

When you have finished filling the workook you can upload and import it into
the database. Therefore select youf file for upload. Click on "create" and
wait.

[[assets/images/datasets_add_dataset_options.png]]

Access level | Description
--- | ---
Visible for public | Dataset is visible for visitors to the site. This is the default setting.
Free for public | Dataset is open access, visitors to the site can download.
Free for members | Members of the same project a dataset belongs to can download.
Free within projects | Members of the collaboration can download, thus, all authenticated users with login access.


Validate Data
====

After uploading data there often remain invalid values. Each data column is
validated against the data group it was assigned to, depending on its Data
type.

| Type  | Explanation |
| --- | --- |
| text | is not validated but saved as is. |
| year | is first checked for [[Categories]] and then saved as date. Invalid values have to be validated and/or saved as categories. |
| date | is first checked for [[Categories]] and then saved as date. Invalid values have to be validated and/or saved as categories. |
| number | is first checked for [[Categories]] and then saved as number. Invalid values have to be validated and/or saved as categories. |
| category | is checked for [[Categories]] and then saved as number. Invalid values have to be validated and/or saved as categories. |

Each data group stores it's own controlled vocabulary, the Categories. If
during validation there are categories detected, that are new to the data
group, then these values are flagged as invalid and are presented to the user.
You can then either correct the values or accept them as correct.

Below there are the steps to follow when approving invalid categories:

* Single Columns
  - first open the dataset you want to approve
  - click on the data tab
  - look for the column you want to approve
  - click on the approve link in the footer of the column (hand symbol) or on the approve button in the action bar on the right hand side
  - Go through the steps of the wizard and approve the metadata and data

* Quick approval
  - first open the dataset you want to approve
  - click on approve button in the action bar on the right hand side
  - click on quick approve button in the action bar on the right hand side
  - Quick approval only allows to change datagroup and datatype

Create paper proposal
====

Although users can set up their own paper proposals, often the data managers
are asked to do so for the users. In this case the data managers can use such
paper proposals for updating the list of datasets. Here is how: paper proposals
are linked to datasets and data managers can use the information by the user on
which data is used in a paper proposal to set up placeholders for datasets that
are expected to come.

Data managers can set up paper proposals and placeholder dataset without having
to login as the user, but they will have to remove themselves from the list of
owners.

Admins can approve project board and data owner votes for a paper proposal from
the sidebar in the according proposal.

Step-by-step:

1. Set up the paper proposallike any user would do, you do not have to log in
   as this user.

2. Choose the correct user as main author of the proposal. Choose the correct
   project. Make use of typing the first letters of the user and the project,
   you will be guided to the appropriate entry.

3. Add the other authors as "Main contributors". If there are authors that are
   not members of you project, mention them in the comments of the proposal.
   You can also ask the authors, if these persons should be included into the
   project database. As a rule of thumb: Everybody owning data should also be
   member of the project, since otherwise the ownership of the data cannot be
   tracked.

4. Identify the datasets used in this paper proposal. Have them open in
   separate tabs, so you can copy and paste them later. A good start for
   looking for datasets is to go to the page of the project or the author of
   the proposal.

5. If a dataset is not existing, create a placeholder dataset for this data.
   Communicate this to the data user.

6. Link the new placeholder datasets to the paper proposal: Add dataset to
   paper proposal

Data requests
====

If you create a paper proposal (see create a paper proposal) you can request
access to data from other data owners on the portal. You you receive a request
for the data that you own you can see it on the top right corner next to the
main navigation. In that information bar the icon for data requests will be
highlighted in green color and show a count of request for you to check and
decide upon. If you click on the dataset request icon you will get to an
overview shown below.

[[assets/images/data_requests.png]]

There you find notifications on dataset requests that address your data. You
can vote on them and decide to grant or reject access to your data and comment
e.g. to request changes. You can also use the opportunity and read into the
proposal in more detail, get in contact with the requester(s) to discuss about
the conditions of a new collaboration.

Members of the project board also find board related notifications here. They
will be asked about every paper proposal and have the responsibility to decide
if a new research proposal will be granted or not.

Further you also find the votes history there. You can click on the small eye
symbol on on of the items in your notifications to mark the messages as read or
unread. If it is read it will be moved to the history for reference.

Notifications
====

BEFdata offers a notification system which is triggered on changes of datasets.
The dataset owner can send a message to inform the people which have downloaded
the data or used it in a proposal.

To send the message to other people, go to the page of the dataset that you
have changed. The system prepares a new message for you to send. You can click
on the small glider symbol to edit and send the message.

[[assets/images/notify_on_dataset_changes.png]]

You can edit the message to your liking. Be as precise as possible to make
clear what you have changed. Finally you can decide who will get informed and
you can send the message.

[[assets/images/notify_on_dataset_changes_dialogue.png]]

If you receive a new message on changes of dataset of other users that you
used, you can see it in the top right corner next to the main navigation. In
that information bar the icon for notifications will be highlighted in green
color and show a count of new notifications for you to check. You can click on
the icon and get a detailed overview of the messages to read.

[[assets/images/data_requests.png]]

Manage keywords (admin)
====

Keywords can be used to tag your datasets. You can add them in the metadata in
the form of your datasets on the portal or from your workbook (see add data
section). Finally the keywords help to find your data in the portal. They are
presented for selection in the search interface of the data in the portal.

[[assets/images/dataset_index_search.png]]

Over time your portal likely grows a diverse pool of keywords. It is a good
idea to maintain that pool to increase its utility. For this you can navigate
to the keywords tab in your main navigation. You can search for keywords and
sort them here. Finally you can select keywords by simply clicking on them.
They will get highlighted if selected. Depending on the amount of selected
keywords different tools become available in the action bar on the right hand
side. You can rename (min 1 selected), merge (min 2 selected) and delete
keywords here (min 1 selected).

Manage datagroups and their categories (Admin)
====

Datagroups are an essential tool in BEFdata as they allow linking similar
content across the whole project database. For categorical columns the pool is
like a collection known or valid values to a category (e.g. names of research
plots). When you link a column of a new dataset to an existing pool, the
categories in your dataset are compared against the known values. Unknown
values are presented to you during the validation step (see validate data) so
you can accept as they are or correct them if necessary.
