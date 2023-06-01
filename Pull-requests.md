Here we describe the rough procedure that we follow for making and approving pull requests (PRs). It is not set in stone, but strongly advised as best practise.

No one is too new or junior to add code to the repository, you don't need permission, but if you are unsure contact Katy or Miren. It may take a little time for it to be reviewed, but always consider adding your code if you have made a nice new feature, and consider it an absolute moral obligation to report bugs.

## Step 1: Testing

Thoroughly test your code, usually we expect one published article to have been produced using the code before it is ready to be made public. Equally, if you have new code from a published article, please do make it public! If it was useful for you it will certainly be useful for others. GRChombo is public for a reason.

## Step 2: A fresh copy

Make a new branch in the GRChombo repo (not in your own fork), starting from the latest version of main, and copy in the files you want to add, and make any amendments to existing source code (remembering to check that you do not break existing features).

It is probably useful to make your changes in several staged commits, so that you can look back through the process of what you did. For example, if you plan to add a new file and then amend it, first add the file, then commit, then amend it, then commit again. This way the commit history will show the changes you made. If you only commit after editing, the whole thing will appear as a new file, which isn't very helpful.

On the other hand, small commits for minor changes should be avoided. These can be rebased or squashed into one commit if you know how, but if you have the code already developed, you should be able to avoid them by adding things carefully in a logical order. On the other hand, don't be too fussy - better to get the (tidy, readable) code in with a messy commit history than not add it at all.

## Step 3: Compile and debug

Unless your code was already up to date with the main branch, you probably now have issues with compilation that you need to fix. You should include a test for any major changes to confirm that the feature still behaves as expected. Looking at the existing tests will give you ideas on how to set these up, but ask for help if you aren't sure.

## Step 4: Tidy and comment the code

All new code will be held to high standards of readability. You need to follow the design principles in [Adding an example](https://github.com/GRChombo/GRChombo/wiki/Adding-an-example), and the coding conventions in [Coding conventions](https://github.com/GRChombo/GRChombo/wiki/Coding-conventions) - in particular you will need to use [Clang Format](https://github.com/GRChombo/GRChombo/wiki/Using-Clang-Format). You should also draft documentation for the wiki for any major new features that need explaining. 

## Step 5: Create a pull request (PR)

Open a new Pull request (PR) in GitHub in the public GRChombo repository, requesting to merge code from your new branch into the main branch. 

This is a place for your new code to be reviewed by other members of the collaboration and optimised prior to inclusion. The format is mostly self explanatory, but will highlight the changes to the code you have made, and run basic tests on them.
More details on GitHub pull requests are given here:
[Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#:~:text=Pull%20requests%20let%20you%20tell,merged%20into%20the%20base%20branch.)

The main thing you need to do is write some text which explains what your amendment does, why it is needed, and how you have confirmed that it works as required. 

You can make the PR "draft" if you don't want anyone to look at it yet.

## Step 6 : Review

The code needs to be reviewed by someone else in the collaboration, and strictly it should not be someone from the same institution as you or who has collaborated on the same project that produced the code. It needs to be someone critical who can look at it with fresh eyes and really challenge whether it is good quality code. The person you want to review it should be tagged in the PR, if in doubt tag both @mirenradia and @KAClough and we will do it or delegate.

*TOP TIP: Don't take the review personally! Use it as a learning experience and really engage in the discussions to make the code as good as it can be. (Respectful) creative conflict is your friend.* 
