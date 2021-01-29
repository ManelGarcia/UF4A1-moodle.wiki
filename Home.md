## Instalación de Moodle

Moodle es una plataforma de aprendizaje diseñada para proporcionarle a educadores, administradores y estudiantes un sistema integrado único, robusto y seguro para crear ambientes de aprendizaje personalizados. 
Según se menciona en la página oficial, para instalar Moodle es necesario cumplir unos requisitos: 

* Un sistema operativo funcional que pueda aguantar el software.
* Un servidor web (en el caso de esta wiki será **Apache**).
* Php, preferiblemente la versión más actualizada.
* Una base de datos como **MySQL**.
* Un navegador regular para acceder para acceder a la pagina del Moodle.

Ahora que ya cumplimos los requisitos podemos empezar con la instalación.
El primer paso es acceder a la pagina oficial de Moodle y descargar el archivo comprimido _(https://moodle.org/)_

![](https://github.com/ManelGarcia/UF4A1-moodle-/blob/main/1.png)

El archivo tendrá que ser descomprimido para posteriormente ser colocado en la carpeta _C:\xampp\htdocs_. Después iniciamos **Apache** y **MySQL** desde **Xampp** y accedemos a **phpMyAdmin** desde _localhost_ en el buscador. Desde ahí creamos una nueva base de datos con el mismo nombre que la carpeta que esta en _htdocs_ y accedemos a trabes de _localhost/Moodle_ (o el nombre que se haya elegido para la carpeta). Esto anterior nos llevará a lo siguiente:

![](https://github.com/ManelGarcia/UF4A1-moodle-/blob/main/2.png)

En esta pantalla tenemos que elegir el idioma que tomará el proceso de instalación y el Moodle más adelante.

![](https://github.com/ManelGarcia/UF4A1-moodle-/blob/main/3.png)

En la pantalla superior se decide la URL de la pagina, la dirección del directorio que hemos elegido antes y la de los datos dentro de este directorio.

![](https://github.com/ManelGarcia/UF4A1-moodle-/blob/main/4.png)

Aquí es para elegir el servidor de base de datos. En nuestro caso será **MySQL**.

![](https://github.com/ManelGarcia/UF4A1-moodle-/blob/main/5.png)

Arriba habrá que elegir la dirección, el nombre de la base, el usuario root sin contraseña, el prefijo de la tabla y el puerto que es el mismo que utiliza **MySQL**.

![](https://github.com/ManelGarcia/UF4A1-moodle/blob/main/6.png)

Esta pantalla es para las comprobaciones sobre el servidor. Si esta correctamente saldrá un **OK** de color verde, si tiene alguna característica mejorable saldrá un **Revisar** en naranja y por ultimo si hay algún problema que no pueda ser omitido estará el **Revisar** en rojo.

![](https://github.com/ManelGarcia/UF4A1-moodle/blob/main/7.png)

Una vez el paso anterior este terminado saldrá una pantalla como la que se ve arriba, eso quiere decir que se está instalando todo por el momento correctamente. 

Una vez se haya terminado de instalar, nos dejara introducir el usuario principal que utilizaremos.

![](https://github.com/ManelGarcia/UF4A1-moodle/blob/main/9.png)

Ahora nos pedirá un nombre completo, un nombre corto para mostrar y una descripción del Moodle

![](https://github.com/ManelGarcia/UF4A1-moodle/blob/main/10.png)

Y una vez el paso anterior este completo ya tendremos un sitio de Moodle listo para su pleno funcionamiento como el que se ve arriba.