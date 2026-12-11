# Sprint 2 · Servicios

> Página del Sprint 2 del grupo 06. Aquí documentamos lo que hicimos, los comandos usados y las capturas. [Volver al inicio](./)

- **Qué se pide en este sprint (8 puntos):** Usuarios y grupos, sudo y permisos, Firewall, Llave SSH y actualización, Script gráfico, Script de consola, Procesos y Docker Engine.
- **Qué se entrega en el campus:** el enlace de este sitio.
- **Qué más:** el video de 4 minutos (al final de esta página), 2 commits por integrante y el archivo `codigo_sprint2.txt` en el home del usuario principal de la VM de consola. Todo se hace en la VM de consola, salvo lo que diga la guía.

## 1. Usuarios y grupo
Creamos un usuario por integrante, el grupo `proyecto` y la carpeta `/srv/proyecto` con permisos de lectura, escritura y ejecución solo para root y el grupo `proyecto`.

Comandos: `sudo groupadd proyecto`, `sudo useradd -m -s proyecto [usuario]`, `sudo mkdir /srv/proyecto`, `sudo chown root:proyecto /srv/proyecto`, `sudo chmod 770 /srv/proyecto`, `id [usuario]`, `getent group proyecto`, `ls -ld /srv/proyecto/`.

**Captura creación "proyecto" y creacion usuarios**

![Captura 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%201%20Sprint2.jpeg)

* Se ejecuta el comando `sudo groupadd proyecto`-

![Captura sudo groupadd proyecto](img/Dylan-Caps-SO-Sprint2_Comandos/sudo%20groupadd%20proyecto.png)

* Se ejecuta el comando `sudo useradd -m -s /bin/bash -g proyecto [usuario]`. Para Dylan, Katherin y Samuel
* El usuario externo se crea sin el grupo `proyecto`, con el comando `sudo useradd -m -s /bin/bash externo`.

![Captura Creacion usuarios](img/Dylan-Caps-SO-Sprint2_Comandos/Creacion%20usuarios.png)

El usuario `daniel` ya existía debido a que él fue el creador de la máquina virtual.

En esta parte se puede evidenciar la creación del grupo "proyecto" y la creación de los usuarios con la fecha (comando `date`).
Gracias al comando `ssh daniel@192.168.56.102` se puede ingresar desde la VM gráfica a la consola. Esto debido a que al configurar la llave SSH se puede ingresar directo.

![Captura Creacion usuarios](img/Dylan-Caps-SO-Sprint2_Comandos/Img%20Comprobacion+Fecha%20usuarios%20y%20grupo.jpeg)

* Se ejecuta el comando  `sudo passwd dylan` y `sudo passwd externo`. Esto debido a que solo se necesitaba iniciar sesión o cambiar de usuario con un miembro del grupo y un usuario externo para hacer las pruebas de accesos permitidos y denegados.
  
![Captura siguiente comando](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%20siguiente%20comando)

Por otra parte se ejecutó `sudo usermod -g proyecto daniel` para cambiar su grupo principal (GID) a proyecto (1001).

Para comprobar que todo este bien ejecutamos `for u in dylan daniel samuel katherin externo; do id $u; done` lo cual nos permite ver los usuarios que hemos creado y al gid que pertenecen. Como se puede apreciar los usuarios dylan, daniel, samuel y katherin pertenecen al gid=1001(proyecto) mientras que el usuario externo pertenece a su propio gid=1004(externo).

**Captura creacion carpeta compartida y comprobación de acceso permitido y denegado**

![Captura 2 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Captura%202%20Sprint%202.png)

* En esta captura se puede evidenciar la creacion de la carpeta compartida con el comando `sudo mkdir /srv/proyecto`

* Posteriormente se ejecuta el comando `sudo chown root:proyecto /srv/proyecto` con la intención de asignar a root como propietario y al grupo proyecto como grupo dueño de la carpeta.

