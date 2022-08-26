## Markdown Links

[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)


## Memo on GIT


- Clone the repository
    - Open you terminal by doing `WIN+R` then type `cmd`
    - move in your github root folder  ex: 'c:/myGitHub'
    - you can then type
      ```bash
        git clone https://...../myprojet.git
      ```
- You can then modify the files
.....
.....
- commit and push your modification
    - Open you terminal by doing `WIN+R` then type `cmd`
    - Move in the folder `c:/myGitHub/myprojet` 
    - add the file using `git add <the files>` (you can add all files using `git add .`)
    - check the list files with `git status`
    - You can now `git commit -m"This is my commit message"`
    - Then, you can pull the repo `git pull origin master`
    - Finally you can push: `git push origin master`
