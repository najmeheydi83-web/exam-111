
S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git config --global user.name "najmeheydi"

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git config --global user.email "najmeheydi83@gmail.com"

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git branch a

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git branch -a
  a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/loyalty
  remotes/origin/feature/seasonal
  remotes/origin/main

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch feature/loyalty+
fatal: invalid reference: feature/loyalty+

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch feature/loyalty
branch 'feature/loyalty' set up to track 'origin/feature/loyalty'.
Switched to a new branch 'feature/loyalty'

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (feature/loyalty)
$ git switch feature/seasonal
branch 'feature/seasonal' set up to track 'origin/feature/seasonal'.
Switched to a new branch 'feature/seasonal'

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (feature/seasonal)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git branch -a
  a
  feature/loyalty
  feature/seasonal
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/loyalty
  remotes/origin/feature/seasonal
  remotes/origin/main

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git add README.md

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git commit -m "s111 set my name and student id"
[main 9942bbc] s111 set my name and student id
 1 file changed, 2 insertions(+), 2 deletions(-)

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch -c newbranch
Switched to a new branch 'newbranch'

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git add lable.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git add label.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git commit -m "write def make_label"
[newbranch d1240b4] write def make_label
 2 files changed, 6 insertions(+)
 create mode 100644 label.py
 create mode 100644 lable.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git push -u origin --all
info: please complete authentication in your browser...
remote: Permission to akramebadi1400-cell/exam-shop.git denied to najmeheydi83-web.
fatal: unable to access 'https://github.com/akramebadi1400-cell/exam-shop.git/': The requested URL returned error: 403

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git push -u origin --all
info: please complete authentication in your browser...
remote: Permission to akramebadi1400-cell/exam-shop.git denied to najmeheydi83-web.
fatal: unable to access 'https://github.com/akramebadi1400-cell/exam-shop.git/': The requested URL returned error: 403

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git push -u origin --all
info: please complete authentication in your browser...
remote: Permission to akramebadi1400-cell/exam-shop.git denied to najmeheydi83-web.
fatal: unable to access 'https://github.com/akramebadi1400-cell/exam-shop.git/': The requested URL returned error: 403

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git status
On branch newbranch

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch newbranch
# Changes to be committed:
#       deleted:    lable.py
#
~
~
~
.git/COMMIT_EDITMSG [unix] (12:00 06/12/2026)                                                                             8,1 Allrecording @q



S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git remote set-url origin https://github.com/najmeheydi83-web/exam-111

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git push -u origin --all
info: please complete authentication in your browser...
Enumerating objects: 22, done.
Counting objects: 100% (22/22), done.
Delta compression using up to 16 threads
Compressing objects: 100% (17/17), done.
Writing objects: 100% (22/22), 2.17 KiB | 2.17 MiB/s, done.    
Total 22 (delta 7), reused 14 (delta 4), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (7/7), done.
To https://github.com/najmeheydi83-web/exam-111
 * [new branch]      a -> a
 * [new branch]      feature/loyalty -> feature/loyalty
 * [new branch]      feature/seasonal -> feature/seasonal
 * [new branch]      main -> main
 * [new branch]      newbranch -> newbranch
branch 'a' set up to track 'origin/a'.
branch 'feature/loyalty' set up to track 'origin/feature/loyalty'.
branch 'feature/seasonal' set up to track 'origin/feature/seasonal'.
branch 'main' set up to track 'origin/main'.
branch 'newbranch' set up to track 'origin/newbranch'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git pull origin main
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 897 bytes | 149.00 KiB/s, done.
From https://github.com/najmeheydi83-web/exam-111
 * branch            main       -> FETCH_HEAD
   9942bbc..8ecd126  main       -> origin/main
Updating 9942bbc..8ecd126
Fast-forward
 label.py | 3 +++
 lable.py | 3 +++
 2 files changed, 6 insertions(+)
 create mode 100644 label.py
 create mode 100644 lable.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch -c newbranch2
Switched to a new branch 'newbranch2'

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git add cart.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git commit -m "add def free_shipping"
[newbranch2 475e441] add def free_shipping
 1 file changed, 3 insertions(+)

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git switch main
error: Your local changes to the following files would be overwritten by checkout:
        cart.py