* Luego ejecutamos `sudo chmod 770 /srv/proyecto` para configurar permisos de lectura, escritura y ejecución (rwx) únicamente para el propietario (root) y para el grupo (proyecto), bloqueando por completo (---) a cualquier otro usuario.

* `id [usuario]` lo ejecutamos para comprobar que el usuario, en este caso `dylan`, pertenezca al gid `1001` y esté en el grupo principal `proyecto`

* `getent group proyecto` lo ejecutamos para verificar que el grupo proyecto exista y tenga el gid 1001 haciendo la comparativa con el usuario y confirmando que este pertenece al mismo grupo y al mismo gid

* `ls -ld /srv/proyecto/`. Muestra los permisos y propietarios aplicados (drwxrwx--- 2 root proyecto).

* `su - dylan -c "touch /srv/proyecto/prueba.txt && ls -l /srv/proyecto/"`. Se inicia sesión temporalmente con el usuario `dylan`, el cual crea el archivo `prueba.txt` dentro de /srv/proyecto y lista el contenido, demostrando que un miembro del grupo tiene acceso de lectura y escritura.

* `su - externo -c "ls /srv/proyecto/"`. Intenta listar el contenido del directorio usando el usuario `externo` (que no pertenece al grupo proyecto), demostrando que el sistema responde con `Permiso denegado`.

## 2. sudo y permisos
Asignamos sudo a un usuario y se lo negamos a otro. Mostramos un ejemplo de `chmod` y `chown`. Indicamos que el grupo de administradores en Debian es `sudo`.

Comandos: `sudo usermod -aG sudo [usuario1]`, `sudo touch [grupo] [archivo]`, `sudo chmod 640 [archivo]`, `sudo chown [usuario2]:[grupo] [archivo]`, `ls -l [grupo] [archivo]`.

* **sudo permitido, sudo negado, chmod y chown:**
  
![Captura 2 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Punto%202%20Sprint%202.png)

* `sudo usermod -aG sudo [usuario1]`. Agrega al usuario `dylan` como miembro del grupo sudo (grupo secundario) para otorgarle privilegios administrativos.

* `sudo -l -U dylan`. Lista los permisos de sudo del usuario `dylan`, confirmando (ALL : ALL) ALL.

* `sudo -l -U externo`. Verifica los permisos de sudo del usuario `externo`, mostrando User externo is not allowed to run sudo on g06-consola.

* `sudo touch [grupo] [archivo].` Crea el archivo de prueba config.txt dentro de /srv/proyecto/.

* `sudo chmod 640 [archivo]`. Establece permisos 640 (-rw-r-----: lectura y escritura para el dueño, solo lectura para el grupo `proyecto`, y sin acceso para otros).

* `sudo chown [usuario2]:[grupo] [archivo]`. Cambia el propietario del archivo a dylan y el grupo a proyecto.

* `ls -l [grupo] [archivo]`. Verifica en la consola que el archivo quedó con -rw-r----- 1 dylan proyecto, confirmando que `dylan` ahora es el propietario con permisos de lectura y escritura (`rw-`), el grupo `proyecto` tiene solo lectura (`r--`), y los demás usuarios no tienen acceso (`---`).

* `su - externo -c "sudo ls /root"`. Intenta ejecutar un comando privilegiado como externo, pero sudo detiene la ejecución al no tener un terminal interactivo para leer la contraseña (a terminal is required to read the password).

## 3. Firewall
Activamos el firewall (`ufw`) en `g06-consola` permitiendo SSH y bloqueando las demás conexiones entrantes. Levantamos un servidor en el puerto `8080` y probamos desde `g06-grafica` con `curl` antes y después de abrir el puerto.

Comandos: `sudo ufw default deny incoming`, `sudo ufw default allow outgoing`, `sudo ufw allow ssh`, `sudo ufw --force enable`, `sudo ufw status verbose`, `python3 -m http.server 8080 &`, `ss -tuln | grep 8080`, `curl -I --connect-timeout 5 http://192.168.56.102:8080`, `sudo ufw allow 8080/tcp`, `sudo ufw status numbered`, `curl -I http://192.168.56.102:8080`.

