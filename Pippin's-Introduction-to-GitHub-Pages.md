One you have your `dart450` repository set up on GitHub, you can quickly turn it into hosted a website as follows:

1. Go to your `dart450` repository on github.com
1. Go to the `Settings` tab in the menu at the top
1. Scroll down to the __GitHub Pages__ section
1. In the `Sources` dropdown, select `master branch`
1. Select "Save"

Now your repository is available as a website! By way of example, imagine your username is `joe` (and your repository is called `dart450`). Then the website version of the repository is available at:

http://joe.github.io/dart450/

This URL will point to the base or root directory of your repository. So if there's an `index.html` file in there, then you'll see that file displayed as a webpage. This means you can create websites in subdirectories, like for your exercises, and then just submit a link to the subdirectory to show the exercise, e.g.:

http://joe.github.io/dart450/exercises/exercise01/

(Assuming you have an `exercises/` folder in your repository, and in that there is an `exercise01/` folder, and inside that there is the website for the exercise, including `index.html`.)

This website will be updated with your local changes whenever you *sync* your local repository to the remote by clicking "Sync". (It might take a couple of minutes to update, potentially, so it's still better to check your work while developing by using `atom-live-server`.)