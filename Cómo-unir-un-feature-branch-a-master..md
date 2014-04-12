En pocas palabras.

* `git pull --rebase` instead of git pull
* `git rebase -i @{u}` con una versión de git menor a 1.7.6 o `git rebase -i` con una posterior.
* (en un "long-lived feature branch" **paso no siempre es necesario**) `git merge master` para actualizarlo con los últimos cambios de master y hacerlo compatible para el merge sin conflictos. 
* (en “master”) `git merge --no-ff <feature-branch>` para agregar un feature a master.

Si un “feature branch” contiene solo 1 commit, evitar el merge y realizar:
* (en “master”) `git cherry-pick <feature-branch>`

[Referencia](http://mislav.uniqpath.com/2013/02/merge-vs-rebase/)