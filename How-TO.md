Welcome to the ShoppingOffer wiki!

**General conduct on repository**
There are two branches  `master` and `development`, they are explained below. When a developer is working on a feature a new branch needs to be created which then will be pushed to the `development` branch through a Pull Request. See the below example:
```
I am working on a feature, lets say the feature is about adding a second language to the app, for example German. So for this I create a branch just for this specific feature:

git branch feature/issue44.GermanLang
git checkout feature/issue44.GermanLang

The first command creates the branch for the specific feature and the second command moves you to that branch. Now everything you change which is committed will go to the `feature/issue44.GermanLang` branch.

Now lets say, I have completed my task and added German language for my application. What I do is I commit my changes to the branch

git commit -a -m "Added German language to the app."

Now, you can push your changes to your branch:

git push origin feature/issue44.GermanLang  

When you push to `origin feature/issue44.GermanLang` you make it possible for other developers to see your changes.

When you are done with the feature and you have committed and pushed to your branch, then you are ready to Pull Request to the development branch. Another developer from the team has to approve your Pull Request: 
You can read about pull requests here https://help.github.com/articles/about-pull-requests/ 
```

**Master branch (`master`)**
This is the main branch and we only push to it at the end of a milestone. Think of it as the branch that we release versions on.

**Development branch (`development`)**
This branch is used throughout a milestone. Its sole purpose is to serve as a "mini-master" branch in which we can Pull Request to each time a feature is completed.

**NOTE**:  I would advice against deleting your branch, even if you are done with the feature, as it could be used for documenting your contribution to the project. This could be added to the report as proof of contribution (Bo seemed to care about who did what).

**Branch Naming Convention**
When naming a branch start by prefixing the branch with the type followed by a `/` and the issue number which is generated in GitHub. End the issue number with a `.` and add a shortName. See below examples.

**Template:**  `type/issueNr.shortName`
**Example:** `feature/issue43.LoginActivity` 

**Types of branches:**  `feature` and `bugfix`

**Mockup Links**
Link to Mockup Editor: <https://marvelapp.com/37ed737> 
Link to Store App: <https://marvelapp.com/37ed737/screen/49343329>
Link to Customer App: <https://marvelapp.com/37ed737/screen/49344745>

**First time pulling from `development` branch --> This is needed for when you want to make your own branch**
Make sure to restart android studio after pulling from `development` branch as it will create the missing .ideas/ folders. This is only necessary for when creating a new branch for your feature.

**Gmail Account for testing**
shoppingoffer001@gmail.com
AdmurAnnniSujepVebal