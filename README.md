
# ¿Qué es Kubernetes?

**Kubernetes (K8s)** es una plataforma de orquestación de contenedores de código abierto, creada originalmente por Google y ahora mantenida por la Cloud Native Computing Foundation (CNCF).

Su propósito es **automatizar el despliegue, escalado y gestión** de aplicaciones en contenedores como los creados con Docker.

---

## 🌐 En términos simples

Kubernetes te ayuda a **ejecutar múltiples contenedores** (como microservicios) en un conjunto de servidores (llamado **cluster**) de forma eficiente, estable y escalable.

---

## 🧱 Conceptos clave

| Concepto         | Descripción |
|------------------|-------------|
| **Pod**          | Unidad más pequeña. Puede contener uno o más contenedores que comparten red y almacenamiento. |
| **Node (Nodo)**  | Máquina (física o virtual) donde se ejecutan los Pods. |
| **Cluster**      | Conjunto de nodos gestionados por Kubernetes. |
| **Deployment**   | Define cómo se crean y actualizan los Pods. |
| **Service**      | Expone los Pods para acceso interno o externo al cluster. |
| **ReplicaSet**   | Garantiza que haya una cantidad específica de Pods corriendo. |
| **Ingress**      | Gestiona acceso externo (HTTP/HTTPS) a los servicios. |
| **ConfigMap / Secret** | Manejan configuraciones y datos sensibles. |

---

## 🚀 ¿Qué puedes hacer con Kubernetes?

- **Escalar** automáticamente tu aplicación.
- **Recuperarte** de fallos (reinicio automático).
- **Balancear carga** entre contenedores.
- **Actualizar sin downtime** (rolling updates).
- **Desplegar en la nube, localmente o en entornos híbridos.**

---

## 🛠️ Flujo básico de uso

1. Empaquetas tu app en una **imagen Docker**.
2. Subes esa imagen a un **registro (como Docker Hub)**.
3. Describes cómo debe ejecutarse en un archivo YAML (Deployment).
4. Kubernetes interpreta ese archivo y **lanza los contenedores** en el cluster.

---

## KUBERNETES
```ps
minikube start --driver=docker
```

inicia un clúster de Kubernetes local usando Minikube, y le dice explícitamente que el motor de virtualización que debe usar es Docker.

Te explico paso a paso qué ocurre:

- Minikube crea el clúster

    - Minikube es una herramienta que monta un clúster de Kubernetes de un solo nodo en tu máquina para pruebas y desarrollo.

    - Por defecto, puede usar diferentes "drivers" (hipervisores o contenedores) como VirtualBox, Hyper-V, KVM, o Docker.

- `--driver=docker indica el backend`

    - Normalmente Minikube necesita una máquina virtual para ejecutar Kubernetes.

    - Con este flag, le decimos que en lugar de levantar una VM, use contenedores Docker para correr el nodo de Kubernetes.

    - Esto es más rápido y no necesita software adicional como VirtualBox.

---

# kubectl

Es la herramienta de línea de comandos para interactuar con Kubernetes.
Sirve para administrar recursos, ver su estado, desplegar aplicaciones, etc.

```ps
kubectl create deployment mysql8 --image=mysql:8 --port=3306
```

EL comando Le indica a Kubernetes que quieres crear un nuevo Deployment.
Un Deployment es un objeto que:

- Lanza y gestiona Pods (contenedores) de forma declarativa.

- Asegura que haya el número deseado de réplicas corriendo.

- Permite actualizaciones y rollbacks.

> Cuando ejecutas este comando:
Kubernetes crea un Deployment llamado mysql8.
Ese Deployment lanza un Pod con un contenedor basado en mysql:8.
---
Cuando ejecutas:
```ps
kubectl get deployments
```
lo que haces es listar todos los Deployments que existen en el namespace actual de tu clúster Kubernetes.

Cuando ejecutas:

```ps
kubectl get pods
```

estás listando todos los Pods que están en el namespace actual de tu clúster Kubernetes.

---

Cuando ejecutas:

```ps
kubectl describe pods mysql8-78cbd8798-smxwb
```

le estás diciendo a Kubernetes:
>“Muéstrame todos los detalles de este Pod específico”.

---

Cuando ejecutas:

```ps
kubectl logs mysql8-78cbd8798-smxwb
```

estás pidiéndole a Kubernetes:
>“Muéstrame la salida de consola (logs estándar) del contenedor que está dentro de este Pod”.

---
Cuando ejecutas:
```ps
kubectl delete deployment mysql8
```
Le estás diciendo a Kubernetes:

>“Borra el Deployment llamado mysql8 y todo lo que él administra (los Pods, Réplicas, etc.).”

---

## Simular Creacion Deployment
```ps
$ kubectl create deployment mysql8 --image=mysql:8 --port=3306 --dry-run=client -o yaml > deployment-mysql.yaml


$ kubectl apply -f .\deployment-mysql.yaml
```
🔍 **Explicacion Parte por parte:**

1. **`kubectl create deployment mysql8`**  
   Le pide a Kubernetes crear un *Deployment* llamado **`mysql8`**.

2. **`--image=mysql:8`**  
   Le indica qué imagen usar: en este caso la oficial de **MySQL**, versión **8**.

3. **`--port=3306`**  
   Expone el puerto **3306** dentro del contenedor (el puerto por defecto de MySQL).

4. **`--dry-run=client`**  
   No crea realmente el recurso en el cluster, solo simula el resultado **en el cliente**.  
   Sirve para “probar” o generar la configuración sin afectar nada todavía.

5. **`-o yaml`**  
   Indica que la salida debe estar en formato **YAML** (el formato que usan los manifiestos de Kubernetes).

6. **`> deployment-mysql.yaml`**  
   Redirige la salida al archivo **`deployment-mysql.yaml`**.  
   Es decir, el YAML generado se guarda en un archivo en tu computadora en vez de mostrarse en pantalla.

---

💡 **En pocas palabras:**  
Este comando **no crea** el Deployment, sino que **genera un archivo YAML listo para crearlo después**.  
Ese YAML contendrá la definición de un Deployment llamado **`mysql8`**, usando la imagen **`mysql:8`** y exponiendo el puerto **3306**.

📌 Luego podrías aplicar ese archivo así:  
```bash
kubectl apply -f deployment-mysql.yaml
```

---

## Exponer el deployment como un servicio
```PS
kubectl expose deployment mysql8 --port=3306 --type=ClusterIP
```
Ese comando le dice a Kubernetes que exponga el Deployment `mysql8` como un Service.
Te lo explico parte por parte:


🔍 **Explicacion Parte por parte:**

1. **`kubectl expose`**  
   Crea un Service a partir de un recurso existente (un Deployment, Pod o ReplicaSet).
   En este caso, toma el Deployment `mysql8` y lo expone en la red interna del clúster..

2. **`deployment mysql8`**  
   Especifica el nombre del Deployment que quieres exponer. Kubernetes buscará los Pods que pertenecen a ese Deployment.

