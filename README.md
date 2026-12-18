# Proyecto Final · Sistemas Operativos 750001C

**Grupo 06** · Universidad del Valle sede Yumbo · Semestre 2026-2

Este es el repositorio oficial del proyecto final. Aquí se documenta el proceso de montaje de dos máquinas virtuales con Linux, la publicación de una imagen de Docker Hub, el despliegue de Kubernetes y el sitio web con las evidencias.

## Objetivo

Montar dos máquinas virtuales con Linux en VirtualBox, configurarlas, publicar en Docker Hub una imagen propia, desplegarla en Kubernetes y contar lo que hicimos en el sitio web.

## Integrantes y lo que hizo cada uno

| Integrante | Parte del proyecto | 
| :-- | :-- |
| **Katherin** | Coordinación, repositorio y sitio web |
| **Daniel** | Máquinas virtuales y red |
| **Dylan** | Scripts, procesos y servicios |
| **Samuel** | Docker y Kubernetes |

## Distribuciones del grupo

| VM gráfica | VM de consola | Imagen base del | Dockerfile |
| :-- | :-- | :-- |
| openSUSE Leap | Debian | AlmaLinux |

La versión elegida y su verificación están en la [ficha de versión](plan/ficha-version.md). El reparto del trabajo está en el [plan de trabajo](plan/plan-de-trabajo.md).

## Páginas del proyecto

- [Sprint 0 - Arranque, paso a paso](sprint-0.md)
- [Sprint 1 - Montaje](sprint-1.md)
- [Sprint 2 - Servicios](sprint-2.md)
- Sprint 3 - Cierre (se agrega cuando se entregue)

## Cuadro comparativo del instalador

| Característica | openSUSE Leap (VM Gráfica) | Debian (VM Consola) | AlmaLinux (Imagen Docker) |
| :-- | :-- | :-- | :-- |
| **Instalador** | YaST (Interfaz gráfica) | Debian Installer (Texto/Gráfico) | Anaconda (Texto) |
| **Herramienta de particionado** | YaST Partitioner / cfdisk | cfdisk / fdisk | parted / fdisk |
| **Comando para instalar paquetes** | `sudo zypper install [paquete]` | `sudo apt install [paquete]` | `sudo dnf install [paquete]` |
| **Comando para actualizar el sistema** | `sudo zypper update` | `sudo apt update && sudo apt upgrade` | `sudo dnf update` |
| **Firewall** | `firewalld` | `ufw` (Uncomplicated Firewall) | `firewalld` |
| **Grupo de administradores** | `wheel` | `sudo` | `wheel` | 
| **Comando para iniciar un servicio** | `sudo systemctl start [servicio]` | `sudo systemctl start [servicio]` | `sudo systemctl start [servicio]` |
| **Comando para detener un servicio** | `sudo systemctl stop [servicio]` | `sudo systemctl stop [servicio]` | `sudo systemctl stop [servicio]` |

## Conclusiones

**Katherin:** Aprendí a gestionar un repositorio de GitHub y a coordinar el equipo para cumplir con los tiempos de entrega. Mi mayor dificultad fue organizar la documentación y asegurarme de que cada compañero subiera sus capturas con el formato correcto; lo solucioné creando una estructura clara en el repositorio y recordándoles las fechas de entrega. Haría distinto: empezar a organizar el repositorio y a asignar las tareas desde la primera semana, para no acumular tanto trabajo al final del semestre.

**Daniel:** Aprendí a instalar y particionar manualmente máquinas virtuales en Linux (openSUSE y Debian), configurar redes NAT y solo-anfitrión con IP estática, administrar por SSH y asegurar puertos con el firewall UFW. Mi mayor dificultad fue evitar que el servidor de prueba en el puerto 8080 quedara ocupado al cerrar la sesión SSH y restaurar por error una instantánea antigua; lo solucioné liberando el puerto con `pkill`, usando pestañas separadas y verificando el estado y los recursos de cada VM. Haría distinto: crear una instantánea nueva al cerrar cada sprint para tener respaldos actualizados antes de seguir haciendo pruebas.

**Dylan:** Aprendí a conectar las máquinas virtuales por SSH con llaves para administrar nuestra consola `g06-consola` de forma remota, a gestionar usuarios, grupos y permisos en nuestra carpeta `proyecto` restringiendo accesos sin privilegios, y a automatizar tareas con scripts en Bash. Además de monitorear procesos y estados (R, S, T y Z). 
Una dificultad fue comprender cómo sudo bloquea la ejecución en pruebas no interactivas antes de evaluar el comando interno, lo cual solucioné verificando primero los privilegios con `sudo -l -U` y documentando la causa real. 
Si volviera a hacer el proyecto, ejecutaría date en cada captura desde el inicio y mantendría una lista exacta de los comandos por punto para evitar correcciones de último momento.

## Uso de inteligencia artificial

En este proyecto utilizamos herramientas de IA (como DeepSeek) únicamente como apoyo para:
1. Entender mensajes de error específicos (por ejemplo, al configurar el firewall o al instalar Docker).
2. Diagnosticar y resolver fallos inesperados en las máquinas virtuales (como cuando `g06-grafica` no iniciaba, se quedaba en pantalla negra con avisos del kernel o presentaba comportamientos inusuales).
3. Revisar la ortografía y redacción de este README y de las páginas del sitio.

**Declaración:** Todas las evidencias (capturas, videos, ejecuciones en vivo) y las explicaciones técnicas fueron producidas por nosotros. La IA no se usó para generar imágenes, videos, voces ni para redactar las explicaciones de los sprints. 

## Repositorio

https://github.com/Katherin-Gil/so-proyecto-final-g06

  
