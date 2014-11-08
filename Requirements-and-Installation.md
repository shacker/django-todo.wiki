# Requirements

Before installing django-todo:

1) Have an existing Django project site, with media and templates dirs wired up and working. 

2) To take advantage of the ajaxy stuff, you'll need a reference to the main jquery 
library and jquery-ui (http://jqueryui.com/download) in your project templates. You'll
also need the jquery-datepicker module (http://jqueryui.com/demos/datepicker/).

django-todo supplies a small jquery plugin (for drag-and-drop table sorting) in its own media subdirectory but 
assumes that jquery, jquery-ui, and jquery-datepicker are already present. Your project templates should 
include something like this in the head:

```html
<script type="text/javascript" src="{{MEDIA_URL}}js/jquery-1.3.2.min.js"></script>
<script type="text/javascript" src="{{MEDIA_URL}}js/ui.core.js"></script>
<link type="text/css" href="{{MEDIA_URL}}js/jquery-ui-1.7.1.custom.css" rel="Stylesheet" />
<script src="{{MEDIA_URL}}js/ui.datepicker.js" type="text/javascript"></script>
```

Tweak as necessary. 

django-todo pages that require it will insert additional CSS/JavaScript into page heads,
so your project's base templates must include:

`{% block extrahead %}{% endblock %}`

Note that django-todo comes with its own todo/base.html, which extends your master base.html. All content lives inside of:

`{% block content %}{% endblock %}`

If you use some other name for your main content area, you'll need to override and alter the provided templates.

Provided templates are bare bones, and are meant as starting points only. It is assumed that you'll probably want to copy the entire templates directory into your project for customization. The bundled templates *no longer provide* any stylistic choices (hint - with a bit of tweaking, they look great with Bootstrap styles).

3) All views are login-required. Unauthenticated users will be redirected to the default /accounts/login.
All tasks are "created by" the current user and "assigned to" a specific user (default is same user).
Therefore, you must have a user authentication system (login/logout system) working first. 
You can build it yourself per http://docs.djangoproject.com/en/dev/topics/auth/ , or use 
django-registration (though you may want to disable open registration if you do that).

4) Make sure your project is [[set up to send  email|http://docs.djangoproject.com/en/dev/ref/settings/#email-host]].

# Installation

1) Put django-todo/todo somewhere on your Python path, or install via pip:

Latest stable version from PyPI:

    pip install django-todo

Alternatively, if you want to install the development version from the repository:

    pip install -e git+git://github.com/shacker/django-todo.git#egg=django_todo


2) In settings.py:

    INSTALLED_APPS = (
        ...
        'todo',
    )    


3) Create database tables:

	python manage.py syncdb


4) Add to your URL conf:

	(r'^todo/', include('todo.urls')),


5) django-todo makes heavy use of the Django `messages` system. Make sure you have something like this in your `base.html`:

```
{% if messages %}
    {% for message in messages %}
      <div {% if message.tags %} class="alert alert-{{ message.tags }}"{% endif %}>
          <strong>{{ message }}</strong>
      </div>
    {% endfor %}
{% endif %}
```

6) Override the templates (if needed):

django-todo provides a fully working set of templates. These will work as-is,  or you can override them selectively by creating templates of the same name in a templates/todo directory.


7) Add two links to your site's navigation system:
```html
        <a href="{% url todo-lists %}">To-do Lists</a>
        <a href="{% url todo-mine %}">My Tasks</a>
```

8) Log in and access /todo

9) If you have a need to let "outsiders" (people not in your main groups) file tickets, django-todo provides a view for this purpose: `todo.views.external_add` maps to `/ticket/add` and `todo/add_external_task.html`. It's currently hard-wired to file tickets into a specific list; if you use it, you'll need to update the ID of the list it files to. This is useful for allowing public or semi-public ticket filing.