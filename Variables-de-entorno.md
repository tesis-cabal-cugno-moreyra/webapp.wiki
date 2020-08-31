# Variables de entorno

Documentación: [Vue.JS Mode & Env](https://cli.vuejs.org/guide/mode-and-env.html#modes)

En resumen, debemos tener 3 archivos para dividir desarrollo, testing y producción.

* **.env**, para desarrollo.
* **.env.production**, para producción.
* **.env.testing**, para testing (no usado por el momento).

Los tres archivos no deberían tener seguimiento, ya que puede variar en los distintos entornos. Lo ideal es mantener actualizado el archivo **.env.example** con las claves y valores por defecto, documentando las que sean necesarias.
