Welcome to the BEFdata documentation wiki
==

BEFdata is a web based research database and data management system. It makes
it easy to store and harmonize data which is originating from different but
related research groups. It comes with an integration into the R statistical
environment for analysing the data. Thus it allows a research unit to host,
share, document, and analyse its data. In this wiki you find all information
which is required in the context of BEFdata. It includes instructions on how to
setup a production system, and all documentation about administration and the
end-user tasks.

Setup
===

The following sections detail how to setup a BEFdata instance. It is
distinguished between a development environment installed on a local computer
and a production system serving the application to the public via a web-server.

Development
====

This sections describes how to set up a development environment for BEFdata on
a Linux machine.

* ...

Production
====

* ...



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
spreadsheet which stores metadata and data of a single research project in a
one place. The template can be downloaded (see below) from your Instance of
BEFdata and you can use it to fill it out with your data and metadata!

Get a template Spreadsheet:

First click on datasets. On the right hand side you find the action bar. Here
you find a plus button which you can click on to add a datasets to the database
database.

[[assets/images/datasets_add_dataset.png]]

It will present you with a page for uploading datasets. On the right hand side
you find some help text for each of the data exchange options. Here you can
download the template.

* Click on the help text highlighted reading "empty workbook template"

[[assets/images/datasets_add_dataset_options.png]]

You download a spreadsheet with 5 sheets. The fields in the spreadsheet come
with help text associated to help guide you in filling out the document.

The first sheet contains general metadata

[[assets/images/workbook_sheet_one.png]]

The second contains acknowledgements

[[assets/images/workbook_sheet_two.png]]

The third contains a detailed description for the columns in your raw data
(e.g. data groups, units, etc)

[[assets/images/workbook_sheet_three.png]]

The fourth contains metadata about categorical columns (abbreviations, long
forms and descriptions)

[[assets/images/workbook_sheet_four.png]]

The last sheet is an empty one which you can fill with your raw data.

Upload

When you have finished the workook you can upload and import it into the
database. Therefore simply select youf file for upload. Click on "create" and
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
type. Each data group stores it's own controlled vocabulary, the Categories. If
during validation there are categories detected, that are new to the data
group, then these values are flagged as invalid and are presented to the user.
You can then either correct the values or accept them as correct.

Below there are the steps to follow when approving invalid categories: 1)
follow the "Approve" link, 2) follow the link to the data column in question,
3) follow the link to the page for invalid values. On this page you can 4) type
in the correct values online or download a .csv file to correct the values on
your local machine.


* Single Columns
* Quick approval