* **Firewall activo solo con SSH  (`g06-consola`):**
  
![Estado inicial de ufw](img/03.1-firewall-estado-inicial.png)

* **Prueba con `curl` desde `g06-grafica` con el puerto 8080 cerrado (falla por timeout):**
  
![Curl fallido en puerto 8080](img/03.2-firewall-curl-falla.png)

* **Apertura del puerto `8080/tcp` en `g06-consola`:**
  
![Puerto 8080 habilitado en ufw](img/03.3-firewall-puerto-8080-abierto.png)

* **Prueba con `curl` desde `g06-grafica` tras abrir el puerto 8080 (`200 OK`):**
  
![Curl exitoso en puerto 8080](img/03.4-firewall-curl-responde.png)

## 4. Llave SSH y actualización
Generamos el par de llaves en la VM gráfica, copiamos la pública a la consola y entramos sin contraseña. Actualizamos el sistema.

Comandos: `ssh-keygen -t ed25519`, `ssh-copy-id [usuario]@[IP-consola]`, `ssh [usuario]@[IP-consola]` (sin contraseña), `sudo apt update && sudo apt upgrade -y`.

* **Primero, obtenemos la IP de la consola**
Para saber la ip de la consola ejecutamos `ip -4 addr show` directamente en la terminal de la consola de Debian(g06-consola)

![SSH 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/Consola%20ip.png)

* **Luego, generamos y copiamos la llave**
  
![SSH 1 Sprint2](img/Dylan-Caps-SO-Sprint2_Comandos/SSH%20Imagen%201.jpeg)

* Ejecutamos `ssh-keygen -t ed25519` para generar un par de llaves criptográficas (privada y pública) usando el algoritmo Ed25519 en g06-grafica para autenticarnos sin depender de escribir la contraseña cada vez.

* Ejecutamos `ssh-copy-id [usuario]@[IP-consola]`, el cual copia la llave pública (id_ed25519.pub) desde g06-grafica hacia el archivo de llaves autorizadas del usuario daniel en g06-consola (IP 192.168.56.102).

* Posteriormente ejecutamos `ssh daniel@192.168.56.102` para abrir una sesión remota en g06-consola como daniel usando la llave ya instalada, sin pedir contraseña.

* Por último ejecutamos `sudo apt update && sudo apt upgrade -y` ya dentro de g06-consola, esto permite refrescar la lista de paquetes disponibles en los repositorios (apt update) y luego instalar las actualizaciones disponibles (apt upgrade -y) respondiendo automáticamente que sí (-y) a las confirmaciones.

## 5. Script gráfico
Creamos un script en Bash que hace una tarea útil con archivos (función, if, ciclo y comentarios). Lo ejecutamos desde un lanzador `.desktop` con ícono.

Comandos: `nano mi_script.sh`, `chmod +x mi_script.sh`, `nano ~/.local/share/applications/miscript.desktop`.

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
Script con un argumento, validaciones, mensajes claros y código de salida distinto de cero cuando falle. Hace copia de seguridad de `/srv/proyecto`.

Comandos: `nano backup.sh`, `chmod +x backup.sh`, `./backup.sh /srv/proyecto`, `echo $?`, `./backup.sh` (caso que falla).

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

* Con `ssh daniel@192.168.56.102` Se inicia sesión en la consola desde la VM gráfica para poder pegar el `codigo implementado en ~/backup.sh`

* Con `nano ~/backup.sh` abrimos el editor de texto en la consola para crear y guardar el código del script backup.sh en el directorio personal del usuario.

* Con `chmod +x ~/backup.sh` Otorgamos permisos de ejecución (x) al archivo para que Linux permita correrlo directamente como un programa.

* Con `./backup.sh /srv/proyecto` (caso exitoso) el script crea el archivo `.tar.gz` dentro de `~/respaldos` y termina con código de salida 0, lo que indica que todo salió bien.

* Con `echo $?` se muestra el código de salida del último comando ejecutado (0 significa que terminó sin errores).

