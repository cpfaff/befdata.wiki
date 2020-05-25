Welcome to the BEFdata documentation wiki
==

BEFdata is a web based research data base and data management stem. It makes it
easy to store and harmonize data originating from different research groups. It
also comes with an integration into the R statistical environment for analysing
the data. In the wiki you find all information which is required in the context
of BEFdata. It includes instructions on how to setup a production system, and
all the documentation required from the administration up to all the end-user
tasks.

Setup
===

The following sections detail how to setup a BEFdata instance. It is
distinguished between a development environment installed on a local computer
and a production system serving the application to the public via a web-server.

Development
====

This sections describes setting up a development environment for the BEFdata
application on a Linux machine.

* ...

Production
====

* ...

Roles
===

BEFdata has a role system to adjust rights of logged in users. Depending on
the role of the user the user-interface will offer more or less options (e.g.
managing datasets of others and voting for new projects). The currently
available roles are listed below and described below:

* Admin

The administrator is the super-user account and has the right to do anything
from adding and manging users, managing projects and dataset up to project
board related tasks. Here he can decide and vote vote for new projects, or take
action and vote in the name of other users.

* Data Admin

The data administrator is allowed to manage the data of all users. He can add
new datasets, mange the data and the metadata of other users.

* Project board

Members of the project board take a leading role in guiding the overall
project. They have the first decision about new research proposals.

* alumni

They have no special rights. This role keeps old project members for reference
purposes.

First login
===

BEFdata comes with a predefined administrator account. After the setup you can
use this login with its default password. It is advised to change the password
of the administrator account right on the first login. You can do this in the
user profile page.

Default:

* username: `admin`
* password: `test`

Change:

* Click > User Icon (in the top right)
* Click > Pen Icon (in the right bar)
* Edit User
* Save User

Create accounts
====

At the moment there is no user self registration. Administrators can create
accounts for other users in the project. The steps below create a new user:

* Click on staff:

You get the index of your staff. On the right hand side you find the action
bar. Here you find a plus button which you can click on to add a user.

[[assets/images/staff_add_user.png|alt=addUser]]

* Fill out the form for the user.

[[assets/images/staff_add_user_form.png|alt=addUserForm]]


Add Data
====

BEFdata accepts data in Excel (2013) and CSV format. It provides a predefined
spreadsheet which contains metadata and the data of a single research project
in one place. This format is used preferably for data exchange. You can
download the template from your Instance of BEFdata and fill it out for your
data collection!

* Click on datasets:

You get the index of datasets. On the right hand side you find the action bar.
Here you find a plus button which you can click on to add a datasets.

[[assets/images/datasets_add_dataset.png]]

It will present you with an options page for uploading datasets. On the right
hand side you find some help text for each of the data exchange options. Here
you can download the template.

* Click on the help text highlighted reading "empty workbook template"

[[assets/images/datasets_add_dataset_options.png]]





Access level | Description
--- | ---
Visible for public | Dataset is visible for visitors to the site. This is the default setting.
Free for public | Dataset is open access, visitors to the site can download.
Free for members | Members of the same project a dataset belongs to can download.
Free within projects | Members of the collaboration can download, thus, all authenticated users with login access.



