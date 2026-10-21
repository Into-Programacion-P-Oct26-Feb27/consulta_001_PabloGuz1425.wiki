### Nombre: Pablo A. Guzñay E.

## Pregunta 1. ¿Qué es la virtualización en informática?
La virtualización es una tecnología que nos permite crear versiones virtuales (o simuladas) de recursos informáticos en lugar de usarlos de forma física directa. En palabras sencillas, es como tener "computadoras dentro de otra computadora".

Mediante un software especial llamado hipervisor (como VirtualBox o VMware), podemos dividir los componentes de una sola máquina física (como el procesador, la memoria RAM y el disco duro) para ejecutar varios sistemas operativos al mismo tiempo (por ejemplo, tener Windows y Linux corriendo juntos en la misma laptop). Esto sirve de mucho para aprovechar mejor la capacidad de los equipos y no gastar en tantos servidores físicos.

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/78e5c516-80c0-45a0-aecf-7285714dd4e0" />

## Pregunta 2. ¿Qué es Docker y para qué sirve?
Docker es una plataforma de código abierto que sirve para crear, desplegar y ejecutar aplicaciones utilizando una tecnología llamada contenedores.

Sirve principalmente para resolver el típico problema de los programadores cuando dicen: "En mi computadora sí funciona, pero en la tuya no". Con Docker, empaquetamos el código de nuestro programa junto con todo lo que necesita para funcionar (librerías, configuraciones, dependencias). De esta manera, garantizamos que la aplicación se ejecute exactamente igual en la computadora de un compañero, en el servidor de la universidad o en la nube.

<img width="597" height="335" alt="image" src="https://github.com/user-attachments/assets/2231e6d3-04dc-4da9-87ba-6fc7602b3b64" />

## Pregunta 3. ¿Qué es un contenedor en Docker?
Un contenedor es una unidad ligera y ejecutable que guarda dentro una aplicación y todos los archivos o recursos necesarios para que corra de forma independiente.

Para entenderlo mejor con una analogía: es como un contenedor de barco de carga. No importa lo que lleve dentro (ropa, comida, tecnología), el contenedor tiene un tamaño estándar y se puede mover fácilmente en cualquier barco o camión. En informática pasa lo mismo: el contenedor encierra el programa para que sea portátil, ligero y se ejecute rápido sin consumir tantos recursos como lo haría una máquina virtual tradicional.

## Pregunta 4. ¿En qué situaciones se utiliza Docker?
Docker se utiliza frecuentemente en el desarrollo de software moderno, especialmente en casos como:

* Trabajo en equipo de programación: Cuando varios estudiantes o desarrolladores trabajan en el mismo proyecto y necesitan tener exactamente las mismas herramientas instaladas sin sufrir errores de compatibilidad.

* Pruebas de software (QA): Para probar cómo funciona un programa en un entorno limpio sin ensuciar o alterar el sistema operativo principal de la máquina.

* Despliegue de páginas y aplicaciones en la nube: Para subir sistemas a servidores web (como AWS, Azure o Google Cloud) de forma rápida y automatizada.

* Arquitectura de Microservicios: Cuando una aplicación grande se divide en varias partes pequeñas e independientes (por ejemplo, un contenedor para la base de datos, otro para el login y otro para el diseño web).



## Referencias:
* Docker Inc. (s.f.). What is a Container?. Docker Documentation. Recuperado de https://www.docker.com/resources/what-container/

* IBM Cloud Education. (2020). Virtualization: A Complete Guide. IBM. Recuperado de https://www.ibm.com/topics/virtualization

* Red Hat. (2021). ¿Qué es Docker y cómo funciona?. Red Hat Customer Portal. Recuperado de https://www.redhat.com/es/topics/containers/what-is-docker

* Tanenbaum, A. S., & Bos, H. (2015). Sistemas Operativos Modernos (4.ª ed.). Pearson Educación.