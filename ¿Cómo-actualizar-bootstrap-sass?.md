Bootstrap-sass se encuentra como un `gem` en el proyecto, y está dentro del archivo `Gemfile`. Si se desea actualizar a la última versión de la gema y por ende a la posible última versión de Twitter Boostrap se debe verificar primero cual es el número de la nueva versión a instalar, ya sea directo en [rubygems](rubygems.org) o utilizando el comando `gem search`. Posterior a eso debemos analizar si no hace falta tocar el [pessimistic operator ~>](http://robots.thoughtbot.com/rubys-pessimistic-operator) para esta gema; de ser así solo debemos escribir `bundle update bootstrap-sass`, de lo contrario debemos modificar el número de la versión (en el `Gemfile`) y luego aplicar el comando `bundle update bootstrap-sass`.

Una vez que se hayan actualizado los archivos locales de la gema solo debemos correr el siguiente comando:

```sh
cp $(bundle show bootstrap-sass)/vendor/assets/stylesheets/bootstrap/* \
   _assets/stylesheets/bootstrap
```

Por último debemos tener en cuenta de borrar el archivo `_assets/stylesheets/bootstrap/bootstrap.scss`.

Antes de realizar el **commit** revisar los cambios que se están haciendo ***meticulosamente*** ya que no deseamos tener un desastre por hacer las vainas a los "coñazos".