3. **`--port=3306`**  
   Define el puerto del Service (es el puerto por donde se accederá dentro del clúster).
   En este caso, el `3306` que es el puerto por defecto de MySQL.

4. **`--type=ClusterIP`**  
   Define el tipo de Service que se creará:

      - `ClusterIP (por defecto):` el servicio solo es accesible dentro del clúster, Útil para comunicación interna entre microservicios.

      - `NodePort:` abre un puerto en los nodos del clúster para acceder desde fuera
      Expone el servicio en un puerto estático en cada nodo del clúster (rango 30000–32767). Se puede acceder desde fuera del clúster usando: `http://<NodeIP>:<NodePort>`.
      Ejemplo típico para entornos locales o pruebas rápidas.

      - `LoadBalancer:` usa un balanceador de carga (si el proveedor cloud lo soporta). El LB recibe el tráfico y lo distribuye entre los Pods. En entornos locales puedes usar algo como MetalLB para simularlo.

✅ **Resultado:**

Con ese comando se crea un `Service` llamado también `mysql8` (a menos que uses --name para cambiarlo). Ese `Service` actúa como un punto de acceso estable dentro del clúster para los Pods del `Deployment mysql8`.

---
## Listar Servicios
```PS
kubectl get services
```
El comando `kubectl get services` se usa en Kubernetes para `listar todos los servicios` que existen dentro de un namespace (espacio de nombres) determinado.
---
```PS
kubectl describe service mysql8
```
Cuando ejecutas este comando, verás una descripción detallada del `Service mysql8`.

## `Repaso de Creacion de deployment`

```PS
kubectl create deployment ms-usuarios --image=milomilon/curso-kubernetes-usuarios:latest --port=8001
```

🔍 **¿Qué hace?**

1. **Crea un `Deployment` llamado `ms-usuarios`.**
Un Deployment es un objeto de Kubernetes que se encarga de crear y mantener un número deseado de `Pods` (por defecto, 1). Si el Pod muere, el Deployment lo repone.
Al crearlo, Kubernetes también genera internamente un `ReplicaSet` que es quien mantiene los Pods.

2. **Define la imagen del contenedor a ejecutar.**

   `--image=milomilon/curso-kubernetes-usuarios:latest` indica:

   - Registro/usuario: milomilon (si no se especifica otro registro, se asume Docker Hub).

   - Repositorio: `curso-kubernetes-usuarios`

   - Tag: latest

      Con :latest, la imagePullPolicy por defecto será Always, es decir, intentará descargar la imagen en cada despliegue/arranque del Pod.

      Si la imagen es privada necesitarás un imagePullSecret; si el nombre/tag es incorrecto verás errores tipo ImagePullBackOff.

3. **Anota el puerto que escucha el contenedor (no expone nada aún).**

   `--port=8001` solo establece el containerPort en el template del Pod. No crea un Service ni abre el puerto hacia fuera del cluster. Es metadato útil para herramientas y para ti.

4. **Contenedor y réplica por defecto.**

   Crea 1 réplica (1 Pod) por defecto.

   El nombre del contenedor dentro del `Pod` será igual al nombre del `Deployment` (ms-usuarios), a menos que lo cambies con --container (no usado aquí).

---
### Resumen

Crea un Deployment ms-usuarios con 1 Pod que corre la imagen milomilon/curso-kubernetes-usuarios:latest y documenta el puerto 8001.

---
## Crear un servicio para ms-usuarios
```PS
kubectl expose deployment ms-usuarios --port=8001 --type=LoadBalancer
```
## Obtener la URL de acceso desde tu máquina local a un Service en Minikube
```PS
minikube service ms-usuarios --url
```
Este comando te devuelve la URL pública (desde tu PC) para acceder al Service de Kubernetes dentro de Minikube.
> Como resultado, esa URL corresponde a la IP de Minikube + un NodePort asignado, lo que permite que tu servicio sea accesible desde tu PC.
--- 
## Actualizar image de un deplayment
```PS
kubectl set image deployment ms-usuarios curso-kubernetes-usuarios=milomilon/curso-kubernetes-usuarios:v2
```
Este comando actualiza la imagen de un contenedor específico en un Deployment y Kubernetes hace un rolling update automático para reemplazar los Pods con la nueva versión.

***
***
***

# Explicación del comando `kubectl scale`

## 1. El comando ejecutado

```PS
kubectl scale deployment ms-usuarios --replicas=3
```

👉 Le pediste a Kubernetes que el **Deployment `ms-usuarios`** tenga **3 réplicas** (es decir, 3 Pods corriendo el mismo contenedor).

---

## 2. Respuesta de Kubernetes

```
deployment.apps/ms-usuarios scaled
```

✅ Kubernetes aceptó la instrucción y ajustó el número de Pods para que coincidan con `--replicas=3`.

---

## 3. Verificación con `kubectl get pods`

```PS
NAME                           READY   STATUS    RESTARTS      AGE
ms-usuarios-57477648db-7xgw8   1/1     Running   0             6s
ms-usuarios-57477648db-hwhrf   1/1     Running   0             6s
ms-usuarios-57477648db-xrdnq   1/1     Running   5 (37m ago)   19h
mysql8-bd7df76cc-48t46         1/1     Running   4 (19h ago)   6d12h
```

### Interpretación:

- **`ms-usuarios-57477648db-7xgw8`**  
  Nuevo Pod creado hace **6 segundos**, está corriendo correctamente.

- **`ms-usuarios-57477648db-hwhrf`**  
  Otro Pod nuevo, también creado hace **6 segundos**.

- **`ms-usuarios-57477648db-xrdnq`**  
  El Pod antiguo (tenía 1 solo antes del scale), lleva **19 horas** corriendo.  
  🔁 Tiene **5 reinicios**, probablemente porque en algún momento falló y Kubernetes lo reinició automáticamente.

- **`mysql8-bd7df76cc-48t46`**  
  Tu Pod de MySQL, que no cambió. Lleva **6 días** ejecutándose, con **4 reinicios** en el pasado.

---

## 4. En resumen

- Antes tenías **1 Pod de `ms-usuarios`**.  
- Al ejecutar el `scale` se crearon **2 Pods nuevos** para llegar a **3 en total**.  
- Ahora tienes **3 Pods de `ms-usuarios` balanceados y listos para atender peticiones**.  
- Kubernetes automáticamente clonó el Pod (con el mismo template de Deployment), los corrió en el clúster y los puso en estado `Running`.

---

👉 Esto es la **escalabilidad horizontal** en Kubernetes: aumentar o reducir la cantidad de Pods de una aplicación según necesidad.

___
___
___
___
___
___
___
___
___
___
___
___
___

# Migracion a forma declarativa de hacer todo con los archivos Manifiestos `YML`
`Generar definicion yml de un servicio`
```PS
kubectl get services mysql8  -o yaml
```
Este comando te da la definición YAML exacta del Service mysql8 tal como Kubernetes lo tiene registrado, lo cual es muy útil para ver detalles completos, depurar o incluso usar esa definición como plantilla para volver a crear/modificar el recurso.