* Con `~/backup.sh` (sin argumentos): Provoca el caso que falla a propósito para verificar que el script valide la entrada, muestre el mensaje de error y termine con un código distinto de cero (1).

![Imagen 2-6. Script consola](img/Dylan-Caps-SO-Sprint2_Comandos/6.Script%20de%20consola%20img2.jpeg)

## 7. Procesos
Mostramos `ps`, `top/htop`, `pstree`, `pgrep`; usamos `kill`, `pkill`, `nice`, `renice`; leemos `/proc`. Mostramos procesos en estado R, S, T y Z usando el programa `zombi.py`.

Comandos: `ps -eo pid,ppid,stat,comm`, `top`, `pstree -p`, `pgrep -l [proceso]`, `kill [PID]`, `pkill [nombre]`, `nice -n 10 [comando]`, `renice 5 -p [PID]`, `cat /proc/[PID]/status`, `python3 zombi.py`

* **Inspección inicial, búsqueda y árbol de procesos:**
![Captura Procesos 1: ps, pgrep y pstree](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img1.jpeg)

Desde la **VM gráfica** iniciamos **sesión** por **SSH** en la consola para crear el script con `nano ~/zombi.py` y darle permisos de ejecución (`chmod +x ~/zombi.py`):

Posteriormente escribimos los comandos para **buscar y listar procesos**: `ps -eo pid,ppid,stat,comm | head -n 15`, `pgrep -l sshd`, `pstree -p | head -n 20`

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


![Captura Procesos 2: ps, pgrep y pstree](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img2.jpeg)

* `nice -n 10 sleep 120 &`. Ejecuta `sleep 120` con un valor de niceness de 10 (menor prioridad de CPU respecto a lo normal) y lo envía a segundo plano (&), devolviendo el PID 1005.

* `cat /proc/1005/status | head -n 12`. Lee el archivo virtual `/proc/1005/status`, donde el kernel expone el estado y atributos del proceso 1005, mostrando las primeras 12 líneas (Name: sleep, State: S (sleeping), Pid: 1005, PPid: 992, Uid, Gid, etc.).

* `renice 5 -p 1005`. Intenta cambiar el valor nice del proceso 1005 a 5 (aumentar prioridad). Falla con Permiso denegado porque un usuario sin privilegios de root en Linux no puede disminuir el valor nice para dar más prioridad a un proceso.

* `~/zombi.py (s, t, z, r)`. Inicia los modos en segundo plano (python3 ~/zombi.py s &, t &, z &, r &), mostrando los mensajes de ejecución de cada modo (como [T] PID 1032 listo..., [Z] Padre PID 1033 -> Hijo zombi PID 1034... y [R] PID 1035 en bucle activo...)

![Captura Procesos 4: ps, pgrep y pstree](img/Dylan-Caps-SO-Sprint2_Comandos/7.Procesos%20img4.jpeg)

* `kill -STOP <PID>`. Se envía la señal SIGSTOP al PID correspondiente al modo t (por ejemplo 1076 y luego 1101), pasando esos procesos al estado detenido (T) sin terminarlos.

* `ps -eo pid,ppid,stat,comm,args | grep -E "PID|[z]ombi.py|defunct"`. Al final se filtra la tabla de procesos y se evidencian en la columna STAT los estados R, S, T y Z. 

* `pkill -9 -f zombi.py`. Busca y mata de forma inmediata todos los procesos cuya línea de comandos completa coincida con zombi.py.

## 8. Docker Engine
Instalamos Docker Engine en `g06-consola` (Debian) siguiendo la guía oficial de Docker para Debian.

* **Paso 1: Revisión y desinstalación de paquetes en conflicto.**
Comando: `for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done`.
Quitamos los paquetes que pueden chocar con la versión oficial de Docker.

<img width="1278" height="799" alt="imagen" src="https://github.com/user-attachments/assets/4b3316fc-5489-4e29-8ff9-7f1eb49ccfab" />

