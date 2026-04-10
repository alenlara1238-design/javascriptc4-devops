# Introducción a Kubernetes

## 1. Definición de Kubernetes

Kubernetes es una plataforma de orquestación de contenedores que permite gestionar aplicaciones de forma automática.

Permite:
- Desplegar aplicaciones
- Escalarlas
- Mantenerlas activas
- Recuperarlas en caso de fallo

Idea clave:
Kubernetes administra sistemas, no ejecuta directamente el código de la aplicación.

---

## 2. Conceptos clave

### Pod
Unidad mínima de ejecución en Kubernetes. Contiene uno o varios contenedores.

### Deployment
Recurso que administra Pods. Garantiza que siempre haya el número deseado de instancias ejecutándose.

### Service
Permite exponer la aplicación y acceder a los Pods mediante una dirección estable.

### Scaling
Capacidad de aumentar o disminuir el número de instancias de la aplicación.

---

## 3. Uso de Docker Desktop y concepto de cluster

Docker Desktop permite ejecutar Kubernetes de forma local.

Un cluster es un conjunto de máquinas (nodos) donde se ejecutan aplicaciones.

En este caso, Docker Desktop simula un cluster en la máquina local.

---

## 4. Crear el cluster

En Docker Desktop:
- Ir a Settings
- Activar Kubernetes
- Esperar a que el sistema inicie

---

## 5. Verificación de Kubernetes

Comando:

kubectl get nodes

Si aparece al menos un nodo, Kubernetes está funcionando correctamente.

---

## 6. Construir la imagen Docker

Comando:

docker build -t mi-app-node .

Esto crea una imagen de la aplicación.

---

## 7. Crear Deployment (archivo YAML)

Un archivo YAML describe el estado deseado del sistema.

No es código que se ejecuta paso a paso, sino una declaración de cómo debe estar configurado el sistema.

---

## 8. Aplicar el Deployment

Comando:

kubectl apply -f deployment.yaml

Kubernetes crea los Pods automáticamente.

---

## 9. Observar el sistema

Comando:

kubectl describe pod <nombre-del-pod>

Este comando muestra:
- Imagen utilizada
- Estado del contenedor
- Eventos
- Configuración interna

Permite entender qué está ocurriendo dentro del sistema.

---

## 10. Exponer la aplicación con un Service

Los Pods no son accesibles directamente desde el navegador.

Se necesita un Service para exponer la aplicación.

---

## 11. Archivo service.yaml
```text
apiVersion: v1
kind: Service
metadata:
  name: mi-service
spec:
  type: NodePort
  selector:
    app: mi-app
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30007
````
---

## 12. Aplicar el Service

Comando:

kubectl apply -f service.yaml

---

## 13. Verificar el Service

Comando:


kubectl get services

---

## 14. Acceder desde el navegador

Usando Docker Desktop:

http://localhost:30007

---

## 15. Ejercicio práctico

Refrescar la página varias veces.

Modificar el código para mostrar el hostname:

const os = require("os");

app.get("/", (req, res) => {
  res.send(`Hola desde ${os.hostname()}`);
});

---

## 16. Balanceo de carga

Kubernetes distribuye las peticiones entre múltiples Pods.

Cada solicitud puede ser atendida por una instancia diferente.

En Kubernetes, el balanceo de carga (Load Balancing) es el mecanismo que distribuye el tráfico de red de forma equitativa entre todos los Pods (instancias de tu aplicación) que están disponibles para trabajar.

Siguiendo con tu ejemplo del service.yaml, el balanceador es la "inteligencia" que decide a qué réplica de tu app enviar la petición que llega al port: 80.

---

## 17. Mini experimento

Comando:

kubectl delete pod uno-de-los-pods

Abre una terminal y ejecuta kubectl get pods -w.

En otra terminal, ejecuta el borrado: kubectl delete pod <nombre>.

Vuelve a la primera terminal: verás cómo el estado del Pod viejo cambia a Terminating y, casi al instante, aparece una línea nueva con un Pod en estado Pending y luego Running.

Resultado:
- El Pod se elimina
- Kubernetes detecta que falta uno
- Se crea automáticamente un nuevo Pod

El sistema se autocorrige.

---

## 18. Escalar en vivo

Modificar replicas en deployment.yaml:

replicas: 5

Aplicar cambios:

kubectl apply -f deployment.yaml

Verificar:

kubectl get pods

Kubernetes crea nuevas instancias automáticamente.

---

## Documentación oficial

Sitio oficial de Kubernetes:

https://kubernetes.io/docs/

