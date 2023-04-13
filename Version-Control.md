# Version Control

<img src="https://user-images.githubusercontent.com/96078643/231744412-709bc24f-a428-4dc8-a32c-c2fb59199082.png" width="500px">


<sub>Redirect Notice. (z.d.-b). https://www.google.com/url?sa=i&url=https%3A%2F%2Fqavalidation.com%2F2018%2F07%2Fgit-push-pull-commands-local-repository-to-github.html%2F&psig=AOvVaw3cktB4XzFyBj8KF07Qcta0&ust=1681471474082000&source=images&cd=vfe&ved=0CBEQjRxqFwoTCNCcwMDfpv4CFQAAAAAdAAAAABAE</sub>

Version control is a system used to manage changes to files or projects over time. With version control, you can keep track of modifications made to the code, collaborate with team members, and go back to previous versions if needed.

The most popular version control systems is Git. Git allows you to work on code independently, and then merge changes back together to create a unified code. It also allows you to work on different branches of code simultaneously, which can be merged back into the main branch once complete.

Using version control can help you streamline your workflow and provide a history of changes made to the code. It is a great tool that can greatly improve the efficiency and effectiveness of web development.

Some other version control systems are:
* [Subversion](https://subversion.apache.org/)
* [Mercurial](https://www.mercurial-scm.org/)
* [Perforce](https://www.perforce.com/solutions/version-control)
* [CVS](https://unity.com/solutions/version-control?utm_source=google&utm_medium=cpc&utm_campaign=cc_dd_dps_emea_emea_en_aw_sem-gg_acq_nb-pr_2023-03_dps-nonbrand_cc3022_ev-nb_id:71700000108016057&utm_content=cc_dd_dps_emea_aw_sem_gg_ev-nb_pros_x_npd_cpc_kw_sd_all_x_x_versioncontrol_id:58700008317028855&utm_term=version%20control%20software&&&gclid=CjwKCAjw0N6hBhAUEiwAXab-TQKYmea32cNta7RxY6cipN8uGIVY9IPPR62v9jQjEZHOU9jxMQvmYxoCaVsQAvD_BwE&gclsrc=aw.ds)

The choice of my version control system goes out to git. I was taught using git and also everyone in school used git. It's the most popular one and it has the most features and a lot of abilities. Learning everything about git has been a very fun and interesting process. 

## Commit Messages

Commit messages are small messages you add to files before pushing them to github. This way you can easily see on Github what kind of changes were made in the code. This way you can keep the different versions of your code organized and labeled. You can decide which files get which commit message. You start by using the command:

`git add <filename> or .`

The files you added are now staged for commit. So you can then type your commit message by using this command:

`git commit -m "<Message Here>"`

It is important to keep your commit messages clear and thoughtful. When someone else needs to look throught your code and different versions, it should also be understandable for them. Just typing `"fixed"` or `"bug"` isn't enough to use for commit messages.

After you have written a good commit message it is time to push your work to Github. You can do this by using this command:

`git push`

At first I just added all my files for staging and wrote some clear commit messages about what changes I made. This was not very good because different files had different changes and thus should also have different commit messages. I then came up with a standard for commit messages. I made up a system to label my commits. I also started to add files that belonged together to have the same commit messages, rather than just staging everything at once. On my [Code Standards](https://github.com/TristanBrattinga/bloktech/wiki/Code-Standards#commit-messages) page you can read about the labels I use for my commit messages. 

I commited when I made a big change in my project. This would be adding files and adding big chunks of my feature. Afterwards I think it would have been more clever to also commit small changes. Later on when looking at older code it makes it much easier to understand and find. Most of the time I was bugfixing, so then I would not commit as often. Just when the problem was solved.

## Commandline || Gui || Code Editor

At first I was using the commandline for using git. I was taught this way and had never done else. This was familiar to me and made more sense. At one point a fellow student asked why I was using the command line and not the version control system built into VS Code. 

I answered: _"I don't know, I have been using this since the beginning and nothing else"_. 

He then showed me the version control system built into VS Code and I loved it. It's much easier and clearer. From this point on I also started using the terminal within VS Code. This recommendation made it much easier interacting with Git and Github

## Branches

### What are branches:

![pr-retargeting-diagram1](https://user-images.githubusercontent.com/96078643/231740302-f1db3789-dc08-46a2-b950-bd75bfb571e3.jpg)

_"Branches allow you to develop features, fix bugs, or safely experiment with new ideas in a contained area of your repository."_<sub> About branches - GitHub Docs. (z.d.). GitHub Docs. https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches</sub>

In Git, a branch is a separate line of development that diverges from the main code. It is like a copy of the code that you can make changes to without affecting the original code. Branches are useful when you want to work on a new feature or bug fix without disturbing the main code until your changes are ready.Once you're done with the changes, you can merge the new branch back into the main branch.

Git also allows you to create multiple branches, which can be useful if you're working on multiple features at the same time. Each branch can have its own independent development history, allowing you to switch back and forth between different features or bug fixes. By using git branches you can keep everything organized.


### In my case

I have only built out one feature of the application, so I only used the main branch. I still wanted to do some research about the purpose of branches, because I don't know anything about them. We were also told in class that we would probably be working with different branches when having to work in teams, so it thought it might be useful to learn something about it.