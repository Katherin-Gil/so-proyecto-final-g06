# Sprint 3 · Cierre

> Página del Sprint 3 del Grupo 06. Aquí documentamos lo que hicimos, los comandos usados y las capturas. [Volver al inicio](./)

- **Qué se pide en este sprint:** Dockerfile, contenedor, Docker Hub, Kubernetes y sitio web.
- **Qué se entrega:** el enlace este sitio.
- **Qué más:** el video de 5 minutos, 2 commits por integrantes, el archivo `codigo_sprint3.txt` en el home del usuario principal de las dos VMs, el Dockerfile y el YAML en el repositorio y la imagen pública en Docker Hub.

## 1. Dockerfile

Partimos de la imagen base asignada al grupo 06: **AlamaLinux 9.8**. Con su gestor de paquetes (`dnf`) instalamos git, curl, un editor (`nano`) y un compilador (`gcc`), y creamos un usuario sin permisos de administrador. Cada instrucción lleva un comentario.

```dockerfile
# Imagen base asignada al grupo 6: AlmaLinux 9
FROM almalinux:9

# Instala git, curl, editor (nano) y compilador (gcc) con dnf
RUN dnf -y install --allowerasing git curl nano gcc && dnf clean all

# Crea un usuario sin permisos de administrador
RUN useradd -m -s /bin/bash estudiante

# Desde aquí todo corre como ese usuario
USER estudiante

# Carpeta de trabajo del usuario
WORKDIR /home/estudiante

# Al iniciar el contenedor abre una terminal
CMD ["bash"]
```
- 
<img width="1279" height="873" alt="imagen" src="https://github.com/user-attachments/assets/879f7660-b581-4a18-90da-704f6d26e462" />
<img width="1280" height="874" alt="imagen" src="https://github.com/user-attachments/assets/c337a445-c80b-41f9-bff0-c41a10c9ef32" />
- 

- **Comandos:**
```bash
docker build -t g06-debian:1.0.
docker images
```
<img width="1420" height="952" alt="imagen" src="https://github.com/user-attachments/assets/f079d333-411c-4293-9068-3d18923b479b" />

## Código del sprint
El docente publicó el código del grupo 06 en el campus: `YD06-UXX3`. Lo guardamos en el home del usuario principal de las dos VMs.

## 2. Contenedor

Ejecutamos un contenedor interactivo con nuestra imagen y probamos cada comando.

| Comando | Qué hace | 
| :--- | :--- | 
| `docker run -it --name g06 g06-almalinux:1.0` | Crea y arranca el contenedor con una terminal |
| `docker ps -a` | Lista los contenedores, también los detenidos |
| `docker exec -it g06 bash` | Abre otra terminal en un contenedor que ya está corriendo |
| `docker logs g06` | Muestra lo que el contenedor escribió en su salida |
| `docker stop g06` | Detiene el contenedor |
| `docker rm g06` | Elimina el contenedor detenido |
| `docker inspect g06` | Muestra su configuración completa (red, usuario, rutas) |

### Comandos, resultado, prompt y fecha
<img width="1280" height="800" alt="imagen" src="https://github.com/user-attachments/assets/a7088523-0022-4db0-85a8-2a8374875c7c" />
<img width="1280" height="800" alt="imagen" src="https://github.com/user-attachments/assets/5e16af51-9fcd-4de6-8be0-a52e435c0a93" />
<img width="1280" height="800" alt="imagen" src="https://github.com/user-attachments/assets/9f41e42a-54ef-43b0-a672-1991c6488681" />


## 3. Docker Hub

Etiquetamos la imagen, la publicamos, borramos la copia local y la descargamos de nuevo. 

```bash
docker login
docker tag g06-debian:1.0 USUARIO/g06-almalinux:1.0
docker push USUARIO/g06-almalinux:1.0
docker rmi USUARIO/g06-almalinux:1.0
docker pull USUARIO/g06-almalinux:1.0
```

El README de la imagen en Docker Hub indica el nombre del grupo, la distribución base, las herramientas instaladas y el comando `docker run` para usarla.

### push terminado
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/1acaf0b6-f123-4195-b8c7-0b99e09df1b4" />

### Página pública de la imagen en Docker Hub, con la URL a la vista
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/c1bc15e5-11a8-4d03-b0a2-2dc03014db8f" />

### pull después de borrar la imagen local
<img width="1920" height="1080" alt="imagen" src="https://github.com/user-attachments/assets/77b0bb91-2331-46ec-8695-623c4a0468e5" />

