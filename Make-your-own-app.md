## Variant A: Quickstart using the AiiDA lab application cutter

Open the terminal from the AiiDA lab home page. On the terminal type:
```
$ cd apps
$ cookiecutter https://github.com/aiidalab/aiidalab-app-cutter.git
app_name [template]: 
...
```

After answering the questions asked by the app cutter, you will find a new folder inside `apps` that contains the basic structure of the app.
In order to see the rendered version of your app, simply open (or reload) the home page.

**Note** In order to start keeping track of your development using [git](https://git-scm.com/), do:
```
$ git init       # initialize repository
$ git add -A     # add all files
$ git commit     # store them in git
```

## Variant B: Step by step

In the following, we provide instructions for how to create your own app from scratch, including its submission to the AiiDA lab [registry](https://github.com/aiidalab/aiidalab-registry).

### Step 1: create a folder

This is all you need to do in order to make your app listed on your AiiDA lab home page. Go to the terminal, enter the apps folder and then type
```
$ mkdir my_app
```
Once you have done this, just update the home page and you will see that your new app is already there!

[[/my_app_step_1.png]]

However, one could see that the app still misses some things: it not yet managed by Git, title and content of the app are missing as well.

### Step 2: initialize a git repo

To fix the first problem we go to the command line as well. We enter the app folder and initialize the git repo:
```
$ cd my_app
$ git init
```
Once you have done this (and updated the home page of course), the text "Not Git Repo" on the home page will be replace by "Latest Version" which means that the app is now managed by the app manager that can check for updates

[[/my_app_step_2.png]]

If you now click on the "Manage App" button -- you will be redirected to the app's "home page" that is basically showing no information about the app (title, list of authors, description are missing)

[[/app_home_page.png]]

this we are going to solve in the next step.

### Step 3: add metadata.json file

Go back to the terminal, create a new file called `metadata.json`
```
$ vim metadata.json
```
and add the following information there (adapt it for your case):
```
{
    "description": "Example app that I just created",
    "title": "Example App",
    "authors": "X.Y. Author1, A.B. Author2"
}
```
and update the page to see that changes were taken into account:

[[/app_home_page_2.png]]

If you want to add a logo to your app, the only thing you need to do is to add the following line in your `metadata.json`
```
"logo": "logo_filename.png"
```
and to add the file `logo_filename.png` in the `my_app` folder.

### Step 4: make the app do something.

So far we have being working on make the app look nice and recognizable by the AiiDA lab. However, it was not doing any useful things. To fix that we first go to the AiiDA lab home page and we notice that our app is still missing `start.md` file. At this point we actually have a choice: we can either create a static `start.md` file or a dynamic `start.py`. We will take the first approach. Here is the minimal template:

```
- [My App](./print_hello_world.ipynb)
```

Once you have done this, close the text editor and update the AiiDA lab home page. The app will now look as follows

[[/my_app_step_4.png]]

You can notice that it now has My App link that will bring you to a NON-existing page (because we haven't create one yet). To fix this click on the `File Manager` icon, go to the `apps/my_app` folder and click on the `New` button. Select the `Python 3` option and make the following modifications:
- Rename it to `print_hello_world`
- add a line `print ("Hello world!")` in the Jupyter cell
- save the app
the result of those actions should look as follows:

[[/print_hello_world.png]]

Now go back to AiiDA lab Home page and click on the `My App` link again