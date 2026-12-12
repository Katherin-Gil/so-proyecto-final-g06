# Sprint 2 · Servicios

> Página del Sprint 2 del grupo 06. Aquí documentamos lo que hicimos, los comandos usados y las capturas. [Volver al inicio](./)

- **Qué se pide en este sprint (8 puntos):** Usuarios y grupos, sudo y permisos, Firewall, Llave SSH y actualización, Script gráfico, Script de consola, Procesos y Docker Engine.
- **Qué se entrega en el campus:** el enlace de este sitio.
- **Qué más:** el video de 4 minutos (al final de esta página), 2 commits por integrante y el archivo `codigo_sprint2.txt` en el home del usuario principal de la VM de consola. Todo se hace en la VM de consola, salvo lo que diga la guía.

## 1. Usuarios y grupo
Creamos el grupo proyecto, los usuarios del equipo (dylan, daniel, samuel, katherin) dentro de dicho grupo y el usuario externo fuera de él, asignando contraseñas y verificando su identidad, grupos y estado de cuenta. Además, creamos la carpeta /srv/proyecto con acceso solo para root y el grupo proyecto.

Comandos: `sudo groupadd proyecto`, `sudo useradd -m -s /bin/bash -g proyecto [usuario]`, `sudo useradd -m -s /bin/bash externo`, `sudo passwd [usuario]`, `sudo passwd -S [usuario]`, `sudo usermod -g proyecto daniel`, `for u in dylan daniel samuel katherin externo; do id $u; done`, `getent group proyecto`, `id [usuario]`, `sudo mkdir -p /srv/proyecto`, `sudo chown root:proyecto /srv/proyecto`, `sudo chmod 770 /srv/proyecto`, `ls -ld /srv/proyecto/`, `su - dylan -c "touch /srv/proyecto/prueba.txt && ls -l /srv/proyecto/"`, `su - externo -c "ls /srv/proyecto/"`

### Creación del grupo y los usuarios
![Captura 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%201%20Sprint2.jpeg)

* Se ejecuta el comando `sudo groupadd proyecto`-

![Captura sudo groupadd proyecto](img/Dylan-Caps-SO-Sprint2_Comandos/sudo%20groupadd%20proyecto.png)

* Se ejecuta el comando `sudo useradd -m -s /bin/bash -g proyecto [usuario]`. Para Dylan, Katherin y Samuel
* El usuario externo se crea sin el grupo `proyecto`, con el comando `sudo useradd -m -s /bin/bash externo`.
* `sudo passwd -S [usuario]`. Muestra el estado de la cuenta (si tiene contraseña asignada).

![Captura Creacion usuarios](img/Dylan-Caps-SO-Sprint2_Comandos/Creacion%20usuarios.png)

El usuario `daniel` ya existía debido a que él fue el creador de la máquina virtual.

En esta parte se puede evidenciar la creación del grupo "proyecto" y la creación de los usuarios con la fecha (comando `date`).
Gracias al comando `ssh daniel@192.168.56.102` se puede ingresar desde la VM gráfica a la consola. Esto debido a que al configurar la llave SSH se puede ingresar directo.

![Captura Creacion usuarios](img/Dylan-Caps-SO-Sprint2_Comandos/Img%20Comprobacion+Fecha%20usuarios%20y%20grupo.jpeg)

* Se ejecuta el comando  `sudo passwd dylan` y `sudo passwd externo`. Esto debido a que solo se necesitaba iniciar sesión o cambiar de usuario con un miembro del grupo y un usuario externo para hacer las pruebas de accesos permitidos y denegados.
  
![Captura siguiente comando](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%20siguiente%20comando)

Por otra parte se ejecutó `sudo usermod -g proyecto daniel` para cambiar su grupo principal (GID) a proyecto (1001).

Para comprobar que todo este bien ejecutamos `for u in dylan daniel samuel katherin externo; do id $u; done` lo cual nos permite ver los usuarios que hemos creado y al gid que pertenecen. Como se puede apreciar los usuarios dylan, daniel, samuel y katherin pertenecen al gid=1001(proyecto) mientras que el usuario externo pertenece a su propio gid=1004(externo).

### Captura creacion carpeta compartida y comprobación de acceso permitido y denegado

![Captura 2 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%202%20Sprint%202.png)

