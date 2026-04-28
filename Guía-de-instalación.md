Estos son los pasos a seguir para instalar la aplicación en tu dispositivo.

## 1. Clonación del proyecto
En la página del proyecto, hay un botón verde que dice "Code". Aquí están las opciones para el clonado del proyecto.

<img height="300" src="https://github.com/user-attachments/assets/d3418d4d-2255-4c53-8320-4a3df16b07c4" />

Puedes clonarlo con git bash, Github Desktop, GitKraken, etc. También puedes descargarlo simplemente.

## 2. Inicialización de la Base de Datos
Una vez tengas el proyecto en tu máquina, deberas ejecutar el archivo [anticape_db.sql](https://github.com/Diebeck/AntiCape-Corp/blob/main/Data-Base/config/anticape_db.sql) en una instancia MySQL.

Su ruta es `/Data-Base/config/anticape_db.sql`

<img height="300" src="https://github.com/user-attachments/assets/0b6b631b-26af-4964-ad44-169e67f365d0" />

## 3. Ejecución del proyecto Java

Importar el [proyecto de Java](https://github.com/Diebeck/AntiCape-Corp/tree/main/Programacion/java) a tu software preferido, Eclipse, IntelliJ, etc. Su ruta es `Programacion/java`.

<img height="125" src="https://github.com/user-attachments/assets/a07befc4-5d84-4909-bdb5-33a3c9ed57c3" />

<img height="300" src="https://github.com/user-attachments/assets/d9d3a3d8-7072-4f59-899f-52813faab601" />

Primero se debe cambiar el usuario y contraseña para acceder a la base de datos.

Para ello, cambiar las variables `user_db` y `password_db` dentro de la clase `Acceso_BD` a las credenciales de la base de datos:

<img width="340" height="47" src="https://github.com/user-attachments/assets/fd3adc1e-8843-455d-a951-274d5e1b3785" />

Después, se puede iniciar el programa ejecutando la clase `Main.java` dentro de `src/main`.

La pantalla de inicio ahora se debería ver.

<img height="300" src="https://github.com/user-attachments/assets/e49f613e-ea75-461d-a9cb-694e7eea7c72" />

Ahora que lo tienes instalado, aquí tienes el [[Manual de Usuario]]