---
`Obtener archivo manifiesto de un service`

```bash
kubectl get services mysql8 -o yaml > svc-mysql.yml
```

## 📌 Desglose del comando

1. **`kubectl get services mysql8`**  
   - Consulta el Service con nombre **`mysql8`** dentro del namespace actual.  

2. **`-o yaml`**  
   - Indica que la salida debe mostrarse en **formato YAML** (la definición completa del Service, con metadata, spec, status, etc.).  

3. **`>` (redirección en la terminal)**  
   - Este símbolo **no es de Kubernetes**, sino del sistema operativo (shell).  
   - Su función es **redireccionar la salida** del comando hacia un archivo en lugar de mostrarla en pantalla.  

4. **`svc-mysql.yml`**  
   - Es el nombre del archivo donde se guardará la salida.  
   - Quedará creado en el directorio actual con todo el YAML del Service `mysql8`.  

---

## 📖 Ejemplo práctico

Si ejecutas el comando, obtendrás un archivo llamado `svc-mysql.yml` que contendrá algo como esto:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql8
  namespace: default
  labels:
    app: mysql8
spec:
  type: ClusterIP
  ports:
    - port: 3306
      targetPort: 3306
      protocol: TCP
  selector:
    app: mysql8
status:
  loadBalancer: {}
```

---

## ✅ ¿Para qué sirve esto?

- **Respaldar** la configuración actual de un recurso.  
- **Editar** el YAML para hacer cambios y luego aplicarlos con:  
  ```bash
  kubectl apply -f svc-mysql.yml
  ```  
- **Versionar** la configuración en Git para control de cambios.  
- **Clonar** un recurso con otro nombre modificando el YAML.  

---

👉 En otras palabras:  
El comando está **exportando la definición YAML del Service `mysql8` y guardándola en un archivo `svc-mysql.yml`** para que puedas revisarla, editarla o reutilizarla.

---

`Crea Deployment archivo manifiesto`

## 📌 Explicación del comando
```PS
kubectl create deployment ms-usuarios   --port=8001   --image=milomilon/curso-kubernetes-usuarios:latest   --dry-run=client   -o yaml > deployment-usuarios.yaml
```
---

## 🧩 Desglose de cada parte

1. **`kubectl create deployment ms-usuarios`**  
   - Le dice a Kubernetes que cree un **Deployment** llamado **`ms-usuarios`**.  
   - Un *Deployment* administra Pods y ReplicaSets, asegurando que el número deseado de Pods estén corriendo.

---

2. **`--port=8001`**  
   - Expone el puerto `8001` en el contenedor dentro del Pod.  
   - Sirve como referencia para que otros recursos (como Services) sepan qué puerto utilizar para la comunicación.  

---

3. **`--image=milomilon/curso-kubernetes-usuarios:latest`**  
   - Define la **imagen de Docker** que usarán los contenedores del Deployment.  
   - En este caso, la imagen es:  
     ```
     milomilon/curso-kubernetes-usuarios:latest
     ```
   - `:latest` indica la **última versión disponible** de esa imagen.

---

4. **`--dry-run=client`**  
   - Simula la creación del recurso **sin aplicarlo realmente en el clúster**.  
   - Solo valida la sintaxis y genera el manifiesto.  
   - Esto es útil para generar archivos YAML antes de aplicarlos.

---

5. **`-o yaml`**  
   - Indica que la salida debe generarse en **formato YAML**, el formato estándar para definir recursos en Kubernetes.  

---

6. **`> deployment-usuarios.yaml`**  
   - Redirige la salida del comando a un archivo llamado **`deployment-usuarios.yaml`** en lugar de mostrarla en consola.  
   - El archivo contendrá la definición completa del Deployment en YAML, lista para ser editada o aplicada con:  
     ```bash
     kubectl apply -f deployment-usuarios.yaml
     ```
el resultado del manifiesto seria de la siguiente forma:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-usuarios
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ms-usuarios
  template:
    metadata:
      labels:
        app: ms-usuarios
    spec:
      containers:
      - image: milomilon/curso-kubernetes-usuarios:latest
        name: curso-kubernetes-usuarios
        ports:
        - containerPort: 8001
```

---

## ⚙️ En resumen  
Este comando **NO crea nada en el clúster**.  
Lo que hace es **generar un manifiesto YAML** para un Deployment llamado `ms-usuarios`, que:  
- Ejecuta un contenedor basado en la imagen `milomilon/curso-kubernetes-usuarios:latest`.  
- Expone el puerto `8001`.  
- Guarda ese manifiesto en un archivo llamado `deployment-usuarios.yaml`.  

Así podrás revisar o modificar el archivo antes de aplicarlo. ✅  
---

`Exportar un Service a YAML`
```PS
kubectl get service ms-usuarios -o yaml > svc-usuarios.yaml
````
    > kubectl get service ms-usuarios → Obtiene la definición del Service llamado ms-usuarios.

    > -o yaml → Muestra la salida en formato YAML.

    > svc-usuarios.yaml → Redirige la salida a un archivo llamado svc-usuarios.yaml.

👉 Útil cuando quieres guardar la configuración actual del Service en un archivo para modificarlo o versionarlo en Git.

EJEMPLO
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ms-usuarios
spec:
  ports:
    port: 8001
    protocol: TCP
    targetPort: 8001
  selector:
    app: ms-usuarios
  type: LoadBalancer
```
---

`Eliminar un Deployment directamente`
```PS
kubectl delete deployment ms-usuarios
```
   > Elimina el Deployment llamado ms-usuarios del clúster.

   > Kubernetes automáticamente eliminará los Pods que ese Deployment gestionaba.

👉 Se usa cuando ya no quieres que ese microservicio esté corriendo.

---
`Eliminar un recurso usando un archivo YAML`
```PS
kubectl delete -f .\deployment-usuarios.yaml
```
   > -f → Indica que la operación se hace en base a un archivo de manifiesto.

   > Elimina el recurso definido en deployment-usuarios.yaml (en este caso, el Deployment ms-usuarios).

👉 Útil porque asegura que borras exactamente lo que está definido en ese archivo, incluso si olvidaste el nombre.

---
`Aplicar un recurso desde un archivo YAML`
```ps
kubectl apply -f .\deployment-usuarios.yaml
```
   > apply → Crea o actualiza un recurso en el clúster.

   > -f deployment-usuarios.yaml → Usa el archivo YAML para definir cómo debe ser el recurso.

👉 Es el comando más usado en despliegues reales, porque puedes:

   > Crear el Deployment si no existe.

   > Actualizarlo (ej: cambiar la imagen o el número de réplicas) si ya existe.
---
## 📘 Comando `minikube dashboard`
```PS
minikube dashboard
```

## 🔎 Explicación

### 1. **`minikube`**
Es la herramienta que usamos para correr un clúster de Kubernetes de forma local en tu máquina (en Docker, Hyper-V, VirtualBox, etc.).

