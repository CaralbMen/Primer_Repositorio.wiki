 # INTRODUCCION A GIT

**1. Generar una key de conexión desde Git**

     ssh-keygen -t ed25519 -C "CorreoDeLaCuenta@host.dominio"

Luego hará una pregunta de confirmación, escribimos "yes" para continuar. Esto generará dos archivos: id_ed25519 e id_ed25519.pub

Se debe abrir el .pub con cat
 
    cat ed id_25519.pub

Y esto mostrará la llave. Se debe copiar desde "ssh key" hasta donde termina el correo eletrónico.

**2. Dar el acceso desde github agregado una SSH key**

Para conectar Git a GitHub, necesitamos generar una key en github. 

1. En github, ir al perfil.

2. Clic en "Settings".

3. Ir al apratado de "SSH and GPG keys".

4. Dar clic en el botón verde "New SSH key".

5. Agregar el título para la nueva clave.

6.- Pegar la clave que se copió de git.

**3. Comenzar un agente de comunicación desde Git**

     eval "$(ssh-agent -s)"

Luego, añadir la key que se generó

     ssh-add ~/.ssh/id_25519.pub  //Es importante que sea el .pub (público)

**4. Comprobar la conexión**

     ssh -T git@github.com //Si esto retorna "Succesfull" todo salió bien.

**Para exportar cambios que se realizaron**

     git push -u origin main

**Para verificar que estemos al día**

     git push

     git pull

**Generalmente se siguen los siguientes pasos cada que se entra a trabajar en este repositorio**

1. git status -s //Para ver los archivos

2. git add. //Cambiar el modo a "modificar"

3. git status -s //Se vuelve a hacer para verificar que los archivos se hayan cambiado de modo (se pone una letra en el nombre del archivo

4. git commit -m "Descripción de lo que se hizo"

5. git push 

6. git pull //Deben devolver que todo está al día