* En esta captura se puede evidenciar la creación de la carpeta compartida con el comando `sudo mkdir -p /srv/proyecto`
* Posteriormente se ejecuta el comando `sudo chown root:proyecto /srv/proyecto` con la intención de asignar a root como propietario y al grupo proyecto como grupo dueño de la carpeta.
* Luego ejecutamos `sudo chmod 770 /srv/proyecto` para configurar permisos de lectura, escritura y ejecución (rwx) únicamente para el propietario (root) y para el grupo (proyecto), bloqueando por completo (---) a cualquier otro usuario.
* `id [usuario]` lo ejecutamos para comprobar que el usuario, en este caso `dylan`, pertenezca al gid `1001` y esté en el grupo principal `proyecto`
* `getent group proyecto` lo ejecutamos para verificar que el grupo proyecto exista y tenga el gid 1001 haciendo la comparativa con el usuario y confirmando que este pertenece al mismo grupo y al mismo gid
* `ls -ld /srv/proyecto/`. Muestra los permisos y propietarios aplicados (drwxrwx--- 2 root proyecto).
* `su - dylan -c "touch /srv/proyecto/prueba.txt && ls -l /srv/proyecto/"`. Se inicia sesión temporalmente con el usuario `dylan`, el cual crea el archivo `prueba.txt` dentro de /srv/proyecto y lista el contenido, demostrando que un miembro del grupo tiene acceso de lectura y escritura.
* `su - externo -c "ls /srv/proyecto/"`. Intenta listar el contenido del directorio usando el usuario `externo` (que no pertenece al grupo proyecto), demostrando que el sistema responde con `Permiso denegado`.

## 2. sudo y permisos
Otorgamos privilegios administrativos en Debian (`sudo`) a `dylan`, verificamos que `externo` no tenga `sudo` y probamos `chmod` y `chown` sobre `/srv/proyecto/config.txt`.

Comandos: `sudo usermod -aG sudo dylan`, `sudo -l -U dylan`, `sudo -l -U externo`, `sudo touch /srv/proyecto/config.txt`, `sudo chmod 640 /srv/proyecto/config.txt`, `sudo chown dylan:proyecto /srv/proyecto/config.txt`, `ls -l /srv/proyecto/config.txt`, `su - externo -c "sudo ls /root"`

### sudo permitido, sudo negado, chmod y chown
  
![Captura 2 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Punto%202%20Sprint%202.png)

* `sudo usermod -aG sudo dylan`. Agrega al usuario `dylan` como miembro del grupo sudo (grupo secundario) para otorgarle privilegios administrativos.
* `sudo -l -U dylan`. Lista los permisos de sudo del usuario `dylan`, confirmando (ALL : ALL) ALL.
* `sudo -l -U externo`. Verifica los permisos de sudo del usuario `externo`, mostrando User externo is not allowed to run sudo on g06-consola.
* `sudo touch /srv/proyecto/config.txt` Crea el archivo de prueba config.txt dentro de /srv/proyecto/.
* `sudo chmod 640 /srv/proyecto/config.txt`. Establece permisos 640 (-rw-r-----: lectura y escritura para el dueño, solo lectura para el grupo y sin acceso para otros).
* `sudo chown dylan:proyecto /srv/proyecto/config.txt`. Cambia el propietario del archivo a dylan y el grupo a proyecto.
* `ls -l /srv/proyecto/config.txt`. Verifica en la consola que el archivo quedó con -rw-r----- 1 dylan proyecto, confirmando que `dylan` ahora es el propietario con permisos de lectura y escritura (`rw-`), el grupo `proyecto` tiene solo lectura (`r--`), y los demás usuarios no tienen acceso (`---`).
* `su - externo -c "sudo ls /root"`. Intenta ejecutar un comando privilegiado como externo, pero sudo detiene la ejecución al no tener un terminal interactivo para leer la contraseña (a terminal is required to read the password).

## 3. Firewall
Activamos el firewall (`ufw`) en `g06-consola` permitiendo SSH y bloqueando las demás conexiones entrantes. Levantamos un servidor en el puerto `8080` y probamos desde `g06-grafica` con `curl` antes y después de abrir el puerto.

Comandos: `sudo ufw default deny incoming`, `sudo ufw default allow outgoing`, `sudo ufw allow ssh`, `sudo ufw --force enable`, `sudo ufw status verbose`, `python3 -m http.server 8080 &`, `ss -tuln | grep 8080`, `curl -I --connect-timeout 5 http://192.168.56.102:8080`, `sudo ufw allow 8080/tcp`, `sudo ufw status numbered`, `curl -I http://192.168.56.102:8080`.

