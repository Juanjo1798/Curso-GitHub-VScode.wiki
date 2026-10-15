## Instalacion

Git lo descargué de la pagina git-smc.com la página oficial de git, mi version de git es git version 2.55.0.windows.5 y elegí todas las opciones que vienen por defecto, menos la de agregarla al PATH de VSCode.

## Configuración

Como el repositorio lo subí a github desde VSCode, no necesité usar el comando git init, para que empiece a hacer seguimiento, pero el orden de los comandos sería:
git init
git add .
git commit -m "First Commit"
git push

Cuando queramos traer el repositorio de vuelta en cualquier ordenador, lo primero que usaremos es git clone(Usando el enlace que proporciona github para hacer el clone), despues unicamente usaremos git pull para mantenerlo actualizado y seguir por el ultimo commit realizado.

## Uso
todos los usados anterior mente.
git init --> Inicializa el repositorio.
git add . --> Manda a stage todos los archivos del repositorio.
git commit -m "titulo del commit" --> Se podría decir que es como una firma para saber lo que hace el proyecto en ese punto(modificacion que se ha realizado, etc etc), despues usaremos esto commits por si rompemos el proyecto, poder volver a atras.
git push --> Sube el commit a github (El repositorio/proyecto completo).
git merge (nombre de la rama) --> Cuando sacamos una rama para hacer alguna prueba, usamos este comando para volver a meterla en la rama principal, normalmente llamada main o master.
git reset --> Sirve para volver commits a atras, si usamos --hard, todos los commits en adelante se borrarán.
git pull --> Una vez que el proyecto esta clonado en el pc, con git pull traerá los cambios automaticamente.
git clone (link que proporciona github del repositorio) --> Sirve para clonar el repositorio en cualquier ordenador.
--force --> Forzamos a que se hagan acciones que git suele restringir. (Ejemplo: git reset ... --force o git commit "" --force)

## Mi flujo de trabajo
Imaginemos que no tengo el repositorio en mi ordenador, lo primero que hago es un git clone, despues trabajo en el repositorio, si todo va bien, hago un git add . para pasar los archivos a staged, despues git commit -m "titulo del commit" para hacer la "FIRMA" y despues git push, para importar el repositorio a github.

## Problema que tuve
Cuando trabajabamos con eclipse, al guardar metadatos, solia dar muchos problemas al hacer el git pull, alguna vez se llego a romper el repositorio por lo que tuve que hacer un git reset --hard "nombre del commit" para volver a ese commit donde estaba el repositorio funcionando bien y despues volver a importarlo arreglado.

