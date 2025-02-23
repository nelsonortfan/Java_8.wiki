A continuación los pasos para subir los cambios a un repositorio de Github:

1. Haber creado el repositorio remoto en Github

2. Una vez tengamos nuestro proyecto local, arrancar el versionamiento con:

     **git init**

3. Agregar los cambios del proyecto con el comando:

     **git add .**

4. Agregar un mensaje de commit:

     **git commit -m "mensaje para subir cambios"**

5. Cambiar a la rama default que tenga el repositorio remoto, en nuestro caso Main:

    **git branch -M main**

6. Apuntar al repositorio remoto:

     **git remote add origin https://github.com/nelsonortfan/Java_8**

7. Hacer el push de los cambios:

     **git push -u origin main**

Esto subira el código generado en nuestro repositorio.
