## is52027c: lecture 20



## blueprints

* http://gitlab.doc.gold.ac.uk/data-networks-web/lab-exercises/wikis/lab-20
* http://gitlab.doc.gold.ac.uk/data-networks-web/lab-exercises/tree/master/lab-20 steps 1,2,3

* http://exploreflask.com/en/latest/blueprints.html
* https://www.digitalocean.com/community/tutorials/how-to-structure-large-flask-applications



## flask config

* http://flask.pocoo.org/docs/0.12/config/
* http://exploreflask.com/en/latest/configuration.html
* https://damyanon.net/post/flask-series-configuration/



## wsgi

* WSGI is a set of behaviors and methods that enable a python app to work with web servers like Apache. 
* it is the python standard web server interface, defined in PEP 333. 

https://www.python.org/dev/peps/pep-0333/


## apache

* Apache listens for web requests and hands these requests over to the Flask application. 
As our application is in Python, we also need WSGI
(Web Server Gateway Interface).
* WSGI is the common interface that allows Apache to talk to Flask and vice versa
* apache needs libapache2-mod-wsgi installed 

## .wsgi file

* we need a .wsgi file in our application directory.

		import sys
		sys.path.insert(0, "/var/www/mytwits_mysql/")
		from mytwits_mysql import app as application

* this patches our application into the PATH system so that Apache can find it through WSGI
* then import our flask app

## apache config

* we need an Apache configuration file that points to the .wsgi file 
* this file sits in  /etc/apache2/sites-available
* it creates a virtual host
* indicates where the .wsgi script is
* specifies the name of the application
* note that  WSGIDaemonProcess & WSGIProcessGroup must have the same name

## 

		<VirtualHost *>
			ServerName http://www.doc.gold.ac.uk/www/253/
			WSGIScriptAlias / /var/www/mytwits_mysql/mytwits_mysql.wsgi
			WSGIDaemonProcess mytwits_mysql user=mas02dm group=www-data
			<Directory /var/www/mytwits_mysql>
				WSGIProcessGroup mytwits_mysql
				WSGIApplicationGroup %{GLOBAL}
				WSGIScriptReloading On
				Order deny,allow
				Allow from all
			</Directory>
		</VirtualHost>
		              

## apache serves the flask application

* apache's sites-enabled directory contains shortcuts to the configuration files that we want to be active
* to make the flask app active we disable whatever was active before (e.g. the default apache site)
* then we enable the flask app and restart the apache server

		sudo a2dissite 000-default.conf
		sudo a2ensite hello.conf
		sudo service apache2 reload


## flask extensions

* http://flask.pocoo.org/docs/0.12/extensions/
* http://flask.pocoo.org/extensions/

## flask-admin

* https://flask-admin.readthedocs.io/en/latest/index.html
* https://flask-admin.readthedocs.io/en/latest/introduction/
* https://github.com/flask-admin/flask-admin
* http://examples.flask-admin.org/



## virtualenv

* https://virtualenv.pypa.io/en/stable/

		virtualenv --python=python3  .venv
		source .venv/bin/activate
		pip install -r requirements.txt

* https://realpython.com/python-virtual-environments-a-primer/
* note differences between virtualenv for python 2 and python 3
* for python3 you need the package python3-venv (it may already be installed)
* note also 'Managing virtual environments with virtualenvwrapper' 




## modules

* you can import any python file as a module if it's in your app directory
* if you import the module by name

		import test

* the functions or classes in the module are available via dotted names

		test.function()
		c = test.class() 

## packages

* you can also bundle up sets of module files as packages
* a directory with a \_\_init\_\_.py file in will be recognised as a package (even if that file is empty)
* modules from a package are usually loaded by name e.g.

	from test_package import useful_module
* more at https://docs.python.org/3.5/tutorial/modules.html#packages

## vim tip

* the following command will open a scrollable directory listing in vim

		vim .

* it's worth learning how to use windows in vim e.g. vs,sp,CTRL-W + arrow keys

## git tips


* difference between working directory and last commit

		git diff

* difference between last commit and the the one before

		git diff HEAD HEAD^

* difference between working directory and commit-before-last

		git diff HEAD^

* clear working directory

		git reset --hard

## 

* To search the commit log (across all branches) for the given text

	    git log --all --grep='test'


* View a file in a different Git branch without changing branches

	    git show branch:file

* to stop a file or set of files being included in the repo, add them to a .gitignore file

		*.pyc
		config.txt


## course review

* flask
* jinja
* forms: wtforms
* mysql, mongo
* logins. flask-login
* RESTful apis
* ORMs / sqlalchemy 
* blueprints

## app & repo assessment

