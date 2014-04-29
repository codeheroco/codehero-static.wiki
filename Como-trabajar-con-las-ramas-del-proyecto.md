### Como unir (merge) un feature branch

- Primero `git pull --rebase` en vez de `git pull`.
- Si el **"feature branch" ha vivido mucho tiempo y se necesita probar los últimos cambios que existen en master dentro de este "feature branch"** se debe realizar un `git merge master` estando parado en el "feature branch".
- Si se require **unir el "feature branch" en master** y estamos parados en master hacemos `git merge --no-ff <feature-branch>`.
- Si es **un sólo commit (feature) lo que se require unir a master** es posible realizar `git cherry-pick <feature-branch>` aunque no necesario. Se puede emplear el paso anterior si se prefiere.

### Como subir (push) a commits a un feature branch

- **(Paso no obligatorio)** Antes de hacer push para subir los cambios a un "feature branch" (exista o no) se debería ajustar el historial de cambios (commits) antes de subirlos haciendo: `git rebase -i @{u}` si la versión de git menor a 1.7.6 o `git rebase -i` con una posterior.
- Luego de que se ajustaron los cambios de la rama y se modificó el historial **(de haber sido necesario)** se realiza el `git push`.

La [Referencia](http://mislav.uniqpath.com/2013/02/merge-vs-rebase/) a estas reglas está aquí.