### 2. **`dashboard`**
Le indica a Minikube que queremos levantar el **Kubernetes Dashboard**, que es una interfaz gráfica (GUI) oficial de Kubernetes para administrar el clúster.

---

## Manifiesto creando deployment postgres
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres14
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres14
  template:
    metadata:
      labels:
        app: postgres14
    spec:
      containers:
        - name: postgres14
          image: postgres:14-alpine
          ports:
             - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: admin
            - name: POSTGRES_DB
              value: ms_cursos
```

## Manifiesto creando service postgres
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres14
spec:
  ports:
    - port: 5432
      protocol: TCP
      targetPort: 5432
  selector:
    app: postgres14
  type: ClusterIP
      
```

## Ver estado del cluster
```ps
PS D:\Eclipse\workspace2\curso-kubernetes> minikube status 
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
PS D:\Eclipse\workspace2\curso-kubernetes> 
```

## Manifiesto deployment cursos
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-cursos
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ms-cursos
  template:
    metadata:
      labels:
        app: ms-cursos
    spec:
      containers:
      - image: milomilon/curso-kubernetes-cursos:latest
        name: curso-kubernetes-cursos
        ports:
          - containerPort: 8002
        env:
          - name: PORT
            value: "8002"
          - name: DB_HOST
            value: postgres14:5432
          - name: DB_DATABASE
            value: ms_cursos
          - name: DB_USERNAME
            value: postgres
          - name: DB_PASSWORD
            value: admin
          - name: USUARIOS_URL
            value: "ms-usuarios:8001"
```
## Manifiesto servicio cursos
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ms-usuarios
spec:
  ports:
    port: 8001
    protocol: TCP
    targetPort: 8001
  selector:
    app: ms-usuarios
  type: LoadBalancer
```
---
# Volumes en Kubernetes

En Kubernetes, los **volumes** son una forma de darle **almacenamiento
persistente o compartido** a los contenedores dentro de un *Pod*.

-   Un **container** por sí solo guarda datos en su sistema de archivos,
    pero estos se pierden si el contenedor se reinicia o muere.\
-   Un **volume** se monta en un directorio del contenedor y permite que
    los datos persistan o se compartan entre contenedores del mismo
    Pod.\
-   Pueden ser de distintos tipos: `emptyDir` (temporal), `hostPath`
    (usa el filesystem del nodo), `persistentVolumeClaim`
    (almacenamiento persistente gestionado).

👉 En resumen: **los volumes permiten que los datos sobrevivan a
reinicios de contenedores y que sean compartidos entre ellos**.

------------------------------------------------------------------------

## Tipos más usados de Volumes

| Tipo de Volume | ¿Qué es? | Duración de los datos | Uso típico |
| --- | --- | --- | --- |
|**emptyDir**|Carpeta vacía creada en el nodo al iniciar el Pod.|Se borra cuando el Pod muere.|Archivos temporales, caché, logs que no necesitan persistir.|
|**hostPath**|Monta una carpeta del host (nodo físico/VM) dentro del Pod.|Persiste mientras el nodo exista. Si el Pod va a otro nodo → se pierde.|Pruebas locales, acceso directo a ficheros del nodo.|
|**persistentVolumeClaim (PVC)**|Solicitud de almacenamiento a un PersistentVolume (NFS, discos en la nube, etc.).|Persiste más allá de reinicios de Pods y nodos.|Bases de datos, apps que necesitan almacenamiento real y duradero.|

## Resumen

-   **emptyDir** = almacenamiento temporal dentro del Pod.
-   **hostPath** = almacenamiento ligado al nodo.
-   **PVC** = almacenamiento persistente y portable (el más usado en
    entornos productivos).

## Configurando volume para mysql

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: mysql8
  name: mysql8
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql8
  template:
    metadata:
      labels:
        app: mysql8
    spec:
      containers:
      - image: mysql:8
        name: mysql
        ports:
        - containerPort: 3306
        env:
           - name: MYSQL_ROOT_PASSWORD
             value: admin
           - name: MYSQL_DATABASE
             value: ms_usuarios
        # Desde aqui arrancamos a definir todo sobre volumes (inicio)     
        volumeMounts:
          - name: data-mysql
            mountPath: /var/lib/mysql
      volumes:
        - name: data-mysql
          hostPath:
            path: /var/lib/mysql
            type: DirectoryOrCreate
      # Desde aqui arrancamos a definir todo sobre volumes (fin)
```
## Configurando volume para postgres
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres14
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres14
  template:
    metadata:
      labels:
        app: postgres14
    spec:
      containers:
        - name: postgres14
          image: postgres:14-alpine
          ports:
             - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: admin
            - name: POSTGRES_DB
              value: ms_cursos
          volumeMounts:
            - name: data-postgres
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data-postgres
          hostPath:
            path: /var/lib/postgresql/data
            type: DirectoryOrCreate
```
## (PV) Persistent Volume
Un `PersistentVolume` `(PV)` en Kubernetes es un recurso del `clúster` que representa un bloque de almacenamiento real, independiente del ciclo de vida de los Pods.

🔑 Puntos clave:

- Es como un `“disco duro”` administrado por Kubernetes.

- No pertenece a un Pod en específico, sino al `clúster`.

- Puede estar respaldado por distintos proveedores: NFS, discos locales, AWS EBS, GCP Persistent Disk, Azure Disk, etc.

- Se usa junto con un PersistentVolumeClaim (PVC):
  - El PV ofrece el almacenamiento.
  - El PVC es la “solicitud” de un Pod para usar ese almacenamiento.

👉 En resumen:
Un PersistentVolume es un objeto de Kubernetes que define almacenamiento persistente y gestionado, pensado para que los datos sobrevivan a reinicios de Pods o incluso cuando estos se mueven entre nodos.

## Configurar DiscoDuro global (PV) y (PVC) para ms-usuarios
`PersistentVolume`
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 2Gi
  volumeMode: Filesystem
  storageClassName: standard
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /var/lib/mysql
    type: DirectoryOrCreate
```
`PersistentVolumeClaim`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  volumeName: mysql-pv
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 2Gi
  
```
`deployment mysql`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: mysql8
  name: mysql8
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql8
  template:
    metadata:
      labels:
        app: mysql8
    spec:
      containers:
      - image: mysql:8
        name: mysql
        ports:
        - containerPort: 3306
        env:
           - name: MYSQL_ROOT_PASSWORD
             value: admin
           - name: MYSQL_DATABASE
             value: ms_usuarios
        volumeMounts:
          - name: data-mysql
            mountPath: /var/lib/mysql
      volumes:
        - name: data-mysql
          # Utilizamos el reclamo para usar el disco duro del cluster
          persistentVolumeClaim:
            claimName: mysql-pvc
```
## Configurar DiscoDuro global (PV) y (PVC) para ms-cursos

`(PV)`
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 2Gi
  volumeMode: Filesystem
  storageClassName: standard
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /var/lib/postgresql/data
    type: DirectoryOrCreate
```

