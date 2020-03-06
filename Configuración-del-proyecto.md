## Procedimiento para la correcta configuración de las ramas en local

1. Clonar el proyecto en la carpeta elegida
2. Utilizar "git branch -r" para visualizar las ramas en remoto y "git branch" para las locales.
3. Para traer una rama remota, seguir los siguientes pasos:
     * Escribir "git checkout -b <nombre_rama>" para crear la rama <nombre_rama> en local. 
       Es importante escribir el mismo nombre que tiene la rama en remoto que queremos traer.
     * Utilizar "git pull origin <nombre_rama>" para actualizar la rama creada con la remota.
     * Finalmente, escribir "git branch --set-upstream-to=origin/<nombre_rama> <nombre_rama>" para tenerla actualizada con 
         la remota

## Explicación forma de trabajo FRONTEND

En la raíz de la carpeta board, existen cuatro subcarpetas por cada módulo además de la **base**. Esta carpeta "base" servirá para definir el header y el menú estático de la página.
En cada módulo existe dos carpetas principales:
* **templates**, en la que estarán los archivos html puros
* **static**, en la que se encuetran las carpetas css y scripts en la que se guardan los archivos correspondientes