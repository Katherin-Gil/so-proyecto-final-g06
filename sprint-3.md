## Sprint 3 · Cierre

> Página del Sprint 3 del Grupo 06. Aquí documentamos lo que hicimos, los comandos usados y las capturas. [Volver al inicio](./)

- **Qué se pide en este sprint:** Dockerfile, contenedor, Docker Hub, Kubernetes y sitio web.
- **Qué se entrega:** el enlace este sitio.
- **Qué más:** el video de 5 minutos, 2 commits por integrantes, el archivo `codigo_sprint3.txt` en el home del usuario principal de las dos VMs, el Dockerfile y el YAML en el repositorio y la imagen pública en Docker Hub.

## 1. Dockerfile

Partimos de la imagen base de **Debian** (la misma familia que nuestra VM de consola `g06-consola`). Con su gestor de paquetes (`apt`) instalamos git, curl, un editor (nano) y un compilador (build-essential), y creamos un usuario sin permisos de administrador, Cada instrucción lleva un comentario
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
docker build - t g06-debian:1.0.
docker images
```

<img width="1378" height="941" alt="imagen" src="https://github.com/user-attachments/assets/c75238e1-ab6d-4cf3-b3dc-a997f751af98" />
<img width="1378" height="941" alt="imagen" src="https://github.com/user-attachments/assets/9d5f8390-16d5-4ef1-b246-6f65c02935d5" />

### DockerFile abierto en el repositorio
![Captura 1]()

### docker build terminando bien y docker images mostrando g06-debina, con prompt y fecha
![Captura 2]()

## Código del sprint
El docente publicó el código del grupo 06 en el campus: `YD06-KT8T`. Lo guardamos en el home del usuario principal de las dos VMs.

## 2. Contenedor

Ejecutamos in contenedor interactivo con nuestra imagen u probamos cada comando

| Comando | Qué hace | 
| :--- | :--- | 
| `docker run -it --name g06 g06-debian:1.0` | Crea y arranca el contenedor con una terminal |
| `docker ps -a` | Listas los contenedores, también los detenidos |
| `docker exec -it g06 bash` | Abre otra terminal en un contenedor que ya está corriendo |
| `docker logs g06` | Muestra lo que el contenedor escribió en su salda |
| `docker stop 06` | Detiene el contenedor |
| `docker rm g06` | Elimina el contenedor detenido |
| `docker inspect g06` | Muestra su configuración completa (red, usuario, rutas) |

### Comandos, resultado, prompt y fecha
![Captura 3]()
![Captura 4]()
![Captura 5]()

## 3. Docker Hub

Etiquetamos la imagen, la publicamos, borramos la copia local y la descargamos de nuevo. 

```bash
docker login
docker tag g06-debian:1.0 USUARIO/g06-debian:1.0
docker push USUARIO/g06-debian:1.0
docker rmi USUARIO/g06-debian:1.0
docker pull USUARIO/g06-debian:1.0
```

El README de la imagen en Docker Hub indica el nombre del grupo, la distribución base, las herramientas instaladas y el comando `docker run` para usarla.

### push terminado
![Captura 6]()

### Página pública de la imagen en Docker Hub, con la URL a la vista
![Captura 7]()

### pull después de borrar la imagen local
![Captura 8]()

### README de la imagen
![Captura 9]()

## 4. Kubernetes

```bash
minikube start --dirver=docker
kubectl get nodes
```

### Nodo en estado Ready
![Captura 10]()

### Deployment con 2 réplicas

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: g06-deplyoment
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
        image: USUARIO/g06-debian:1.0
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
El sitio contiene: portada, sprints, cuadro comparativo, conclusiones

[Volver a la portada](./)

## Código del sprint

Código del Grupo 06: `YD06-UXX3`. Lo guardamos en el home de `daniel` en las dos VMs y revisamos los recursos de `g06-consola` (2 CPU, 3 GB de RAM y espacio en `/var`) antes de montar Minikube.

Comandos: `nproc && free -h && df -h /var && docker ps`, `echo "YD06-UXX3" > ~/codigo_sprint3.txt`, `cat ~/codigo_sprint3.txt`, `date`.

![Codigo sprint 3 y recursos consola](img/codigo-consola-sprint03.jpeg)
![Codigo sprint 3 grafica](img/codigo-grafica-sprint03.jpeg)

## Video del sprint 
A continuación, presentamos el video de nuestro Sprint 3, donde cada integrante explica la parte que desarrolló:

[Enlace del video de YouTube aquí]()

## Lo que hizo cada integrante en este sprint

| Integrante | Qué hizo | Commits |
| :--- | :--- | :--- |
| Katherin | Creó la estructura del sitio en GitHub y preparó la  plantilla del Sprint 3 | 1 |
| Daniel | Guardado del código del Sprint 3 en ambas VMs, verificación de recursos en `g06-consola`, subida de evidencias y actualización de `sprint-3.md` | 2 |
| Dylan |  |  |
| Samuel |   |  |
