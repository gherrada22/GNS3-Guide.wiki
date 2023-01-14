<p align="center">
  <img src="https://user-images.githubusercontent.com/104341274/211248683-9e2e62cf-cd80-4137-9861-f97980405faa.png" alt="Icono de GNS3">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/104341274/210186277-0d434bb0-80c0-43a9-b6b0-2e42e18c31a9.png" width="400" />
</p>

# <img src="https://github.githubassets.com/images/icons/emoji/octocat.png" height="30" width="25" align="absmiddle"> GUÍA DE GNS3 <img src="https://github.githubassets.com/images/icons/emoji/octocat.png" height="30" width="25" align="absmiddle">


Este es un repositorio de guías para instalar GNS3 en diferentes sistemas operativos, así como para configurar dispositivos y topologías. 

Puede ser útil para principiantes, autodidactas o expertos en el mundo de las redes y la virtualización.

## 💡 ¿Qué es GNS3?

- GNS3 es un software utilizado por cientos de miles de ingenieros de redes de todo el mundo para emular, configurar, probar y solucionar problemas de redes virtuales y reales. Permite ejecutar desde una pequeña topología formada por unos pocos dispositivos en tu portátil, hasta aquellos que tienen muchos dispositivos alojados en múltiples servidores o incluso alojados en la nube.

- GNS3 se desarrolla y soporta activamente, y cuenta con una creciente comunidad de más de 800.000 miembros. Al unirte a la comunidad te unirás a otros estudiantes, ingenieros de redes, arquitectos y profesionales que lo han descargado más de 10 millones de veces hasta la fecha. Se utiliza en empresas de todo el mundo, incluidas las incluidas en la lista Fortune 500.

- GNS3 puede ayudarle a prepararse para exámenes de certificación como Cisco CCNA, pero también le ayudará a probar y verificar implementaciones del mundo real. Jeremy Grossman, el desarrollador original de GNS3, creó el software para ayudarle a estudiar para sus certificaciones CCNP. Gracias a ese trabajo original, hoy se puede utilizar para ayudarle a hacer lo mismo sin tener que pagar por equipos caros.

