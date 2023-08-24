1. Instala XAMPP y asegúrate de que el servidor web Apache y el servidor de bases de datos MySQL estén en funcionamiento.
3. Clona este repositorio en tu directorio de proyectos de XAMPP (`htdocs` en la mayoría de los casos, normalmente se encuentra en la carpeta donde instalaste XAMPP).
4. Abre tu navegador web y accede a la URL `http://localhost/nombre-de-la-carpeta-del-proyecto`.


## Proceso de instalacion XAMPP
-Descarga XAMPP:
Ve al sitio web oficial de XAMPP ([Link de instalacion](https://www.apachefriends.org/)) y descarga la versión adecuada para tu sistema operativo.

-Ejecuta el Instalador:
Una vez descargado, ejecuta el archivo de instalación que descargaste. Es posible que aparezcan ventanas emergentes de seguridad; asegúrate de permitir que el instalador continúe.

-Elige los Componentes:
Durante el proceso de instalación, se te pedirá que elijas qué componentes deseas instalar. Por lo general, Apache, MySQL y PHP están seleccionados por defecto. Puedes dejarlos seleccionados y luego hacer clic en "Next" o "Siguiente".

-Elige la Carpeta de Instalación:
Selecciona la carpeta en la que deseas instalar XAMPP. Por defecto, suele ser algo como C:\xampp. Puedes dejarlo así o elegir otra ubicación si lo prefieres.

-Configuración de Puertos:
XAMPP utiliza ciertos puertos para los servicios como Apache y MySQL. Puedes mantener los valores predeterminados, pero si esos puertos ya están en uso en tu sistema, es posible que debas cambiarlos.

-Completa la Instalación:
Luego de configurar los componentes y la carpeta de instalación, simplemente sigue las instrucciones en pantalla para completar la instalación. Puedes recibir mensajes de advertencia del firewall de Windows; asegúrate de permitir el acceso para que los servicios de XAMPP funcionen correctamente.

-Inicia XAMPP Control Panel:
Una vez que la instalación esté completa, abre el XAMPP Control Panel. Puedes hacerlo desde el menú Inicio o buscándolo en tu computadora. Este panel te permitirá iniciar y detener los servicios de Apache, MySQL y otros componentes.

-Inicia los Servicios:
En el XAMPP Control Panel, verás una lista de servicios como Apache, MySQL, etc. Haz clic en "Start" o "Iniciar" junto a los servicios que deseas activar.

-Prueba tu Instalación:
Abre tu navegador web y accede a http://localhost o http://127.0.0.1. Si ves la página de inicio de XAMPP, ¡tu instalación fue exitosa!


## Proceso de clonacion del repositorio

-Obten la url del repositorio `https://github.com/Vega3/gestion-de-la-configuracion.git`

-Abre la terminal (o Git Bash en Windows)

-Navega a la carpeta de destino: Puedes hacerlo usando el comando cd para navegar a la ubicacion donde 
deseas clonar el repositorio.  `cd ~/Documentos   # Cambia esta ruta a la ubicación deseada`

-Clona el repositorio: En la terminal, utiliza el comando `git clone` seguido de la url que copiaste anteriormente. `git clone https://github.com/Vega3/gestion-de-la-configuracion.git`