`(PVC)`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  volumeName: postgres-pv
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 2Gi
```

`(Deployment)`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres14
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres14
  template:
    metadata:
      labels:
        app: postgres14
    spec:
      containers:
        - name: postgres14
          image: postgres:14-alpine
          ports:
             - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: admin
            - name: POSTGRES_DB
              value: ms_cursos
          volumeMounts:
            - name: data-postgres
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data-postgres
          persistentVolumeClaim:
            claimName: postgres-pvc
```
---
# `Config Map` y `Secrets`
En Kubernetes, tanto `ConfigMap` como `Secret` son `objetos` que `sirven para inyectar` `configuraciones` en los `pods` sin necesidad de hardcodearlas en la imagen del contenedor. La diferencia clave es el nivel de sensibilidad de la información que almacenan.

## ConfigMap

- Se usa para almacenar configuración no sensible (valores como URLs, nombres de servicios, variables de entorno, flags).

- Permite desacoplar la configuración de la aplicación del código.

- Los datos se guardan en texto plano.

- Se pueden inyectar a los pods como:
  - Variables de entorno.
  - Archivos dentro de un volumen montado.
  - Parámetros de configuración de un contenedor.

```yaml
# CONFIG MAP

apiVersion: v1
kind: ConfigMap
metadata:
  name: ms-usuarios
data:
  port: "8001"
  db_host: mysql8:3306
  db_database: ms_usuarios
  username: root
  password: admin
  cursos_url: ms-cursos:8002

# Este separador indica para crear otro objeto nuevo de K8s en un mismo archivo
---

apiVersion: v1
kind: ConfigMap
metadata:
  name: ms-cursos
data:
  port: "8002"
  db_host: postgres14:5432
  db_database: ms_cursos
  username: postgres
  password: admin
  usuarios_url: ms-usuarios:8001
```
```yaml
# Referencia al config map
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: mysql8
  name: mysql8
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql8
  template:
    metadata:
      labels:
        app: mysql8
    spec:
      containers:
      - image: mysql:8
        name: mysql
        ports:
        - containerPort: 3306
        env:
           - name: MYSQL_ROOT_PASSWORD
             # Aqui comienzaa la ref al configmap
             valueFrom:
               configMapKeyRef:
                 name: ms-usuarios
                 key: password
           - name: MYSQL_DATABASE
             valueFrom:
               configMapKeyRef:
                 name: ms-usuarios
                 key: db_database
        volumeMounts:
          - name: data-mysql
            mountPath: /var/lib/mysql
      volumes:
        - name: data-mysql
          persistentVolumeClaim:
            claimName: mysql-pvc
```
```yaml
# Referencia al config map
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres14
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres14
  template:
    metadata:
      labels:
        app: postgres14
    spec:
      containers:
        - name: postgres14
          image: postgres:14-alpine
          ports:
             - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                configMapKeyRef:
                  name: ms-cursos
                  key: password
            - name: POSTGRES_DB
              valueFrom:
                configMapKeyRef:
                  name: ms-cursos
                  key: db_database
          volumeMounts:
            - name: data-postgres
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data-postgres
          persistentVolumeClaim:
            claimName: postgres-pvc
```
```yaml
# Referencia al config map
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-cursos
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ms-cursos
  template:
    metadata:
      labels:
        app: ms-cursos
    spec:
      containers:
      - image: milomilon/curso-kubernetes-cursos:latest
        name: curso-kubernetes-cursos
        ports:
          - containerPort: 8002
        env:
          - name: PORT
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: port
          - name: DB_HOST
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: db_host
          - name: DB_DATABASE
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: db_database
          - name: DB_USERNAME
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: username
          - name: DB_PASSWORD
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: password
          - name: USUARIOS_URL
            valueFrom:
              configMapKeyRef:
                name: ms-cursos
                key: usuarios_url
```
```yaml
# Referencia al config map
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-usuarios
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ms-usuarios
  template:
    metadata:
      labels:
        app: ms-usuarios
    spec:
      containers:
      - image: milomilon/curso-kubernetes-usuarios:latest
        name: curso-kubernetes-usuarios
        ports:
          - containerPort: 8001
        env:
          - name: PORT
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: port
          - name: DB_HOST
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_host
          - name: DB_DATABASE
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_database
          - name: DB_USERNAME
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: username
          - name: DB_PASSWORD
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: password
          - name: CURSOS_URL
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: cursos_url
```

## Secret

- Se usa para almacenar información sensible como contraseñas, tokens, certificados, llaves privadas.

- Almacena los datos en base64 (ojo ⚠️: esto no es encriptación, solo codificación).

- Kubernetes puede configurarse para que los secrets estén encriptados en etcd (dependiendo de la seguridad del clúster).

- Igual que los ConfigMaps, se pueden inyectar como:
  - Variables de entorno.
  - Archivos montados en volúmenes.

Para ver los secrets
```ps
PS D:\Eclipse\workspace2\curso-kubernetes> kubectl get secrets 
NAME          TYPE     DATA   AGE
ms-cursos     Opaque   2      11m
ms-usuarios   Opaque   2      11m
PS D:\Eclipse\workspace2\curso-kubernetes> 
```
Archivo ejemplo y un ejemplo de su implementacion
```yaml
# Secrets
apiVersion: v1
kind: Secret
metadata:
  name: ms-usuarios
type: Opaque
data:
  username: cm9vdA== # codeificado en base64
  password: YWRtaW4=

---
# Secrets
apiVersion: v1
kind: Secret
metadata:
  name: ms-cursos
type: Opaque
data:
  username: cG9zdGdyZXM=
  password: YWRtaW4=
```
```yaml
#Aplicacion del secret
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-usuarios
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ms-usuarios
  template:
    metadata:
      labels:
        app: ms-usuarios
    spec:
      containers:
      - image: milomilon/curso-kubernetes-usuarios:latest
        name: curso-kubernetes-usuarios
        ports:
          - containerPort: 8001
        env:
          - name: PORT
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: port
          - name: DB_HOST
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_host
          - name: DB_DATABASE
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_database
          - name: DB_USERNAME
            valueFrom:
              secretKeyRef: # Aqui aplicamos el secret
                name: ms-usuarios
                key: username
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef: # Aqui aplicamos el secret
                name: ms-usuarios
                key: password
          - name: CURSOS_URL
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: cursos_url
```

---

# Spring Cloud Kubernetes

Esta sesion se centra en integrar `K8s` con spring cloud, crear servidor de descubrimientos de `microservicios`, `API Gateway` , `LoadBalancer`, Configuraciones de manera mas simple, etc.

Para la comunicacion:

# Explicación del comando Kubernetes

## Comando
```PS
kubectl create clusterrolebinding default-admin --clusterrole=cluster-admin --serviceaccount=default:default
```

## Desglose

- **`kubectl create clusterrolebinding admin`**  
  Crea un objeto `ClusterRoleBinding` llamado **admin**.  
  Un `ClusterRoleBinding` se usa para otorgar permisos a usuarios, grupos o *service accounts* a nivel de **clúster**.