* **Paso 2: Configurar el repositorio oficial.**
Comandos: `sudo apt update`, `sudo apt install ca-certificates curl`, descarga de la llave GPG de Docker y creación del archivo del repositorio, `sudo apt update`.
Agregamos la llave y el repositorio oficial de Docker para instalar la versión actual.

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/b2b8b435-a066-4aa9-878b-bbabae6dbed6" />
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/fdfe375b-ac11-4fc0-b87f-f612f5a35faa" />
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/94d08dc8-30eb-4f35-85d8-b85e0e6e6924" />


* **Paso 3: Instalar Docker Engine.**

Comando: `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
Instalamos Docker y sus componentes desde el repositorio oficial.

<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/6f1f59ec-4ba0-4ec7-bbe0-cddba0ffa86c" />

 
* **Paso 4: Usar Docker sin sudo.**
Comandos: `sudo usermod -aG docker $USER`, cerrar sesión y volver a entrar, `groups && docker ps && date`
Agregamos nuestro usuario al grupo `docker`. Cerramos sesión y volvimos a entrar para que el grupo se aplicara. Con `docker ps` comprobamos que funciona sin `sudo`.

<img width="1280" height="874" alt="imagen" src="https://github.com/user-attachments/assets/0a9c03ae-0327-49e8-a621-8fb9f83addfe" />

* **Paso 5: Habilitar el servicio.**
Comandos: `sudo systemctl enable --now docker`, `systemctl status docker`
Con `enable` Docker arranca con el sistema y con `--now` lo iniciamos ya.

<img width="1281" height="801" alt="imagen" src="https://github.com/user-attachments/assets/257a1f6e-9666-4e64-ab3c-c749fb0df2bf" />

* **Paso 6: Verificar la instalación.**
Comandos: `docker version`, `docker run hello-world`
Docker descargó la imagen, creó un contenedor y mostró el mensaje, lo que confirma que la instalación funciona.

<img width="1280" height="800" alt="imagen" src="https://github.com/user-attachments/assets/7ba678d1-47f6-415c-ac8d-3f9ff4bec33d" />

* **Paso 7: Ver dónde Docker guarda los datos.**
Comandos: `docker info | grep "Docker Root Dir"`, `df -h /var/lib/docker`
Docker guarda sus datos en `/var/lib/docker`, que está en la partición `/var`. La hicimos de 12 GB para que quepan las imágenes.

<img width="1280" height="874" alt="imagen" src="https://github.com/user-attachments/assets/e3607cb3-676b-41d0-95b7-9b7e1ae24e5f" />

* **Paso 8: Por qué el grupo `docker` equivale a ser administrador.**

El servicio de Docker corre como root y el grupo `docker` da acceso a su socket. Un miembro puede crear un contenedor que monte todo el disco del anfitrión y modificar cualquier archivo como root. Por eso lo usamos para la práctica, pero no es una medida de seguridad.


## Código del sprint
El docente publicó el código en el campus 48 horas antes del cierre. Lo guardamos en la VM de consola y lo mostramos en el video.

Comandos: `echo "YD06-KT8T" > codigo_sprint2.txt`, `cat codigo_sprint2.txt`, `date`.

## Video del sprint 
Pantalla continua y sin cortes. Cada integrante muestra su parte, dice su nombre y qué hizo en los primeros 10 segundos, y aparece su cara

[Enlace del video de YouTube aquí]

## Lo que hizo cada integrante en este sprint

| Integrante | Qué hizo | Commits |
| :--- | :--- | :--- |
| Katherin | Creó las páginas del sitio, la plantilla y corrigió el formato | 2 |
| Daniel | Configuró el firewall UFW en Debian y probé la conexión del puerto 8080 con curl desde openSUSE | 2 |
| Dylan | Ejecutó los comandos en la máquina virtual de Debian para la creacion de usuarios, otorgación de permisos y posteriormente la revision de los mismos. Subí capturas al repositorio y armé el punto 1, 2, 4, 6 y 7 del Sprint 2 | 20 |
| Samuel | Instalación de Docker Engine, capturas de imagen, pruebas con YAML | 15 |


