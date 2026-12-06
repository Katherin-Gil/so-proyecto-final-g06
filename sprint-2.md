# Sprint 2 · Servicios

> Página del Sprint 2 del grupo 06. Aquí documentamos lo que hicimos, los comandos usados y las capturas. [Volver al inicio](./)

- **Qué se pide en este sprint (8 puntos):** Usuarios y grupos, sudo y permisos, Firewall, Llave SSH y actualización, Script gráfico, Procesos y Docker Engine.
- **Qué se entrega en el campus:** el enlace de este sitio.
- **Qué más:** el video de 4 minutos (el final de esta página), 2 commits por integrante y el archivo `codigo_sprint2.txt` en el home del usuario principal de la VM de consola. Todo se hace en la VM de consola, salvo lo que diga la guía.

## 1. Usuarios y grupo
creamos un usuario por integrante, el grupo `proyecto` y la carpeta `/srv/proyecto` con permisos de lectura/escritura solo para el grupo.

Comandos: `sudo groupadd proyecto`, `sudo useradd -m -g proyecto [usuario]`, `sudo mkdir /srv/proyecto`, `sudo chown root:proyecto /srv/proyecto`, `sudo chmod 770 /srv/proyecto`, `id [usuario]`, `getent group proyecto`, `ls -ld /srv/proyecto/`.

* **Acceso permitido y denegado:**
![Captura 1: id, getent y ls -ld, con acceso permitido y negado])()

## 2. sudo y permisos
Asignamos sudo a un usuario y se lo negamos a otro. Mostramos un ejemplo de `chmod` y `chown`. Indicamos que el grupo de administradores en Debian es `sudo`.

Comandos: `sudo usermod -aG sudo [usuario1]`, `sudo chmod 640 [archivo]`, `sudo chown [usuario2]:[grupo] [archivo]`, `sudo -l -U [usuario]`.

* **sudo permitido, sudo negado, chmod y chown:**
![Captura 2: pruebas de sudo y cambios de permisos]()

## 3. Firewall
Activamos el firewall (`ufw`) en `g06-consola` permitiendo SSH y bloqueando el resto de conexiones . Levantamos un servidor en el puerto `8080` y probamos desde `g06-grafica` con `curl` antes y después de abrir el puerto.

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

* **Ingreso por llave y actualización terminada:**
![Captura 5: ssh sin contraseña y apt upgrade finalizado]()

## 5. Script gráfico
Creamos un script en Bash que hace una tarea útil con archivos (función, if, ciclo y comentarios). Lo ejecutamos desde un lanzador `.desktop` con ícono.

Comandos: `nano mi_script.sh`, `chmod +x mi_script.sh`, `nano ~/.local/share/applications/miscript.desktop`.

* **Código en el repositorio y ejecución desde el ícono:**
![Captura 6: script gráfico ejecutándose desde el menú de aplicaciones]()

## 6. Script de consola
Script con un argumento, validaciones, mensajes claros y código de salida distinto de cero cuando falle. Hace copia de seguridad de `/srv/proyecto`.

Comandos: `nano backup.sh`, `./backup.sh /srv/proyecto`, `./backup.sh` (caso que falla).

* **Caso que funciona y caso que falla:**
![Captura 7: ejecución exitosa y fallida del script de consola]()

## 7. Procesos
Mostramos `ps`, `top/htop`, `pstree`, `pgrep`; usamos `kill`, `pkill`, `nice`, `renice`; leemos `/proc`. Mostramos procesos en estado R, S, T y Z usando el programa `zombi.py`.

Comandos: `ps -eo pid,ppid,stat,comm`, `top`, `pstree -p`, `pgrep -l [proceso]`, `kill [PID]`, `pkill [nombre]`, `nice -n 10 [comando]`, `renice 5 -p [PID]`, `cat /proc/[PID]/status`, `python3 zombi.py`

* **Comandos de procesos y el zombi:**
![Captura 8: procesos en estado R, S, T y Z con ps]()

## 8. Docker Engine
* **Paso 1: Revision y desinstalación de paquetes en conflicto.**
<img width="1919" height="1079" alt="ArchivosConflicto" src="https://github.com/user-attachments/assets/0b2c7b7f-c080-40b9-a719-8ff3cb21d3b2" />


* **Paso 2: Configurar repositorio oficial.**
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/b2b8b435-a066-4aa9-878b-bbabae6dbed6" />
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/fdfe375b-ac11-4fc0-b87f-f612f5a35faa" />
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/94d08dc8-30eb-4f35-85d8-b85e0e6e6924" />


* **Paso 3: Instalar Docker Engine:**
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/6f1f59ec-4ba0-4ec7-bbe0-cddba0ffa86c" />

 
* **Paso 4: Usar Docker sin $sudo:**
<img width="1280" height="874" alt="imagen" src="https://github.com/user-attachments/assets/0a9c03ae-0327-49e8-a621-8fb9f83addfe" />

* **Paso 5: Habilitar servicio:**
* **Paso 6: Verificar la instalación:**
* **Paso 7: Ver donde Docker guarda los datos:**


## Código del sprint
El docente publicó el código en el campus 48 horas antes del cierre. Lo guardamos en la VM de consola y lo mostramos en el video.

Comandos: `echo "XX00-AB12" > codigo_sprint2.txt`, `cat codigo_sprint2.txt`, `date`.

## Video del sprint 
Pantalla continua y sin cortes. Cada integrante muestra su parte, dice su nombre y qué hizo en los primeros 10 segundos, y aparece su cara

[Enlace del video de YouTube aquí]

## Lo que hizo cada integrante en este sprint

| Integrante | Qué hizo | Commits |
| :--- | :--- | :--- |
| Katherin | Creó las páginas del sitio, la plantilla y revisó la ficha | 1 |
| Daniel | Configuré el firewall UFW en Debian y probé la conexión del puerto 8080 con curl desde openSUSE | 2 |
| Dylan | [Qué hizo] | [Número] |
| Samuel | Instalación, creacion de repositorio, capturas de imagen, purebas con YAML | 7 |