- **`--clusterrole=cluster-admin`**  
  Asocia el rol `cluster-admin`.  
  Este rol tiene **todos los permisos sobre el clúster**, equivalente a ser **root** en Kubernetes.

- **`--serviceaccount=default:default`**  
  Aplica esos permisos a la *service account* llamada `default` dentro del *namespace* `default`.  
  Esa cuenta es la que usan los *Pods* cuando no se especifica una service account distinta.

## Resumen
Este comando le da **permisos de administrador total sobre todo el clúster** a la *service account* `default` del namespace `default`.

## ⚠️ Advertencia de seguridad
- Esto es **muy inseguro** en entornos productivos.  
- La *service account* `default` es utilizada por cualquier pod que no tenga definida otra cuenta, lo que significa que **cualquier pod tendría permisos de administrador** sobre el clúster.  

## Recomendación
En producción, lo correcto es:  
- Crear una *service account* dedicada.  
- Asignarle únicamente los permisos **mínimos necesarios** (principio de menor privilegio).

## Visualizacion LoadBalancer

Ver a que pod se le hace la consulta:

Configuramos el `yaml` con las variables de entrono por defecto que traen esa info en el deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-usuarios
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ms-usuarios
  template:
    metadata:
      labels:
        app: ms-usuarios
    spec:
      containers:
      - image: milomilon/curso-kubernetes-usuarios:latest
        name: curso-kubernetes-usuarios
        ports:
          - containerPort: 8001
        env:
          # Variables de entorno nuevas
          - name: MY_POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          # Variables de entorno nuevas      
          - name: MY_POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
          - name: PORT
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: port
          - name: DB_HOST
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_host
          - name: DB_DATABASE
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_database
          - name: DB_USERNAME
            valueFrom:
              secretKeyRef:
                name: ms-usuarios
                key: username
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: ms-usuarios
                key: password
          - name: CURSOS_URL
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: cursos_url
```
Luego hacemos un cambio en el codigo para pasar la `variable de entrono` al codigo eje;
```java
  .
  .
  .

  @Autowired
	private Environment env;

  @GetMapping("/all-info-pod")
	public ResponseEntity<?> findAllAddInfoPod() {
		Map<String, Object> body = new HashMap<String, Object>();
		body.put("users", service.findAll());
		body.put("pod_info", String.format("pod_name: %s, pod_ip: %s", env.getProperty("MY_POD_NAME"), env.getProperty("MY_POD_IP")));
		return ResponseEntity.ok(body);
	}

  .
  .
  .
```
construimos la imagen, la subimos al `dockerhub`, y luego aplicamos los cambios al `deployment` de `ms-usuarios` para tener lo nuevo.
```PS
PS D:\Eclipse\workspace2\curso-kubernetes> kubectl apply -f .\deployment-usuarios.yaml
```
Luego en el postman podremos ver la info del pod y su ip.
```json
{
    "pod_info": "pod_name: ms-usuarios-65b4cffd86-sgkh2, pod_ip: 10.244.0.209",
    "users": [
        {
            "id": 1,
            "nombre": "Laura",
            "email": "larana@gmail.con",
            "password": "1234"
        },
        {
            "id": 2,
            "nombre": "Juan Camilo",
            "email": "milomilon@gmail.con",
            "password": "1234"
        },
        {
            "id": 3,
            "nombre": "Julian",
            "email": "julian@gmail.com",
            "password": "1234"
        }
    ]
}
```

## Pasar o sobreescribir informacion del archivo application.porperties desde el Configmap

Agregar configuracion para que detecte la variable setteada desde el configmap en el `application.properties`
```properties
#Poder Colocar datos desde el configmap, aca en el application properties
spring.config.import=kubernetes:
```
llamar la varaible desde el codigo java, ejemplo:
```java
	@Autowired
	private Environment env;

  @GetMapping("/all-info-pod")
	public ResponseEntity<?> findAllAddInfoPod() {
		Map<String, Object> body = new HashMap<String, Object>();
		body.put("users", service.findAll());
		body.put("pod_info", String.format("pod_name: %s, pod_ip: %s", env.getProperty("MY_POD_NAME"), env.getProperty("MY_POD_IP")));
    // la llamamos
		body.put("texto", env.getProperty("config.texto"));
		return ResponseEntity.ok(body);
	}
```
y en el configmap colocamos lo siguiente:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ms-usuarios
data:
  port: "8001"
  db_host: mysql8:3306
  db_database: ms_usuarios
#  username: root
#  password: admin
  cursos_url: ms-cursos:8002
  
  # Spring Cloud en ConfigMap
  ms-usuarios.yaml: |-
    config:
      texto: Configurando ambiente por defecto
```
y en deployment de susuarios colocar
```yaml
          - name: MY_POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: MY_POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
```
## `Perfiles` Capacidad de poder pasar diferente Info para crear diferentes ambientes
Practicidad de poder crear diferentes ambientes Como lo hacemos?

- Modificar en el `application.properties` lo siguiente:
```properties
spring.application.name=ms-usuarios
#Poder Colocar datos desde el configmap, aca en el application properties
spring.config.import=kubernetes:
#activar perfiles para el proyecto, default "dev"
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
```
- Luego defino embebidos los perfiles
```yaml
#Config map ms-usuarios
apiVersion: v1
kind: ConfigMap
metadata:
  name: ms-usuarios
data:
  port: "8001"
  db_host: mysql8:3306
  db_database: ms_usuarios
#  username: root
#  password: admin
  cursos_url: ms-cursos:8002
  
  # Spring Cloud en ConfigMap
  ms-usuarios.yaml: |-
    config:
      texto: Configurando ambiente por defecto
    ---
    spring:
      config:
        activate:
          on-profile: dev
    config:
      texto: Configuración de desarrollo
    ---
    spring:
      config:
        activate:
          on-profile: prod
    config:
      texto: Configuración de producción  
---

apiVersion: v1
kind: ConfigMap
metadata:
  name: ms-cursos
data:
  port: "8002"
  db_host: postgres14:5432
  db_database: ms_cursos
#  username: postgres
#  password: admin
  usuarios_url: ms-usuarios:8001
```
- Y en el `deployment` de este mismo microservicio agregamos la variable env para poder ser dinamico y pasar de ambiente a ambiente:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-usuarios
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ms-usuarios
  template:
    metadata:
      labels:
        app: ms-usuarios
    spec:
      containers:
      - image: milomilon/curso-kubernetes-usuarios:latest
        name: curso-kubernetes-usuarios
        ports:
          - containerPort: 8001
        env:
          - name: MY_POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: MY_POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
          - name: PORT
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: port
          - name: DB_HOST
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_host
          - name: DB_DATABASE
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: db_database
          - name: DB_USERNAME
            valueFrom:
              secretKeyRef:
                name: ms-usuarios
                key: username
          - name: DB_PASSWORD
            valueFrom:
              secretKeyRef:
                name: ms-usuarios
                key: password
          - name: CURSOS_URL
            valueFrom:
              configMapKeyRef:
                name: ms-usuarios
                key: cursos_url
          # activamos el perfil dev      
          - name: SPRING_PROFILES_ACTIVE
            value: dev