### Firewall activo solo con SSH
![Estado inicial de ufw](img/03.1-firewall-estado-inicial.png)

* **Prueba con `curl` desde `g06-grafica` con el puerto 8080 cerrado (falla por timeout):**
  
![Curl fallido en puerto 8080](img/03.2-firewall-curl-falla.png)

* **Apertura del puerto `8080/tcp` en `g06-consola`:**
  
![Puerto 8080 habilitado en ufw](img/03.3-firewall-puerto-8080-abierto.png)

* **Prueba con `curl` desde `g06-grafica` tras abrir el puerto 8080 (`200 OK`):**
  
![Curl exitoso en puerto 8080](img/03.4-firewall-curl-responde.png)

## 4. Llave SSH y actualización
Generamos el par de llaves en la VM gráfica, copiamos la pública a la consola y entramos sin contraseña. Actualizamos el sistema.

Comandos: `ip -4 addr show`, `ssh-keygen -t ed25519`, `ssh-copy-id [usuario]@[IP-consola]`, `ssh [usuario]@[IP-consola]`, `sudo apt update && sudo apt upgrade -y`.

### Primero, obtenemos la IP de la consola
Para saber la ip de la consola ejecutamos `ip -4 addr show` directamente en la terminal de la consola de Debian (g06-consola)

![SSH 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Consola%20ip.png)

### Luego, generamos y copiamos la llave
  
![SSH 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/SSH%20Imagen%201.jpeg)

* Ejecutamos `ssh-keygen -t ed25519` para generar un par de llaves criptográficas (privada y pública) usando el algoritmo Ed25519 en g06-grafica para autenticarnos sin depender de escribir la contraseña cada vez.
* Ejecutamos `ssh-copy-id [usuario]@[IP-consola]`, el cual copia la llave pública (id_ed25519.pub) desde g06-grafica hacia el archivo de llaves autorizadas del usuario daniel en g06-consola (IP 192.168.56.102).
* Posteriormente ejecutamos `ssh daniel@192.168.56.102` para abrir una sesión remota en g06-consola como daniel usando la llave ya instalada, sin pedir contraseña.
* Por último ejecutamos `sudo apt update && sudo apt upgrade -y` ya dentro de g06-consola, esto permite refrescar la lista de paquetes disponibles en los repositorios (apt update) y luego instalar las actualizaciones disponibles (apt upgrade -y) respondiendo automáticamente que sí (-y) a las confirmaciones.

## 5. Script gráfico
Creamos y dimos permisos de ejecución a `~/mi_script.sh` en `g06-grafica` para validar `$HOME/Documentos` y contar sus archivos mediante función, `if` y `for`, y configuramos su lanzador `.desktop` con pausa final (r) para ejecutarlo desde el entorno gráfico.

Comandos: `nano ~/mi_script.sh`, `cat ~/mi_script.sh`, `chmod +x ~/mi_script.sh`, `ls -l ~/mi_script.sh`, `mkdir -p ~/.local/share/applications`, `nano ~/.local/share/applications/miscript.desktop`, `~/mi_script.sh`

![Imagen 1-5. Script gráfico](img/Dylan-Caps-SO-Sprint2_Comandos/5.Script%20gráfico%20img1.jpeg)

![Imagen 2-5. Script gráfico](img/Dylan-Caps-SO-Sprint2_Comandos/5.Script%20gráfico%20img2.jpeg)

* **Código implementado en `~/mi_script.sh`:**
```bash
#!/bin/bash
# Cuenta los archivos de la carpeta Documentos
DIR_OBJETIVO="$HOME/Documentos"
  
contar_archivos() {
  local total=0
  # Verifica que la carpeta exista
  if [ -d "$DIR_OBJETIVO" ]; then
    # Recorre cada elemento y cuenta solo los archivos
    for elemento in "$DIR_OBJETIVO"/*; do
      if [ -f "$elemento" ]; then
        total=$((total + 1))
      fi
    done
    echo "Directorio: $DIR_OBJETIVO"
    echo "Cantidad de archivos: $total"
  else
    echo "No existe el directorio: $DIR_OBJETIVO"
  fi
}
  
contar_archivos
read -p "Presiona Enter para salir..."
```

