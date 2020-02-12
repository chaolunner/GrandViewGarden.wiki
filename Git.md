What is Git?
---

I like this explanation, so put it here :)

Git is a version control system (VCS) for tracking changes to files and coordinating changes between multiple people who are all working on the same code base.

One way to think about Git is to imagine a magical school bag. You can pull books out of your bag and do some work whenever you like. Once you’ve finished your homework, you can put the books back into your school bag, and the bag remembers what changes you made to all the books inside it.

What’s really clever is that this school bag can be synchronised with another magical school bag that lives in the clouds. Whenever you like, you can tell the bag to copy the contents of all the books to the sky-bag. If you lose your own school bag, you don’t have to worry, as you can just get a new one and grab all the books and writing from the sky-bag.

That’s not all though. All your friends at school also have magical school bags. They also keep their bags synchronised with the sky-bag. This means that you and your friends can all work on the homework together. If a friend has a better answer to a science question than you do, you can copy their answer from the sky-bag to your book.

It gets even better than that: your teacher also has a magical school bag. When she wants to check the homework, she just copies all the books from the sky-bag to her bag. She can then check through the answers from the whole class in one go. If she spots a mistake, she can write a comment in the margin of the book, and then all the magical bags from the whole class will have receive the comment. Only one person in the class needs to correct the mistake though, and then everyone in the class immediately has the correct answer.

How to Git with Unity
---

[Here's a pretty good blog about how to configure Git](https://robots.thoughtbot.com/how-to-git-with-unity)

- [Add Unity-specific .gitignore Settings](https://github.com/chaolunner/GrandViewGarden/blob/develop/.gitignore)

  - [gitignore](https://github.com/github/gitignore/blob/master/Unity.gitignore)

- Configure Unity For Version Control

  - Open the editor settings window

  - `Edit -> Project Settings -> Editor`

  - Make .meta files visible to avoid broken object references

  - `Version Control / Mode: "Visible Meta Files"`

  - Use plain text serialization to avoid unresolvable merge conflicts

  - `Asset Serialization / Mode: "Force Text"`

  - Save your changes

  - `File -> Save Project`

- [Use Git Large File Storage](https://github.com/chaolunner/GrandViewGarden/blob/develop/.gitattributes)

  - [git-lfs](https://github.com/git-lfs/git-lfs/tree/master/docs/api)

Git LFS
---

- [404] Object does not exist on the server ([Git LFS Issues 1935](https://github.com/git-lfs/git-lfs/issues/1935))

  - `git lfs push --object-id origin f8efcb92cf226f3cd236f7aa4a31e5cda7cd94a89bcece6241dbfc97986fe5e4`

    [[https://github.com/chaolunner/GrandViewGarden/wiki/images/ObjectDoesNotExistOnTheServer.png]]

  - `git lfs push --all origin master` (If such mistakes occur again and again, recommended to use this way)

- How to delete old Git LFS files from local storage

  - `git lfs prune`

- Show information about LFS files in the index and the working tree

  - `git lfs ls-files`

Migrating existing repository data to LFS
---

  Sometimes files end up committed within your repository when they should have been committed with LFS. This can be accidental, or can come up when converting an existing Git repository to use Git LFS. To make this possible, Git LFS ships with a git lfs migrate command that allows for such migrations:

- Using `git lfs migrate`

  - Install Git LFS v2.2.1 (or later)

  - Rewrite e.g. all `*.mp4` video files on the current branch that are not present on a remote:

    ```
    git lfs migrate import --include="*.mp4"
    ```

  - Alternatively, rewrite all *.mp4 video files on a given branch(es) regardless of whether they are present on a remote (may require a force-push):

    `git lfs migrate import --include="*.mp4" --include-ref=refs/heads/master --include-ref=refs/heads/my-feature`

  - Push the converted repository as a new repository:

    `git push`

- Cleaning up the .git directory after migrating

  The above successfully converts pre-existing git objects to lfs objects. However, the regular objects still persist in the .git directory. These will be cleaned up eventually by git, but to clean them up right away, run:

  ```
  git reflog expire --expire-unreachable=now --all

  git gc --prune=now
  ```

Find more on the [Git LFS Tutorial](https://github.com/git-lfs/git-lfs/wiki/Tutorial) or you can use <a href="#bfg">BFG</a> to migrate a repo to Git LFS

Use BFG to migrate a repo to Git LFS
---

Run all of the following commands from the terminal.

- Clone the repo

  `git clone --mirror git@bitbucket.org:<username>/<repo-name>.git`

  Cloning with the mirror flag gives you a bare repository. Do this to ensure you get all the branches from you and your team mates.

  This will create a folder called <repo-name>.git

- Back up the cloned repo

  Make a backup of the  <repo-name>.git folder so if anything goes wrong you can revert to this version.

- Fetch LFS

  `cd <repo-name>.git`

  `git lfs fetch --all`

  --mirror command should also fetch the LFS, but it seems that the support is not very good, so on the safe side, do this operation once.

- Convert the Git history with BFG

  Make sure you've downloaded latest BFG version from https://rtyley.github.io/bfg-repo-cleaner/.

  Use the absolute path to the location of the downloaded bfg-x.x.x.jar file.

  `java -jar <path to>bfg-x.x.x.jar --convert-to-git-lfs "*.{png,mp4}" --no-blob-protection`

  `java -jar <path to>bfg-x.x.x.jar --convert-to-git-lfs "*.{cubemap,unitypackage,apk,exe,ipa,pdf,dll,pdb,so,7z,bz2,gz,rar,tar,zip,3dm,3ds,blend,c4d,collada,dae,dxf,fbx,jas,lws,lxo,ma,max,mb,obj,ply,skp,stl,ztl,abc,aif,aiff,it,mod,mp3,ogg,s3m,wav,xm,otf,ttf,bmp,exr,gif,hdr,iff,jpeg,jpg,pict,png,psd,tga,tif,tiff,ai,asd,pmp,asf,avi,flv,mov,mp4,mpeg,mpg,ogv,wmv,a,arobject,lxo,reason,rns}" --no-blob-protection`

  This example converts png and mp4 file types, but you can specify other file types to convert as well.

  This will rewrite all the history of all the branches, replacing all the png or mp4 files with LFS versions.

- Prune LFS

  `git reflog expire --expire=now --all && git gc --prune=now`

  the BFG rewrites history, extracting files to lfs or objects and adding .gitattributes for LFS tracking

- Initialize Git LFS

  `git lfs install`

  This adds the pre-push hook to the bare repo.

- Push the converted repository back to Github

  `git push --force --all`

  This will push all your large files to the LFS storage, then overwrite your Git history with the new rewritten history.

- What problem you may meeting

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/BFGPushRejected.png]]

Find more on the [Git LFS Support](https://github.com/rtyley/bfg-repo-cleaner/releases/tag/v1.12.5)

Delete GitHub wiki revisions
---

```
# Delete prior revisions from a GitHub wiki so that only the most-recent
# version of the content is available.

# Clone the wiki.
git clone https://github.com/chaolunner/GrandViewGarden.wiki.git

# Remove the .git folder.
rm -rf .git

# Reconstruct the local repo with only latest content
git init
git add .
git commit -m "Initial commit"

# Push to GitHub
git remote add origin https://github.com/chaolunner/GrandViewGarden.wiki.git
git push -u --force origin master
```