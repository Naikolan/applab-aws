# applab-aws
Kubernetes

1. Conceptos fundamentales

Pod

Es la unidad más pequeña que se puede desplegar y administrar en Kubernetes. Un Pod puede contener uno o más contenedores que comparten recursos, como almacenamiento y red.

ReplicaSet: Mantiene un conjunto estable de Pods de réplica en ejecución, asegurando que exista la cantidad deseada.

Deployment: Proporciona actualizaciones declarativas para Pods y ReplicaSets, permitiendo administrar despliegues, actualizaciones y rollbacks.

La documentación de Kubernetes recomienda administrar ReplicaSets a través de Deployments.

Service : Un Service expone una aplicación detrás de un único punto de acceso estable, permitiendo la comunicación con los Pods.

Tipos principales:

ClusterIP: Es el tipo predeterminado. Solo es accesible desde dentro del clúster.

LoadBalancer: Utiliza un balanceador de carga externo para exponer el servicio.

Ingress y Gateway

Ingress: Permite enrutar tráfico HTTP y HTTPS desde fuera del clúster hacia los servicios internos, utilizando reglas de enrutamiento.

Gateway API: Es una alternativa más moderna que permite gestionar tráfico y enrutamiento avanzado.

La API de Ingress está congelada por el proyecto Kubernetes, que recomienda considerar Gateway API para nuevas implementaciones.

ConfigMap y Secret

ConfigMap: Almacena configuración no confidencial mediante pares clave-valor.

Secret: Almacena pequeñas cantidades de información confidencial, como contraseñas, tokens o claves.

Namespace

Un Namespace permite aislar y organizar grupos de recursos dentro de un mismo clúster.

Los nombres de los recursos deben ser únicos dentro de un Namespace, pero pueden repetirse en diferentes Namespaces.

2. Comandos de Kubernetes (kubectl)

2.1 Clúster y contexto

Comando

Descripción

kubectl version : Muestra las versiones del cliente y del servidor.

kubectl cluster-info : Muestra información del plano de control y servicios del clúster.

kubectl config get-contexts : Lista los contextos disponibles en kubeconfig.

kubectl config use-context <contexto> : Cambia al contexto indicado.

kubectl config set-context --current --namespace <namespace> : Cambia el Namespace por defecto del contexto actual.

kubectl get nodes : Lista los nodos del clúster y su estado.

2.2 Gestión de recursos

Comando

Descripción

kubectl get <recurso> : Lista recursos, como Pods, Deployments, Services y Namespaces.

kubectl get <recurso> -A : Lista recursos de todos los Namespaces.

kubectl get <recurso> -o wide : Muestra información adicional de los recursos.

kubectl get <recurso> -o yaml : Muestra los recursos en formato YAML.

kubectl apply -f <archivo.yaml> : Crea o actualiza recursos declarados en un manifiesto.

kubectl create <recurso> <nombre> : Crea un recurso de forma imperativa.

kubectl edit <recurso> <nombre> : Edita directamente la configuración de un recurso.

kubectl delete <recurso> <nombre> : Elimina un recurso específico.

kubectl delete -f <archivo.yaml> : Elimina los recursos definidos en un manifiesto.