## 6. Script de consola
Creamos y dimos permisos de ejecución a `~/backup.sh` en `g06-consola` para respaldar en `.tar.gz` dentro de `~/respaldos` el directorio recibido por argumento, validando entradas y devolviendo códigos de salida distintos de cero ante error (`echo $?`).

Comandos: `ssh daniel@192.168.56.102`, `nano backup.sh`, `cat ~/backup.sh`,`chmod +x backup.sh`, `ls -l ~/backup.sh`,`./backup.sh /srv/proyecto`, `echo $?`, `./backup.sh` (caso que falla).

* **Código implementado en `~/backup.sh`:**

```bash
#!/bin/bash
# Script de respaldo para un directorio recibido como argumento
  
ORIGEN="$1"
DESTINO_DIR="$HOME/respaldos"
FECHA=$(date +%Y%m%d_%H%M%S)
  
# Validar que se haya pasado exactamente un argumento
if [ "$#" -ne 1 ]; then
  echo "Error: debes indicar el directorio a respaldar. Uso: $0 /srv/proyecto" >&2
  exit 1
fi
  
# Validar que el directorio origen exista
if [ ! -d "$ORIGEN" ]; then
  echo "Error: el directorio '$ORIGEN' no existe o no es un directorio." >&2
  exit 2
fi
  
# Crear carpeta destino si no existe y generar respaldo comprimido
mkdir -p "$DESTINO_DIR" || {
  echo "Error: no se pudo crear el directorio de respaldos '$DESTINO_DIR'." >&2
  exit 3
}
  
ARCHIVO_RESPALDO="$DESTINO_DIR/respaldo_proyecto_$FECHA.tar.gz"
  
if tar -czf "$ARCHIVO_RESPALDO" -C "$(dirname "$ORIGEN")" "$(basename "$ORIGEN")"; then
  echo "Respaldo completado con exito en: $ARCHIVO_RESPALDO"
  exit 0
else
  echo "Error: fallo al crear el archivo de respaldo." >&2
  exit 4
fi
```

![Imagen 1-6. Script consola](img/Dylan-Caps-SO-Sprint2_Comandos/6.Script%20de%20consola%20img1.jpeg)

* Con `ssh daniel@192.168.56.102` Se inicia sesión en la consola desde la VM gráfica para poder pegar el `codigo implementado en ~/backup.sh`.
* Con `nano ~/backup.sh` abrimos el editor de texto en la consola para crear y guardar el código del script backup.sh en el directorio personal del usuario.
* Con `chmod +x ~/backup.sh` Otorgamos permisos de ejecución (x) al archivo para que Linux permita correrlo directamente como un programa.
* Con `./backup.sh /srv/proyecto` (caso exitoso) el script crea el archivo `.tar.gz` dentro de `~/respaldos` y termina con código de salida 0, lo que indica que todo salió bien.
* Con `echo $?` se muestra el código de salida del último comando ejecutado (0 significa que terminó sin errores).
* Con `~/backup.sh` (sin argumentos): Provoca el caso que falla a propósito para verificar que el script valide la entrada, muestre el mensaje de error y termine con un código distinto de cero (1).

![Imagen 2-6. Script consola](img/Dylan-Caps-SO-Sprint2_Comandos/6.Script%20de%20consola%20img2.jpeg)

## 7. Procesos
Inspeccionamos procesos, prioridades y `/proc`, enviamos señales con `kill` y ejecutamos `~/zombi.py` en `g06-consola` para evidenciar los estados `R` (ejecución), `S` (suspensión/espera), `T` (detenido) y `Z` (zombi / `<defunct>`).

Comandos: `ssh daniel@192.168.56.102`, `nano ~/zombi.py`, `chmod +x ~/zombi.py`, `ps -eo pid,ppid,stat, comm | head -n 15`, `pgrep -l sshd`, `pstree -p | head -n 20`, `nice -n 10 sleep 120 &`, `cat /proc/1005/status | head -n 12`, `renice 5 -p 1005`, `kill 1025`, `python3 ~/zombi.py [modo] &`, `kill -STOP [PID]`, `ps -eo pid,ppid,stat,comm,args | grep -E "PID|[z]ombi.py|defunct"`

### Inspección inicial, búsqueda y árbol de procesos
Desde la VM gráfica iniciamos sesión por SSH en la consola para crear el script con `nano ~/zombi.py` y darle permisos de ejecución con `chmod +x ~/zombi.py`:

