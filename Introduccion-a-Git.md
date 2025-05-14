 # INTRODUCCION A GIT

**1. Generar una key de conexión desde Git**

     ssh-keygen -t ed25519 -C "CorreoDeLaCuenta@host.dominio"

Luego hará una pregunta de confirmación, escribimos "yes" para continuar. Esto generará dos archivos: ed25519 y ed25519.pub

Se debe abrir el .pub con cat
 
    cat ed 25519.pub

Y esto mostrará la llave. Se debe copiar desde "ssh key" hasta donde termina el correo eletrónico.

**2. Dar el acceso desde github agregado una SSH key**

Para conectar Git a GitHub, necesitamos generar una key en github. 

1. En github, ir al perfil.

2. Clic en "Settings".

3. Ir al apratado de "SSH and GPG keys".

4. Dar clic en el botón verde "New SSH key".

5. Agregar el título para la nueva clave.

6.- Pegar la clave que se copió de git.

**3. Desde Git, se debe comenzar un agente para la comunicación.**