- GNS3 ha permitido a los ingenieros de redes virtualizar dispositivos de hardware reales durante más de 10 años. Originalmente sólo emulaba dispositivos Cisco usando un software llamado Dynamips, GNS3 ahora ha evolucionado para soportar muchos dispositivos de múltiples proveedores de redes, incluyendo switches virtuales Cisco, Cisco ASA, Brocade vRouters, switches Cumulus Linux, instancias Docker, HPE VSR, múltiples dispositivos Linux y muchos otros. Puede encontrar una lista de dispositivos compatibles con GN3 en el siguiente enlace: [Click](https://gns3.com/marketplace/appliances).

- GNS3 no sólo es compatible con dispositivos Cisco. A menudo se habla de Cisco porque es lo que a la mayoría de los ingenieros de redes les interesa conocer. Sin embargo, muchos otros vendedores comerciales y de código abierto soportan GNS3 hoy en día. Ahora puede probar la interoperabilidad entre muchos proveedores e incluso probar configuraciones esotéricas utilizando tecnologías de red con SDN, NFV, Linux y Docker.

## ⚙ ¿Cuál es su arquitectura?

GNS3 consta de dos componentes de software:

- GNS3 Software Todo-en-Uno (GUI)
- GNS3 Servidor/Máquina Virtual

## ✅ Software GNS3 todo en uno

Esta es la interfaz gráfica de usuario (GUI) de GNS3 y la parte de software necesaria para su funcionamiento. Este paquete instala el software todo-en-uno en su PC local (Windows, MAC, Linux), para que pueda crear sus topologías utilizando el software incluido. Esto es lo que se suele ver en capturas de pantalla como la siguiente:

<p align="center">
  <img src="https://www.telectronika.com/wp-content/uploads/2018/04/Topologia-tipica-GNS3-696x378.png" width="400" />

## Máquina virtual GNS3

Al crear topologías en GNS3 está utilizando la interfaz gráfica de usuario (GUI), los dispositivos creados deben ser alojados y ejecutados por una máquina virtual o servidor. Usted tiene algunas opciones:

### 🟤 Servidor GNS3 local.

Se ejecuta localmente en el mismo PC donde instaló el software GNS3 todo en uno. If, for example, you are using a Windows PC, both the GUI and the local server are running as Windows processes. Additional processes like Dynamips will also run on your PC.

### 🟣 GNS3 Virtual Machine

Si decide utilizar la máquina virtual GNS3 (recomendado), puede ejecutar la máquina virtual localmente en su PC utilizando software de virtualización como <a href="https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html" target="_blank">VMware Workstation</a> o <a href="https://www.virtualbox.org/wiki/Downloads" target="_blank">Virtualbox</a>; o puede ejecutar la máquina virtual GNS3 remotamente en un servidor utilizando VMware ESXi o incluso en la nube.

### 🟢 Emulación y simulación en GNS3

GNS3 admite dispositivos simulados y emulados.

## 🟡 Emulación

GNS3 imita o emula el hardware de un dispositivo y ejecuta imágenes reales en el dispositivo virtual. Por ejemplo, puede copiar el Cisco IOS de un router Cisco real y físico y ejecutarlo en un router Cisco virtual emulado en GNS3.

## 🔴 Simulación

GNS3 simula las funciones y la funcionalidad de un dispositivo como un switch. No ejecuta sistemas operativos reales, como Cisco IOS, sino un dispositivo simulado desarrollado por GNS3, como el switch de capa 2 GNS3.

### 🟣 Consideraciones entre simulación y emulación en GNS3

Las líneas entre simulación y emulación se están difuminando un poco en estos días. Ahora puede ejecutar imágenes Cisco VIRL que son imágenes de imágenes reales de Cisco OS que se ejecutan en hardware virtual estandarizado. GNS3 emula el hardware que las imágenes VIRL necesitan para funcionar.

No te preocupes demasiado por la diferencia entre simulación y emulación, excepto por los siguientes puntos:

- Dynamips es una tecnología más antigua que emula el hardware de Cisco. Utiliza imágenes reales de Cisco IOS. Es buena para topologías básicas tipo CCNA, pero tiene una serie de limitaciones, como que sólo soporta versiones antiguas de Cisco IOS (12.X) que tampoco son soportadas o actualizadas activamente por Cisco.

- Las imágenes de Cisco recomendadas son las imágenes VIRL de Cisco (IOSv, IOSvL2, IOS-XRv, ASAv). Estas imágenes son compatibles y Cisco las actualiza de forma activa. Las imágenes son compatibles con las versiones actuales de Cisco IOS (15.X) y proporcionan la mejor experiencia de usuario y escala.


## 📦 Requisitos mínimos, recomendados y óptimos

GNS3 es una plataforma que permite simular topologías de red con imágenes de proveedores como Cisco y Juniper, entre otros. Los requisitos para instalar el software se muestran a continuación.  

| Requisitos mínimos | Requisitos recomendados | Requisitos óptimos |
| :--- | :--- | :--- |
| 2 GB RAM | 4 GB RAM | 8 GB RAM |
| 2 CPU Cores | 4 CPU Cores | 8 CPU Cores |
| 10 GB Espacio libre en disco | 20 GB Espacio libre en disco | 40 GB Espacio libre en disco |
| 1 Gbps Red | 1 Gbps Red | 1 Gbps Red |

```
Nota: Se requieren extensiones de virtualización. Es posible que tengas que activarlas a través de la BIOS de tu ordenador.
```

## 📌 Instalación de GNS3 en sistemas operativos 

Vaya a la siguiente ruta para aprender a instalar GNS3 en el sistema operativo de su elección: <a href="https://github.com/gherrada22/GNS3-Guide/tree/main/Installation%20of%20GNS3%20on%20Operating%20Systems" target="_blank">Aquí</a>.

## 📌 Configuración de imágenes y dispositivos

Vaya a la siguiente ruta paso a paso para configurar las imágenes y dispositivos GNS3: <a href="https://github.com/gherrada22/GNS3-Guide/tree/main/Image%20and%20Device%20Configuration" target="_blank">Aquí</a>.

## ❤ Cómo apoyar

- Dando una estrella al repositorio: Si te gusta el proyecto, por favor, dale una estrella para ayudar a aumentar su visibilidad.

- Contribuir al proyecto: Si quieres contribuir al proyecto, puedes hacerlo de las siguientes maneras:
  - Informando de fallos o errores.
  - Sugiriendo nuevas funciones.
  - Traduciendo la documentación a otros idiomas.
  - Mejorando la documentación.

- Compartir el proyecto: Si conoces a alguien que pueda estar interesado en el proyecto, compártelo con él.


## 🔰 NOTA

`Esta guía se irá actualizando continuamente (desde el nivel básico hasta el experto). ¡Saludos! :)`

&nbsp;

<p align="center">
  <img src="https://user-images.githubusercontent.com/104341274/210186277-0d434bb0-80c0-43a9-b6b0-2e42e18c31a9.png" width="400" />
</p>
</p>
<p align="center">Copyright &copy; 2023-present <a href="https://github.com/gherrada22" target="_blank">George Herrada Farfán</a>