Please commit your changes or stash them before you switch branches.
Aborting

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git add cart.py

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git commit -m "edit def add_item"
[newbranch2 87f7370] edit def add_item
 1 file changed, 1 insertion(+), 1 deletion(-)

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (newbranch2)
$ git switch main
D       lable.py
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git pull origin main
From https://github.com/najmeheydi83-web/exam-111
 * branch            main       -> FETCH_HEAD
Already up to date.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git merge newbranch2
Updating 8ecd126..87f7370
Fast-forward
 cart.py | 5 ++++-
 1 file changed, 4 insertions(+), 1 deletion(-)

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git push origin main
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 16 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 594 bytes | 594.00 KiB/s, done.
Total 6 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 2 local objects.
To https://github.com/najmeheydi83-web/exam-111
   8ecd126..87f7370  main -> main

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch main
D       lable.py
Already on 'main'
Your branch is up to date with 'origin/main'.

Merge branch 'feature/loyalty'
# Please enter a commit message to explain why this merge is necessary,
# especially if it merges an updated upstream into a topic branch.
#
# Lines starting with '#' will be ignored, and an empty message aborts
# the commit.
~
~
~
~
~
.git/MERGE_MSG [unix] (12:20 06/12/2026)                                                                                  1,1 All
"~/Desktop/New folder/exam-shop/.git/MERGE_MSG" [unix] 6L, 257B




S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git switch main
fatal: cannot switch branch while merging
Consider "git merge --quit" or "git worktree add".

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git merge feature/loyalty
fatal: You have not concluded your merge (MERGE_HEAD exists).
Please, commit your changes before you merge.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git add .

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git commit -m "merge"
[main 0f6b178] merge

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 300 bytes | 300.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/najmeheydi83-web/exam-111
   87f7370..0f6b178  main -> main

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git branch -a
  a
  feature/loyalty
  feature/seasonal
* main
  newbranch
  newbranch2
  remotes/origin/HEAD -> origin/main
  remotes/origin/a
  remotes/origin/feature/loyalty
  remotes/origin/feature/seasonal
  remotes/origin/main
  remotes/origin/newbranch
(END)




S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git switch main
Already on 'main'
Your branch is up to date with 'origin/main'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git pull origin main
From https://github.com/najmeheydi83-web/exam-111
 * branch            main       -> FETCH_HEAD
Already up to date.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git merge feature/loyalty
Already up to date.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ it push origin main
bash: it: command not found

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git push origin main
Everything up-to-date

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git switch main
Already on 'main'
Your branch is up to date with 'origin/main'.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git pull origin main
From https://github.com/najmeheydi83-web/exam-111
 * branch            main       -> FETCH_HEAD
Already up to date.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)     
$ git merge feature/seasonal
Auto-merging config.py
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts and then commit the result.

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git merge feature/seasonal
error: Merging is not possible because you have unmerged files.












E325: ATTENTION
Found a swap file by the name "~/Desktop/New folder/exam-shop/.git/.COMMIT_EDITMSG.swp"
          owned by: S7-4   dated: Sun Dec 06 12:00:34 2026    
         file name: ~S7-4/Desktop/New folder/exam-shop/.git/COMMIT_EDITMSG
          modified: no
         user name: S7-4   host name: SITE7-4
        process ID: 1272 (STILL RUNNING)
While opening file "/c/Users/S7-4/Desktop/New folder/exam-shop/.git/COMMIT_EDITMSG"
             dated: Sun Dec 06 12:29:33 2026
      NEWER than swap file!

(1) Another program may be editing the same file.  If this is 
the case,
    be careful not to end up with two different instances of the same
#
# On branch main
# Your branch is up to date with 'origin/main'.
#
# All conflicts fixed but you are still merging.
#
# Changes to be committed:
#       modified:   cart.py
#       modified:   config.py
#       new file:   seasonal.py
#
.git/COMMIT_EDITMSG[RO] [unix] (12:29 06/12/2026)     24,1 Bot                                                         




S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main|MERGING)
$ git commit -m "complet commit"
[main ecc9c12] complet commit

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git main push origin main
git: 'main' is not a git command. See 'git --help'.

The most similar command is
        mailinfo

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$ git push origin main
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 468 bytes | 468.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/najmeheydi83-web/exam-111
   0f6b178..ecc9c12  main -> main

S7-4@SITE7-4 UCRT64 ~/Desktop/New folder/exam-shop (main)
$