### README de la imagen
`apiVersion: apps/v1
kind: Deployment
metadata:
  name: g06-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: g06
  template:
    metadata:
      labels:
        app: g06
    spec:
      containers:
      - name: g06
        image: TU_USUARIO/g06-alma:1.0
        command: ["sleep", "infinity"]

## 4. Kubernetes

```bash
minikube start --driver=docker
kubectl get nodes
```

### Nodo en estado Ready
![Captura 10]()

### Deployment con 2 réplicas

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: g06-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: g06
  template:
    metadata:
      labels:
        app: g06
    spec:
      containers:
        -name: g06
        image: USUARIO/g06-almalinux:1.0
        command: ["sleep", "infinity"]
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods -o wide
```

![Captura 11]()

### Dentro del pod

```bash
kubectl exec -it NOMBRE-DEL-POD -- bash
git --version
whoami
exit
```

![Captura 12]()

### Escalar y borrar un pod

```bash
kubectl scale deployment g06-deploymnet --replicas=4
kubectl get pods
kubectl delete pod NOMBRE-DEL-POD
kubectl get pods
```

![Captura 13]()

## 5. Sitio web

Publicamos la documentación del proyecto con GitHub Pages: [Sitio del Grupo 06](https://katherin-gil.github.io/so-proyecto-final-g06/)
El sitio contiene: portada, sprints, cuadro comparativo, conclusiones y declaración de uso de IA.

[Volver a la portada](./)

## Código del sprint

Código del Grupo 06: `YD06-UXX3`. Lo guardamos en el home de `daniel` en las dos VMs y revisamos los recursos de `g06-consola` (2 CPU, 3 GB de RAM y espacio en `/var`) antes de montar Minikube.

Comandos: `nproc && free -h && df -h /var && docker ps`, `echo "YD06-UXX3" > ~/codigo_sprint3.txt`, `cat ~/codigo_sprint3.txt`, `date`.

![Codigo sprint 3 y recursos consola](img/codigo-consola-sprint03.jpeg)
![Codigo sprint 3 grafica](img/codigo-grafica-sprint03.jpeg)

## Verificaciones Sprint 2

### Usuarios y grupo

En la siguiente captura se verifica de forma remota (vía SSH desde `g06-grafica` hacia `g06-consola`) que los usuarios, el grupo y los permisos funcionan correctamente: `dylan` pertenece a los grupos `proyecto` y `sudo`, `externo` está aislado sin privilegios sobre ellos, y el directorio `/srv/proyecto` pertenece a `root:proyecto` con permisos `770 (drwxrwx---)`.

![usuarios y grupo.Verificacion](img/Dylan-Caps-SO-Sprint3_Comandos/Usuarios.jpeg)

### Sudo y permisos
En la siguiente captura se verifica de forma remota en `g06-consola` que el usuario `dylan` cuenta con privilegios completos de sudo `(ALL : ALL) ALL`, mientras que externo tiene denegado su uso. Además, se comprueba que el directorio `~/.ssh/`de daniel conserva sus llaves `ed25519` y `authorized_key`s con permisos seguros `(700 y 600)`, y que los scripts `backup.sh` y `zombi.py` existen con permisos de ejecución.

![usuarios y grupo.Verificacion](img/Dylan-Caps-SO-Sprint3_Comandos/SudoPermisos.jpeg)

### Llaves
En la siguiente captura se evidencia que se ha elaborado la creacion de 3 llaves, dos llaves asociadas a `daniel@g06-grafica` y una a `daniel@g06-consola`. Esto prueba que el acceso sin contraseña por llave está habilitado para esas máquinas (aunque en el archivo aparecen dos entradas etiquetadas con `daniel@g06-grafica`).

![usuarios y grupo.Verificacion](img/Dylan-Caps-SO-Sprint3_Comandos/Verificacion%20llaves.jpeg)

## Video del sprint 
A continuación, presentamos el video de nuestro Sprint 3, donde cada integrante explica la parte que desarrolló:

[Enlace del video de YouTube aquí]()

## Lo que hizo cada integrante en este sprint

| Integrante | Qué hizo | Commits |
| :--- | :--- | :--- |
| Katherin | Creó la estructura del sitio en GitHub y preparó la  plantilla del Sprint 3 | 2 |
| Daniel | Guardado del código del Sprint 3 en ambas VMs, verificación de recursos en `g06-consola`, subida de evidencias y actualización de `sprint-3.md` | 2 |
| Dylan | Me encargué de la verificación remota por SSH en `g06-consola` de los usuarios, permisos de `/srv/proyecto`, privilegios `sudo`, `llaves ed25519` y `scripts`. | 2 |
| Samuel |   |  |