* This submission is worth 50% of the term 2 coursework mark i.e. 5% overall. 
* You will be assessed on your activity in the repo during the term, and on the submission of a final app.
* In terms of the repo, we will look at the history of commits and evidence of sustained activity.
* In terms of the app, your submission should reflect the features covered during the term. You should include a clear statement in the README submitted with the app that describes what you have done. 


## Deadline: Fri 13th April 16:00

this is an _extension_ from the originally advertised date.

## 

The app can be an extension of the mytwits script we have worked on in the labs, or your own app.

Suggested extensions to mytwits include (but are not limited to)

* user registration
* user avatars
* following other users
* replies / comments
* an extended api

## 

If you develop your own app it doesn't have to be complex, but it does have to demonstrate clear differences to the code I have provided in the lab repos. So you need your own model (backend data structure), your own operations on that model, and the ability to access those operations through the web and (to some extent) through an api. This sounds abstract but basically means thinking about what kind of app you'd like to create. 



## rubric for assessment

* commits
* app

## commit history

The assessment will take into account the commit history of your repo as an indicator of your engagement with the lab work. The assessors will consider both the frequency of commits, the commit messages, and a sample of the actual commits. 

This doesn't mean you have to have committed every week, and there is no specific requirement on what you have committed. The assessors will simply be looking for evidence of engagement i.e. you did some work on the lab exercises. Note that simply committing the course repo code to your own repo does not in itself indicate effort or engagement.


## critera for your app


* it is a flask app
	* there is more than one route and more than one view
* the html is rendered using jinja templates
	* the jinja templates include some control structure(S) e.g. if/else, for/endfor
* it includes one or more forms	
	* the forms have some validation
	* there are useful feedback messages to the user
	* using wtforms is not required but is recommended
## 

* it has a database backend that implements CRUD operations
	* the database can be mysql or mongodb
	* the create & update operations take input data from a form or forms
	* using sqlalchemy is not required but will attract credit
* there is user authentication (i.e. logins)
	* the login process uses sessions
	* passwords should be stored as hashes
	* using a salt is not required but is recommended
	* there is a way to logout
	* use of flask-login is not required but is recommended

##   

* there is a basic api i.e. content can be accessed as json via http methods
	* it should be clear how to access the api (this could include comments in code)
	* additional credit will be given for an api that implements get,post,push and delete
	* use of flask-restful is not required but is recommended

## app in the top level of the repo

* put your app in the top level of the repo
* put all your working from the term in subdirectories of the repo
* moving your work is fine, the commits will still show up on the repo 

e.g. 

	app.py
	|-/templates
	|-/static
	
	|-/my-lab-work
		|-\week-13
		|-\week-15
		|-\test-app
		|- ...


## README

include a README.txt file in your repo.

use the README to 
* highlight what parts of the app the markers should pay attention to i.e. are your work
* give an account of your commit history 

the README is your chance to tell us what you have worked on and show us what you have learned.


## submission

* you will submit a link to your gitlab repo via the VLE
* ensure all lab assistants and tutors have master access to your repo 
* your app should be running on http://doc.gold.ac.uk/usr/<YOUR VS ID>	(without debug=True)
* the url for your app should be in a README.txt
* any login credentials should be in the README
* you should include a clear statement in the README submitted that describes what you have done 
* your app should be in the top level of your repo
* all the rest of your code for the term should be in subdirectories 

## online resources

* example flask app http://flask.pocoo.org/docs/0.12/tutorial/
* the 'mega tutorial' https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world
* an accessible overview http://exploreflask.com/en/latest/index.html
* some interesting and reliable articles https://realpython.com/search?q=flask
* a list of more resources https://www.fullstackpython.com/flask.html
* a popular video tutorial (disclaimer: i haven't checked this) https://www.youtube.com/playlist?list=PLei96ZX_m9sWQco3fwtSMqyGL-JDQo28l
* your suggestions?


## coursework assessments 

* the second assessed quiz has been delayed but will hopefully go live next week, and will cover labs 16-20 

* the deadline for app / repo submission is Friday 13th April 16:00 (that's **3** weeks after the end of the Spring term). 

* start work on your app _now_ if you haven't already - leaving it until after easter is _too late_!

## revision

* past papers should be available via the internet
* some of the delivery has changed this year: python (flask) not php!
* but the level is a good indicator to this year's exam
* there will be at least one revision session after easter

## gold overflow

https://learn.gold.ac.uk/mod/forum/view.php?id=445111

* help with labs & coursework
* share useful resources

## that's all folks..

but please fill out the module evaluation _before_ you leave

https://www.doc.gold.ac.uk/dept/ModuleEvaluation