```python
#!/usr/bin/env python3
import os
import sys
import time

def estado_r(duracion=12):
    print(f"[R] PID {os.getpid()} en bucle activo por {duracion}s...")
    fin = time.time() + duracion
    x = 0
    while time.time() < fin:
        x = (x + 1) % 1000000

def estado_s(duracion=25):
    print(f"[S] PID {os.getpid()} durmiendo por {duracion}s...")
    time.sleep(duracion)

def estado_t(duracion=35):
    print(f"[T] PID {os.getpid()} listo. Deten con: kill -STOP {os.getpid()}")
    print(f"    Reanuda con: kill -CONT {os.getpid()}")
    time.sleep(duracion)

def estado_z(duracion=30):
    pid = os.fork()
    if pid == 0:
        os._exit(0)
    else:
        print(f"[Z] Padre PID {os.getpid()} -> Hijo zombi PID {pid} por {duracion}s")
        time.sleep(duracion)

if __name__ == "__main__":
    modo = sys.argv[1] if len(sys.argv) > 1 else "z"
    if modo == "r":
        estado_r()
    elif modo == "s":
        estado_s()
    elif modo == "t":
        estado_t()
    else:
        estado_z()
```

![Captura Procesos 1: ps, pgrep y pstree](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img1.jpeg)

* `ps -eo pid,ppid,stat,comm | head -n 15`. Lista los procesos con su PID, el PID del padre, su estado y su nombre.
* `pgrep -l sshd`. Busca los procesos relacionados con SSH y muestra su PID y nombre.
* `pstree -p | head -n 20`. Muestra los procesos en forma de árbol, con su PID.

### Prioridad, /proc y kill
![Captura Procesos 2: nice, proc, renice, kill y zombi.py](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img2.jpeg)

* `nice -n 10 sleep 120 &`. Ejecuta `sleep 120` en segundo plano con menor prioridad (niceness 10). Su PID fue 1005.
* `cat /proc/1005/status | head -n 12`. Muestra información del proceso, como su estado S (sleeping) y su padre (PPid 992).
* `renice 5 -p 1005`. Falla con "Permiso denegado", porque un usuario sin privilegios de root no puede bajar el valor nice para ganar prioridad.
* `kill 1025`. Termina un segundo proceso `sleep`; la consola lo confirma como "Terminado".
* `python3 ~/zombi.py [modo] &`. Inicia el script en segundo plano en modo `s`, `t`, `z` o `r`.

### Estados R, S, T y Z
![Captura Procesos 4: Estados R, S, T y Z](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img4.jpeg)

* `kill -STOP 1076` y `kill -STOP 1101`. Detienen los procesos sin terminarlos (estado T).
* `ps -eo pid,ppid,stat,comm,args | grep -E "PID|[z]ombi.py|defunct"`. Filtra los procesos del script. Se observa:
  *   **R** (ejecutándose): PID 1103.
  *   **S** (durmiendo): PID 1100, el padre del zombi.
  *   **T** (detenido): PID 1076 y 1101.
  *   **Z** (zombi): PID 1102, hijo del proceso 1100.

## 8. Docker Engine
Instalamos Docker Engine en `g06-consola` (Debian) siguiendo la guía oficial de Docker para Debian.

