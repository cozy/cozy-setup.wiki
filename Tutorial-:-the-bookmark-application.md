## Getting started

Follow the [[Getting Started Guide|Getting Started]], then update README file of your application.

After each operation you should commit your code. For your information, to deploy your application in your cozy cloud a git repository is mandatory. 

    git commit -a -m "change home page title and entry point template"
    git push origin master

Then if you want to see the result in production, deploy it:

    coffee appmanager install myapp https://github.com/mycozycloud/cozy-tutorial.git --url https://33.33.33.10/ --password allsecret

## Display Bookmark list

### Frontend

To start we are going to modify our entry page. For that modify the file *client/app/views/templates/home.jade* ([[Jade|http://jade-lang.com/]] is a simple templating language inspired by [[HAML|http://haml.info/]]). Let's put our title and prepare our list.

```jade
  #content
     h1 My bookmarks
     div#bookmark-list
```

and change title in *client/app/assets/index.html*. Why is there an html file ? That's our entry point. We need a classical HTML page to load our application script, then only Jade templates are required.

```html
  <title>My Bookmarks</title>
```


### Backend

## Create a bookmark

### Frontend

### Backend

## Delete a bookmark

### Frontend

### Backend