```

`Ojo`, obviamente debemos aplicar commandos como: `kubectl apply ...`, `kubectl delete ...` o incluso volver a generar imagenes de `docker` y empujarlas para que el deploymente detecte la nueva version.

# Liveness y Readiness

`Sondeos` para ver el estado o la salud de los micros, o lista para recibir o aceptar el trafico.

Instalacion de los sondeos:

1. Agregar la dependencia:
```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>
```
2. Luego establecer en el archivo `application.properties` las siguientes configuraciones:
```properties
management.endpoints.web.exposure.include=*
management.endpoints.health.show-details=always
management.endpoints.health.probes.enabled=true
management.health.livenessstate.enabled=true
management.health.readinessstate.enabled=true
```
3. Despues en el `deployment` del micro colocar lo siguiente al mismo nivel de `env:`
```yaml
livenessProbe:                  # Verifica si el contenedor sigue "vivo"; si falla, Kubernetes reinicia el pod.
  httpGet:                      # Define que la comprobación se hará con una petición HTTP GET.
    path: /actuator/health/liveness   # Endpoint al que Kubernetes hará la petición para validar la vida del contenedor.
    port: 8001                  # Puerto del contenedor donde se expondrá el endpoint.
    scheme: HTTP                # Protocolo de la petición (HTTP o HTTPS).
  initialDelaySeconds: 10       # Tiempo a esperar después de iniciar el contenedor antes de la primera comprobación.
  periodSeconds: 30             # Frecuencia (en segundos) con que Kubernetes repetirá la comprobación.
  timeoutSeconds: 10            # Tiempo máximo (en segundos) para que el endpoint responda antes de marcar fallo.

readinessProbe:                 # Verifica si el contenedor está listo para recibir tráfico.
  httpGet:                      # Igual que arriba, será una petición HTTP GET.
    path: /actuator/health/readiness # Endpoint usado para validar la disponibilidad del servicio.
    port: 8001                  # Puerto interno del contenedor a consultar.
    scheme: HTTP                # Protocolo HTTP de la petición.
  initialDelaySeconds: 5        # Tiempo inicial antes de empezar las comprobaciones de readiness.
  periodSeconds: 20             # Intervalo en segundos entre cada comprobación.
  timeoutSeconds: 10            # Tiempo máximo que Kubernetes espera la respuesta antes de marcar fallo.
```
en las rutas especificadas encontraras info valiosa del estado del pod
> `Recordar`, que debemos construir la imagen subirla y aplicar los nuevos cambios al deployment.

# Agregar recursos a los `POD's` CPU, memory

Los `resources` en un Deployment de Kubernetes sirven para `definir los límites y solicitudes de CPU y memoria` que tendrá cada contenedor.

```yaml
resources:                       # Bloque donde defines el consumo de recursos del contenedor
  requests:                      # Valores mínimos garantizados para el contenedor
    memory: "256Mi"              # Reserva 256 MB de memoria RAM como mínimo
    cpu: "200m"                  # Reserva 0.2 CPU (200 milicores) como mínimo
  limits:                        # Valores máximos permitidos para el contenedor
    memory: "400Mi"              # El contenedor no podrá usar más de 400 MB de RAM; si supera, será OOMKilled
    cpu: "350m"                  # El contenedor no podrá usar más de 0.35 CPU; si intenta más, Kubernetes lo limita (throttling)

```

`resources` → bloque donde defines las reglas de consumo de recursos para el contenedor.

`requests` → lo mínimo garantizado para el contenedor:

`memory`: cantidad mínima de RAM que se reserva (ej. 512Mi = 512 megabytes).

`cpu`: cantidad mínima de CPU (ej. 250m = 0.25 de un núcleo).

`Kubernetes usará esto para decidir en qué nodo puede programar tu pod (scheduling).`

`limits` → el máximo permitido para el contenedor:

`memory`: si el contenedor pasa este límite, será matado por OOMKilled (Out of Memory).

`cpu`: si intenta usar más CPU de lo permitido, Kubernetes lo estrangulará (throttling), o sea, lo limitará.

# 🎯 Propósito de usar `resources` en Kubernetes

Definir `resources` en un Deployment tiene varios beneficios importantes:

1. **Evitar consumo excesivo**  
   - Impide que un Pod use más memoria o CPU de lo permitido.  
   - Protege al clúster de que un servicio afecte el rendimiento de otros.

2. **Garantizar calidad de servicio (QoS)**  
   - `requests`: indica los **recursos mínimos garantizados** para el contenedor.  
   - `limits`: establece los **máximos permitidos**.  
   - Kubernetes puede priorizar Pods en caso de presión de recursos.

3. **Ayudar al scheduler**  
   - Con los `requests`, Kubernetes sabe cuántos recursos necesita cada Pod.  
   - Así puede ubicarlos en el nodo adecuado donde haya capacidad disponible.

4. **Optimizar costos en la nube**  
   - En clústeres administrados (GKE, EKS, AKS), ayuda a controlar mejor cuánto pide y cuánto usa cada microservicio.  
   - Permite aprovechar mejor los nodos y evitar pagar por recursos ociosos.

# Spring Cloud Service
Es una puerta de enlace de acceso centralizado, puede manejar filtros para nuestros accesos hacia nuestros micros, balanceador de cargas, enrutamiento dinamico, permite extender funcionalidades, etc.


Crear un `API-GATEWAY` pasos:

- En el `pom` definir el group id , artifactId y version del pom padre.
```xml
  <parent>
    <groupId>com.mermachine.ms</groupId>
    <artifactId>curso-kubernetes</artifactId>
    <version>0.0.1-SNAPSHOT</version>
  </parent>
  <groupId>com.mrmachine.ms.gateway</groupId>
  <artifactId>ms-gateway</artifactId>
```
Ademas agregar que el properties coincida con la version que usamos del Spring
```xml
  <properties>
		<java.version>17</java.version>
		<spring-cloud.version>2024.0.1</spring-cloud.version>
	</properties>
```
Dependencias necesarias

```xml
    <dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-kubernetes-client</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-kubernetes-client-loadbalancer</artifactId>
		</dependency>
```

activar la visibilidad que somos un cliente de kubernetes
```java
@EnableDiscoveryClient
@SpringBootApplication
public class MsGatewayApplication {

	public static void main(String[] args) {
		SpringApplication.run(MsGatewayApplication.class, args);
	}

}
```

# Kubernetes Security JWT con OAuth 2.1

> SE INTENTO PONER EN PRACTICA PERO NO DOY RESULTADO

Poder agregar seguridad a nuestros microservicios, crear un servidor de autorizacion.

Crea un nuevo proyecto con las siguientes dependencias:
```xml
	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-kubernetes-client</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-oauth2-authorization-server</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-kubernetes-client-loadbalancer</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>io.projectreactor</groupId>
			<artifactId>reactor-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-test</artifactId>
			<scope>test</scope>
		</dependency>

	</dependencies>
	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
```