### Paso 1: Desinstalar paquetes en conflicto
![Captura Docker 1: Desinstalación de paquetes en confilcto](https://github.com/user-attachments/assets/4b3316fc-5489-4e29-8ff9-7f1eb49ccfab)

* `for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done`. Revisa y quita los paquetes que pueden chocar con la versión oficial de Docker.

### Paso 2: Configurar el repositorio oficial
![Captura Docker 2: Actualización de paquetes e instalación de ca-certificates y curl](https://github.com/user-attachments/assets/b2b8b435-a066-4aa9-878b-bbabae6dbed6)
![Captura Docker 3: Descarga de la llave GPG de Docker](https://github.com/user-attachments/assets/fdfe375b-ac11-4fc0-b87f-f612f5a35faa)
![Captura Docker 4: Creación del archivo del repositorio y actualización](https://github.com/user-attachments/assets/94d08dc8-30eb-4f35-85d8-b85e0e6e6924)

* `sudo apt update`. Actualiza la lista de paquetes disponibles.
* `sudo apt install ca-certificates curl`. Instala los certificados y la herramienta para descargar archivos. 
* Descarga de la llave GPG de Docker y creación del archivo del repositorio. Agrega la llave y el repositorio oficial de Docker para instalar la versión actual.
* `sudo apt update`. Vuelve a actualizar la lista para que incluya el repositorio de Docker.

### Paso 3: Instalar Docker Engine
![Captura Docker 5: Instalación de Docker Engine](https://github.com/user-attachments/assets/6f1f59ec-4ba0-4ec7-bbe0-cddba0ffa86c)

* `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`. Instala Docker y sus componentes desde el repositorio oficial.

### Paso 4: Usar Docker sin sudo
![Captura Docker 6: Docker sin sudo](https://github.com/user-attachments/assets/0a9c03ae-0327-49e8-a621-8fb9f83addfe)

* `sudo usermod -aG docker $USER`. Agrega nuestro usuario al grupo `docker`.
* Cerrar sesión y volver a entrar. Es necesario para que el cambio de grupo se aplique.
* `groups && docker ps && date`. Muestra los grupos de usuario, comprueba que `docker ps` funciona sin `sudo` y muestra la fecha.

### Paso 5: Habilitar el servicio
![Captura Docker 7: Habilitación y estado del servicio docker](https://github.com/user-attachments/assets/257a1f6e-9666-4e64-ab3c-c749fb0df2bf)

* `sudo systemctl enable --now docker`. Con `enable` Docker arranca junto con el sistema y con `--now` se inicia de inmediato.
* `systemctl status docker`. Muestra el estado del servicio.

### Paso 6: Verificar la instalación
![Captura Docker 8: docker version y docker run hello-world](https://github.com/user-attachments/assets/7ba678d1-47f6-415c-ac8d-3f9ff4bec33d)

* `docker version`. Muestra las versiones del cliente y del servidor de Docker.
* `docker run hello-world`. Descarga la imagen, crea un contenedor y muestra el mensaje de bienvenida, lo que confirma que la instalación funciona.

### Paso 7: Ver dónde Docker guarda los datos
![Captura Docker 9: Directorio de datos de Docker y espacio en /var/lib/docker](https://github.com/user-attachments/assets/e3607cb3-676b-41d0-95b7-9b7e1ae24e5f)

* `docker info | grep "Docker Root Dir"`. Muestra la carpeta donde Docker guarda sus datos.
* `df -h /var/lib/docker`. Muestra el tamaño y el espacio usado de la partición donde está esa carpeta.

Docker guarda sus datos en `/var/lib/docker`, que está en la partición `/var`. Se hizo de 12 GB para que quepan las imágenes.

### Paso 8: Por qué el grupo `docker` equivale a ser administrador
* El servicio de Docker corre como root y el grupo `docker` da acceso a su socket.
* Un miembro puede crear un contenedor que monte todo el disco del anfitrión y modificar cualquier archivo como root.
* Por eso lo usamos para la práctica, pero no es una medida de seguridad.

## Código del sprint
El docente publicó el código del grupo 06 en el campus: `YD06-KT8T`. Lo guardamos en el home del usuario principal de las dos VMs.

Comandos: `echo "YD06-KT8T" > ~/codigo_sprint2.txt`, `cat ~/codigo_sprint2.txt`, `date`.

![Codigo sprint 2 grafica](img/codigo-grafica-sprint02.png)
![Codigo sprint 2 consola](img/codigo-consola-sprint02.png)


## Video del sprint 
A continuación, presentamos el video de nuestro Sprint 2, donde cada integrante explica la parte que desarrolló:

[Enlace del video de YouTube aquí](https://youtu.be/NbyRv84IboY)

## Lo que hizo cada integrante en este sprint

| Integrante | Qué hizo | Commits |
| :--- | :--- | :--- |
| Katherin | Creó las páginas del sitio, la plantilla y corrigió el formato | 6 |
| Daniel | Configuró el firewall UFW en Debian, probó la conexión del puerto 8080 con curl desde openSUSE, subió las imágenes respectivas para la evidencia del apartado "Código del sprint" y modificó el apartado de que "hizo cada integrante"| 4 |
| Dylan | Ejecutó los comandos en la máquina virtual de Debian para la creación de usuarios, otorgación de permisos y posteriormente la revisión de los mismos. Subió capturas al repositorio y armó los puntos 1, 2, 4, 6 y 7 del Sprint 2 | 20 |
| Samuel | Instalación de Docker Engine, capturas de imagen, pruebas con YAML | 15 |


