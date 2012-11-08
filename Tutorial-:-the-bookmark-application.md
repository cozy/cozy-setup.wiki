## Getting started

Follow the [[Getting Started Guide|Getting Started]], then update README file of your application.

## Display Bookmark list

### Frontend

To start we are going to modify our entry page. For that modify the file *client/app/views/templates/home.jade*. Jade is a simple templating language inspired by HAML. Let's put our title and prepare our list.

```jade
   #content
      h1 My bookmarks
      div#bookmark-list
```

and change title in *client/app/assets/index.html*

```html
   <title>My Bookmarks</title>
```

At this point you should commit your code. To deploy your application in your cozy cloud a git repository is mandatory. 

    git commit -a -m "change home page title and entry point template"
    git push origin master

Then if you want to see the result in production, deploy it:

    coffee appmanager install myapp https://github.com/mycozycloud/cozy-tutorial.git --url https://33.33.33.10/ --password allsecret

Even, if we won't mention commit anymore in this tutorial dont forget to do it after each operation.

### Backend

## Create a bookmark

### Frontend

### Backend

## Delete a bookmark

### Frontend

### Backend