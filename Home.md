# Proyecto Final
## Periodo: Agosto-Diciembre 2022
## Profesor: Emmanuel Torres Rios
## Materia: Multiprocesadores (TE-3061)
### Tecnológico de Monterrey, Campus Puebla
### Escuela de Ingeniería y Ciencias

# Introducción
Tras haber cursado la materia, es hora de aplicar lo aprendido y desarrollado durante el semestre. El objetivo del proyecto es usar un servicio de cómputo en la nube (a elección del estudiante) y montar alguna distribución de linux (a elección). En éste, se deberán desarrollar todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP  (actividades 1.3, 1.4, 1.5, 2.1 y 2.2) y ejecutarlas. Después, se compararán los resultados de su equipo, con respecto al servidor que tiene en operación.

# Desarrollo
## Servicio de cómputo en la nube 
Para dicho proyecto, se propuso utilizar como servicio a [Google Cloud](https://console.cloud.google.com/) gracias a su facilidad de movilidad de tipos de máquina. Para ello. el primer paso es crear o escoger una cuenta de Google en la cual decidas montar tu servidor de Linux.

![imagen](https://user-images.githubusercontent.com/81031790/203177551-8be8956a-8567-4324-b580-4acc0676623f.png)

En la imagen superior se deberá rellenar el país y aceptar las condiciones del servicio. Posteriormente, dar click en aceptar y continuar.

![imagen](https://user-images.githubusercontent.com/81031790/203178233-2dae039f-e802-4952-ad6a-e16ee3920200.png)

Seguido, se deberá dar click en la Prueba Gratis (dado el uso del proyecto).

![imagen](https://user-images.githubusercontent.com/81031790/203178612-f0eba1f8-281a-45f5-8a22-953617a8e0eb.png)

En esta pantalla, se debe rellenar, según sea el caso del usuario, aceptar las condiciones de servicio nuevamente, y dar click en Continuar.

![imagen](https://user-images.githubusercontent.com/81031790/203178867-3d9f2227-df61-4af3-947d-d18c73a865ad.png)

Por último, se llena la información de pago del servicio. Cabe recalcar que si se escogió una opción de prueba gratuita, no se realizará el cargo siempre y cuando no rebases al cantidad de 300USD en 90 días. Posterior a ese tiempo o cantidad de dinero, la prueba se agotará y para continuar usando el servicio, el usuario deberá escoger algún plan de pago para poder seguir usando el servicio. Al final de la pantalla, se deberá dar click en el botón de Iniciar Prueba Gratuita.

![imagen](https://user-images.githubusercontent.com/81031790/203179311-85d26c59-7563-44b8-9c18-739a1b1a671e.png)

El paso siguiente es la creación del servidor. Para ello, en la pantalla principal dar click en el botón Ir a Compute Engine.

![imagen](https://user-images.githubusercontent.com/81031790/203180162-44ba0e56-9e82-49fc-92a4-529a91f7c877.png)

Posteriormente, dar click en Habilitar, o el botón señalado en rojo.

![imagen](https://user-images.githubusercontent.com/81031790/203180281-dc3de623-0b13-4fdd-81ad-05f4b9d3a596.png)

Dar click en Crear Instancia

![imagen](https://user-images.githubusercontent.com/81031790/203180345-759e026c-fd92-4d9b-b647-3b3081634ab9.png)

En la pantalla presente, se creará la instancia. Para ello, decidí llamarle "multiprocesadores". Como siguiente paso, como recomendación, se deberá escoger una región no tan lejana según la ubicación actual del usuario, ya que mientras más lejana sea ésta, puede existir un delay en respuesta con respecto a la maquina virtual. Por ello, en este caso, se escogió Oregon como región. Para la configuración de la máquina se escogió una maquina de tipo "e2-medium", la cual cuenta con 2 CPU virtuales y 4GB de memoria RAM. Dar click en Habilitar el dispositivo de visualización para usar algunas herramientas de grabación y captura, de lo contrario puede permanecer deshabilitada.

![imagen](https://user-images.githubusercontent.com/81031790/203180933-3dec2d33-a23c-4670-846e-b30ed8fdd0a2.png)

Seguido, en disco de arranque, dar Click en Cambiar para buscar la imagen o distribución de linux a utilizar; así como cambiar el tamaño de almacenamiento según se necesite. Por mera comodidad por previo uso de ésta, se escogió Ubuntu en su version 18.04LTS como imagen y un tamaño de 20GB. El resto de configuraciones se puede dejar de manera predeterminada y continuar con la creación de la instancia de máquina virtual.
## Computadora a comparar.

![imagen](https://user-images.githubusercontent.com/81031790/203181355-3c2815da-e95a-4b06-9a5c-81d5e7265384.png)

La computadora utilizada durante el semestre para las actividades cuenta con un procesador de 64-bits AMD A8-7410 APU y memoria de 12GB en Windows 10. 
## Abrir instancia de la Máquina Virtual

![imagen](https://user-images.githubusercontent.com/81031790/203182109-3b059159-b405-4e16-ba39-d9d99f254073.png)

En la siguiente pantalla, primero se deberá Iniciar la instancia dando click en el botón señalado en la parte superior derecha. Seguido, dar click en el botón a lado de SSH y presionar la opción de Abrir en otra ventana del navegador. En caso de que no abra, seguramente hay que habilitar los pop-ups de la ventana y refrescar la pestaña.

## Desarrollo de actividades a realizar.
Puesto que el procedimiento es el mismo para todas las actividades a realizar, se explicará solo una vez el proceso.
Los comandos más importantes a utilizar son los siguientes:
* `mkdir`: Para crear carpetas
* `ls`: Para visualizar qué archivos contiene la ubicación actual en terminal
* `pwd`: Para visualizar la dirección actual en terminal
* `cd`: Para cambiarse de ubicación a otra carpeta
* `vi file.ext`: Para editar el archivo _file_ de tipo _.ext_

![imagen](https://user-images.githubusercontent.com/81031790/203183308-272bcb04-5657-46cd-aa4a-7bd1fa93434d.png)

Dicho esto, lo primero es crear una carpeta para la actividad a realizar, entrar al directorio creado, y crear y editar el archivo euler.c.

![imagen](https://user-images.githubusercontent.com/81031790/203183613-a018eeef-0572-4d86-a67d-6f27fa279b60.png)

Ya en el editor, se deberá teclear `esc`+`i` para poder escribir en el archivo. Por comodidad, se decidió copiar el contenido de los archivos originales en la computadora y pegar en la máquina virtual. Posteriormente, presionar `esc`+`:`+`w`+`q` para guardar y cerrar el archivo.
Posteriormente para compilar los archivos hay 3 maneras o factores a tomar en cuenta:
1. Si el archivo usa OpenMP, compilar como `gcc -fopenmp file.c`
2. Si el archivo usa Math.h, compilar como `gcc file.c -lm`
3. Si el archivo llega a tener loops muy largos que comprometan al sistema, el compilador se protegerá de algún buffer overflow. GCC se protege por medio de su herramienta _-fstack-protector_. En el caso de la actividad 2.2, éste protector se deberá deshabilitar, puesto que éste causa que se llegue a un `*** stack smashing detected ***` y el programa no será ejecutado. Para ello, el archivo deberá ser compilado como `gcc file.c -fno-stack-protector`
Con la combinación de todas las opciones un archivo podrá ser compilado como `gcc -fopenmp file.c -fno-stack-protector -lm`.
Finalmente, para correr el archivo compilado, se ejecuta `./a.out`
## Subida y descarga de archivos
![imagen](https://user-images.githubusercontent.com/81031790/203245565-dab6a822-aa85-4069-86d0-90ed7ab0d239.png)

Para subir y descargar archivos en la maquina virtual, Google Cloud cuenta con herramientas que facilitan ésto. Así como se indica en la imagen, en la esquina superior derecha podemos encontrar dos botones: Subir archivo y Descargar Archivo.
Para la subida de archivos el método es sencillo, solo se debera escoger el archivo a subir y la VM lo subirá en el directorio principal.

![imagen](https://user-images.githubusercontent.com/81031790/203246422-03fbf142-966b-401d-85d5-2e0f4124f362.png)

Para la descarga, se deberá señalar la dirección raíz de ubicación del archivo. Para ubicar qué dirección indicar en este espacio, se puede usar el comando `pwd`. Con esta dirección brindada, solo se debe señalar el nombre del archivo. Por ejemplo: `/home/roberto_lopezorea/act2-1/dafto.bmp`, la cual es la dirección del archivo generado en la actividad 2.1


# Resultados
Para visualizar los códigos y archivos generados, se podrá checar en las carpetas del repositorio
## Maquina virtual (Ubuntu 18.04LTS - 4GB RAM)
### Actividad 1.3
![imagen](https://user-images.githubusercontent.com/81031790/203189967-464f2f67-2e10-4adc-8d0b-f62fd2abfedf.png)
### Actividad 1.4
![imagen](https://user-images.githubusercontent.com/81031790/203190107-d95fd9c4-4f57-4d6a-90b9-faf21c27fa6f.png)
### Actividad 1.5
![imagen](https://user-images.githubusercontent.com/81031790/203190482-77a54ad7-096f-44ca-833a-6bf7df9f5dde.png)
![imagen](https://user-images.githubusercontent.com/81031790/203190700-9cdbaecd-c4a6-4b42-9a71-19f36a9e3a90.png)
![imagen](https://user-images.githubusercontent.com/81031790/203190853-37aae455-46bc-47cf-a720-794ad36a6f01.png)
### Actividad 2.1
![imagen](https://user-images.githubusercontent.com/81031790/203244989-22389fbd-3dd3-4484-b725-6306d0ca4701.png)
### Actividad 2.2
![imagen](https://user-images.githubusercontent.com/81031790/203244678-781b59a2-c75a-4902-bc04-ee681f8f796c.png)

## Computadora (Windows - 12GB RAM)
### Actividad 1.3
![imagen](https://user-images.githubusercontent.com/81031790/203249993-86102e8d-7dac-47b7-a4c0-8d888a66a2d3.png)
### Actividad 1.4
![imagen](https://user-images.githubusercontent.com/81031790/203250227-0597aacf-4f6c-49db-be5d-025c45278a65.png)
### Actividad 1.5
![imagen](https://user-images.githubusercontent.com/81031790/203250561-c5fcfc3a-feea-4fa2-ac88-51e334a71144.png)
![imagen](https://user-images.githubusercontent.com/81031790/203251047-23fcf719-c517-4983-b31b-9ea3b4cf7bd1.png)
![imagen](https://user-images.githubusercontent.com/81031790/203251382-75da7828-877f-42b9-821d-4acb79646fad.png)
### Actividad 2.1
![imagen](https://user-images.githubusercontent.com/81031790/203249305-42bce9e7-6e6e-459b-97d2-bb7e7e50a413.png)
### Actividad 2.2
![imagen](https://user-images.githubusercontent.com/81031790/203248562-9e4ebaec-517c-4fcd-a1a8-20f2f227c44d.png)

# Comparación de resultados y Conclusiones
## Actividad 1.3
* **VM**= _0.00084s_
* **Laptop**= _0.016s_
* `VM gana`
## Actividad 1.4
* **VM**= _0.002189s_
* **Laptop**= _0.005s_
* `VM gana`
## Actividad 1.5.1
* **VM**= _0.010686s_
* **Laptop**= _0.065s_
* `VM gana`
## Actividad 1.5.2
* **VM**= _0.002182s_
* **Laptop**= _0.011s_
* `VM gana`
## Actividad 1.5.3
* **VM**= _0.001603s_
* **Laptop**= _0.004s_
* `VM gana`
## Actividad 2.1
* **VM**= _0.526730s_
* **Laptop**= _8.724s_
* `VM gana`
## Actividad 2.2
* **VM**= _11min, 38s_
* **Laptop**= _29min, 53s_
* `VM gana`

Creo que los resultados son evidentes, una maquina virtual tiene mejor desempeño en cada uno de los rubros probados durante el semestre. Esto se puede deber gracias a que una maquina virtual no tiene tantos procesos en segundo plano que manipular comparado con una computadora real, asi como estar pendiente de cosas como periféricos u otros dispositivos que una computadora deberá estar al pendiente.

# Referencias
* https://askubuntu.com/questions/465877/how-to-move-one-file-to-a-folder-using-terminal
* https://stackoverflow.com/questions/61115393/stack-smashing-detected-unknown-terminated-aborted-core-dumped-erro
* https://stackoverflow.com/questions/34651046/deleting-multiple-files-in-linux