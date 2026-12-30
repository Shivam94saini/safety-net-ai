(git clone) is use to clone repo from github by there link 

cd it is for change directory- new folder - foler in a folder 
like safety-net-ai has git and github.md 

ls it is for list files - for view al the files 
ls -a is for view hidden files 

git status it tell the status of the folder 

untrack - new file yet git dosn't track yet 
modefied - some changes has been done in file 
staged - file is ready to be committed 
unmodefied - unchanged 

## 2. Add, commit aur push (29:50–39:03)

Git mein changes save karne ka basic flow working directory se staging area aur phir commit tak jata hai.

1. File edit aur save karo.
2. `git add <file>` se selected file ka current change stage karo. `git add .` current directory aur uske andar ke eligible changes stage karta hai. Pehle status check karna useful hai.
3. `git commit -m "Add new paragraph"` staged changes ka local record banata hai. Message mein clearly likho ki kya change hua.
4. `git push origin main` local `main` branch ke commits ko `origin` remote par bhejta hai.

`origin` remote ka common naam hai. `main` branch ka naam hai. Commit local hota hai. GitHub par latest commits dekhne ke liye push karna padta hai, agar remote par push karne ki permission ho.

## 3. Local project ko GitHub se connect karna (39:04–44:39)

Agar project pehle se computer par bana hai, to us folder mein Git initialize kar sakte hain.

1. Project folder mein `git init` run karo.
2. `git status` se files check karo.
3. `git add .` aur `git commit -m "Add initial files"` se initial commit banao.
4. GitHub par new repository banao. Existing local project ko seedha push karna ho to remote ko README se initialize na karna simple rehta hai.
5. `git remote add origin <repository-url>` se remote connect karo.
6. `git remote -v` se remote URLs verify karo.
7. Branch name check karke `git push -u origin main` run karo. Agar branch ka naam alag hai, wahi naam use karo.

## 4. Branches aur upstream (44:41–49:35)

Branch development ki ek separate line hoti hai. Isse feature par kaam karte waqt main branch ko stable rakhna aasaan hota hai.

| Command | Kaam |
|---|---|
| `git branch` | Local branches aur current branch dikhata hai. |
| `git branch -m main` | Current branch ka naam main karta hai. |
| `git checkout -b feature-one` | Nayi branch banakar us par switch karta hai. |
| `git checkout main` | Main branch par switch karta hai. |
| `git branch -d feature-one` | Safely merged local branch delete karta hai. |
| `git push -u origin feature-one` | Branch push karke upstream set karta hai. |

Upstream set hone ke baad aam taur par `git push` aur `git pull` se linked remote branch ke saath kaam kar sakte hain. Branch delete karne se pehle check karo ki uska useful work merge ho gaya hai.

## 5. Branch workflow aur merge (49:36–57:29)

Har feature ke liye alag branch banane se multiple developers parallel kaam kar sakte hain. Feature complete hone par uske commits ko main branch mein merge kiya ja sakta hai.

- `git diff main feature-one` dono branches ke committed versions ke differences dikhata hai.
- Local merge ke liye pehle target branch par jao, jaise `git checkout main`, phir `git merge feature-one` run karo.
- Merge se pehle uncommitted changes check karo. GitHub par merge hua ho to local copy ko update karna bhi zaroori ho sakta hai.

## 6. Pull request aur pull (57:30–60:44)

Pull request (PR) GitHub par changes review aur merge karne ki request hoti hai.

1. Feature branch ko GitHub par push karo.
2. GitHub par compare karke PR create karo.
3. Base branch aur compare branch verify karo. Example mein base `main` aur compare `feature-one` ho sakti hai.
4. Useful title aur description likho. Review ke baad PR merge ki ja sakti hai.

`git pull origin main` remote main ke changes fetch karke current local branch mein integrate karta hai. Isliye pull se pehle correct local branch check karo. GitHub par merge hone se local files apne aap update nahi hoti.

## 7. Merge conflicts (60:45–65:31)

Jab Git ek hi jagah ke different changes ko automatically combine nahi kar pata, merge conflict aa sakta hai.

1. `git status` se conflicted files identify karo.
2. File mein conflict markers aur dono versions dekho.
3. Required content choose ya combine karo. Conflict markers hatao aur file save karo.
4. `git add <file>` se resolved file stage karo.
5. Merge complete karne ke liye `git commit` run karo. Phir status check karo.

VS Code mein current aur incoming changes ko compare karne ke options mil sakte hain. Final content ko check karna zaroori hai.

## 8. Changes undo karna (65:33–71:20)

- `git reset <file>` file ko staging area se hata deta hai. Working file ke edits rehte hain.
- `git reset` sab staged changes unstage karta hai.
- `git log` commit history dikhata hai. Log view se bahar aane ke liye aam taur par `q` press karo.
- `git reset HEAD~1` current branch ko ek commit peeche le jata hai. Default mixed reset working files mein changes rakhta hai aur index ko target commit se match karta hai.
- `git reset <commit-hash>` branch ko selected commit par le jata hai. Hash `git log` se mil sakta hai.
- `git reset --hard <commit-hash>` tracked files aur staging area ko target commit se match karta hai. **Savdhaani:** uncommitted tracked changes permanently lose ho sakte hain. Pehle useful work ka backup lo.

Shared branch par already pushed commits ko reset karne se history rewrite karni pad sakti hai. Aise cases mein `git revert <commit-hash>` se undo karne wala naya commit banana aksar behtar hota hai.

## 9. Fork aur open-source contribution (71:24–73:36)

Fork GitHub par kisi repository ki copy apne account mein banata hai. Clone local computer par copy banata hai.

Useful contribution ke liye original project ki guidelines padho, fork ko clone karo, separate branch par meaningful change karo aur apne fork par push karo. Phir original repository mein PR create karo. Sirf practice ke liye kisi public project par unnecessary PR mat bhejo. Practice apni repository mein karo.

## Quick revision

**Local workflow:** Edit → Status → Add → Commit → Push  
**Team workflow:** Branch → Changes → Commit → Push → PR → Review → Merge → Pull

Git local version history manage karta hai. GitHub repositories host karta hai aur collaboration ke tools deta hai.