Definimos el archivo de configuracion de seguridad:

```Java
package com.mrmachine.ms.auth;

import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.interfaces.RSAPrivateKey;
import java.security.interfaces.RSAPublicKey;
import java.util.UUID;

import com.nimbusds.jose.jwk.JWKSet;
import com.nimbusds.jose.jwk.RSAKey;
import com.nimbusds.jose.jwk.source.ImmutableJWKSet;
import com.nimbusds.jose.jwk.source.JWKSource;
import com.nimbusds.jose.proc.SecurityContext;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;
import org.springframework.http.MediaType;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.oauth2.core.AuthorizationGrantType;
import org.springframework.security.oauth2.core.ClientAuthenticationMethod;
import org.springframework.security.oauth2.core.oidc.OidcScopes;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.server.authorization.client.InMemoryRegisteredClientRepository;
import org.springframework.security.oauth2.server.authorization.client.RegisteredClient;
import org.springframework.security.oauth2.server.authorization.client.RegisteredClientRepository;
import org.springframework.security.oauth2.server.authorization.config.annotation.web.configuration.OAuth2AuthorizationServerConfiguration;
import org.springframework.security.oauth2.server.authorization.config.annotation.web.configurers.OAuth2AuthorizationServerConfigurer;
import org.springframework.security.oauth2.server.authorization.settings.AuthorizationServerSettings;
import org.springframework.security.oauth2.server.authorization.settings.ClientSettings;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.LoginUrlAuthenticationEntryPoint;
import org.springframework.security.web.util.matcher.MediaTypeRequestMatcher;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

	@Bean
	@Order(1)
	public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
		
		OAuth2AuthorizationServerConfigurer authorizationServerConfigurer = 
				OAuth2AuthorizationServerConfigurer.authorizationServer();

		http
			.securityMatcher(authorizationServerConfigurer.getEndpointsMatcher())
			.with(authorizationServerConfigurer, (authorizationServer) -> authorizationServer.oidc(Customizer.withDefaults()) // Enable OpenID Connect
			// 1.0
		)
		.authorizeHttpRequests((authorize) -> authorize.anyRequest().authenticated())
		// Redirect to the login page when not authenticated from the
		// authorization endpoint
		.exceptionHandling((exceptions) -> exceptions
				.defaultAuthenticationEntryPointFor(new LoginUrlAuthenticationEntryPoint("/login"), new MediaTypeRequestMatcher(MediaType.TEXT_HTML))
		);

		return http.build();
	}

	@Bean
	@Order(2)
	public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
		http.authorizeHttpRequests((authorize) -> authorize.anyRequest().authenticated())
				// Form login handles the redirect to the login page from the
				// authorization server filter chain
				.formLogin(Customizer.withDefaults());

		return http.build();
	}

	@Bean
	public UserDetailsService userDetailsService() {
		UserDetails userDetails = User
				.withDefaultPasswordEncoder()
				.username("admin")
				.password("12345")
				.roles("USER")
				.build();

		return new InMemoryUserDetailsManager(userDetails);
	}

	@Bean
	public RegisteredClientRepository registeredClientRepository() {
		RegisteredClient oidcClient = RegisteredClient
				.withId(UUID.randomUUID().toString())
				.clientId("usuarios-client")
				.clientSecret("{noop}12345").clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
				.authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
				.authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
				.redirectUri("http://127.0.0.1:8001/login/oauth2/code/ms-usuarios-client")
				.redirectUri("http://127.0.0.1:8001/authorized")
				.postLogoutRedirectUri("http://127.0.0.1:8001/")
				.scope(OidcScopes.OPENID)
				.scope(OidcScopes.PROFILE)
				.scope("read")
				.scope("write")
				.clientSettings(ClientSettings.builder().requireAuthorizationConsent(true).build()).build();

		return new InMemoryRegisteredClientRepository(oidcClient);
	}

	@Bean
	public JWKSource<SecurityContext> jwkSource() {
		KeyPair keyPair = generateRsaKey();
		RSAPublicKey publicKey = (RSAPublicKey) keyPair.getPublic();
		RSAPrivateKey privateKey = (RSAPrivateKey) keyPair.getPrivate();
		RSAKey rsaKey = new RSAKey.Builder(publicKey).privateKey(privateKey).keyID(UUID.randomUUID().toString())
				.build();
		JWKSet jwkSet = new JWKSet(rsaKey);
		return new ImmutableJWKSet<>(jwkSet);
	}

	private static KeyPair generateRsaKey() {
		KeyPair keyPair;
		try {
			KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
			keyPairGenerator.initialize(2048);
			keyPair = keyPairGenerator.generateKeyPair();
		} catch (Exception ex) {
			throw new IllegalStateException(ex);
		}
		return keyPair;
	}

	@Bean
	public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
		return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
	}

	@Bean
	public AuthorizationServerSettings authorizationServerSettings() {
		return AuthorizationServerSettings.builder().build();
	}

}
```


Agreagamos seguridad al microservicio que necesite la seguridad, debemos agregar estas 2 dependencias:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
		</dependency
```

Agreagamos la seguridad archivo de configuracion al micro en cuestion

```java
package com.mrmachine.usuarios;

import static org.springframework.security.config.Customizer.withDefaults;

import org.springframework.context.annotation.Bean;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
		return http
                .authorizeHttpRequests(requests -> requests
                		.requestMatchers("/authorized").permitAll()
                		.requestMatchers(HttpMethod.GET, "/all-info-pod", "/", "/{id}").hasAnyAuthority("SCOPE_read", "SCOPE_write")
                		.requestMatchers(HttpMethod.POST, "/").hasAuthority("SCOPE_write")
                		.requestMatchers(HttpMethod.PUT, "/{id}").hasAuthority("SCOPE_write")
                		.requestMatchers(HttpMethod.DELETE, "/{id}").hasAuthority("SCOPE_write")
                		.anyRequest()
                		.authenticated()
                )
                .sessionManagement(management -> management
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .oauth2Login(oauth2Login -> oauth2Login.loginPage("/oauth2/authorization/ms-usuarios-client"))
                .oauth2Client(withDefaults())
                .oauth2ResourceServer(oAuth2 -> oAuth2.jwt(withDefaults()))
                .build();
	}
}
```

En el microservicio que necesitamos aplicarle la seguridad definimos un archivo manifiesto `application.yaml`

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${LB_AUTH_ISSUER_URI:http://127.0.0.1:9000}
      client:
        registration:
          ms-usuarios-client:
            provider: spring
            client-id: usuarios-client
            client-secret: 12345
            authorization-grant-type: authroization_code
            redirect-uri: ${LB_USUARIOS_URI:http://127.0.0.1:8001/authorized}
            scope: read
            client-name: ms-usuarios-client
        provider:
          spring:
            issuer-uri: ${LB_AUTH_ISSUER_URI:http://127.0.0.1:9000}
```

