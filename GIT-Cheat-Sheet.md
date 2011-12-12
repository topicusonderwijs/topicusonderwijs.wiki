Hier een korte cheat sheet met handige commandos:

`git clone <url>`

clone een repo naar je eigen pc, de repo op <url> wordt de origin.

`git add <file>`

voeg een unstaged change to aan je staging area (de changes die gecommit gaan worden).

`git rm <file>`

verwijder bestand uit je working area en voeg de change to aan je staging area (de changes die gecommit gaan worden).

`git mv <file>`

verplaats bestand binnen je working area en voeg de change to aan je staging area (de changes die gecommit gaan worden).

`git status`

toon de changes in de staging area, untracked changes en de untracked changes.

`git commit`
`git commit -m "hier je message"`
`git commit -am "hier je message"`

commit alle changes in je staging area

`git pull`
`git pull origin master`

Haal aanpassingen op (van origin) en pas ze direct lokaal toe. Default is het bij git een merge. Bij onderwijs is het de bedoeling dat dit een rebase is. Als je niet weet of het bij jou zo is ingesteld vraag Emond/Martijn/Hielke.

`git fetch`
`git fetch origin master`

Haal aanpassingen op van origin maar pas ze nog niet lokaal toe.

`git merge <commit>`

Merge de opgegeven commit in je lokale repo.

`git rebase`
`git rebase origin master`

Een ingewikkeldere merge actie, hierdoor blijft de commit history wat netter.

`git log -5'
Toon de commit log. -5 geeft de laatste 5 commits.

`git checkout master`
`git checkout -b test`

Schakel over naar een andere branch. -b maakt een nieuwe branch.

`git branch`
`git branch -d test`
`git branch -D test` (-d | -D) [-r] <branchname>...
Toon, creer of verwijder branch. -d verwijdert de branch lokaal, -D verwijdert hem ook op de origin.

`git reset --hard HEAD`

Lijkt op svn revert. Alle changes ongedaan maken en de huidige branch zn head naar HEAD laten wijzen.
