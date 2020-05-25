Welcome to the BEF-Data documentation wiki
==

Here you can find all information required in the context of BEF-Data. The wiki
includes instructions on how to setup a production system for your purposes,
and all end-user documentation.

Setup
===

The following sections detail how to setup BEF-Data. Here we distinguish
between setting up a development environment on a local computer and a
production environment which is serving the application to the public via a
web-server.

Development
====

You can setup a Ruby-On-Rail development environment on every operating System.
This sections describes setting up a development environment for BEF-Data on
Linux machine.


Production
====

*


Roles
===

BEF-Data has a role system to adjust rights of logged in users. Depending on
the role of the user the user-interface will offer more or less options (e.g.
managing datasets of others and voting for new projects). The currently
available roles are listed below and described below:

* Admin

* Data admin

* Project board

* alumni


First login
===

BEF-Data comes with a predefined administrator account. After the setup you can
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

At the moment there is no user registration. Administrators can create accounts
for other users. Follow the steps below to create a new user:

* Click on staff:

You get the index of your staff. On the right hand side you find the action
bar. Here you find a plus button which you can click on to add a user.

[[assets/images/staff_add_user.png|alt=addUser]]

* Fill out the form for the user.

[[assets/images/staff_add_user_form.png|alt=addUserForm]]


Data Exchange
====

BEF-Data can exchange data in Excel and CSV format. It provides a predefined
spreadheet which can contain metadata and the data of a single research project
in one place. This format is used preferrably for data exchange. You can
download the template from your Instance of BEF-Data and fill it out for your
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

