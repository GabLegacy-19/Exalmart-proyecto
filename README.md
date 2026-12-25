# Exalmar Cloud

Laboratorio académico de **Servicios Cloud** para una operación pesquera en Chimbote coordinada desde Lima. El proyecto integra aplicaciones empresariales, análisis, procesamiento distribuido, segmentación de red y prácticas de operación sobre un clúster **k3s**.

Los datos utilizados son ficticios y la sede remota, los nodos, las VM y los servicios se simulan o despliegan dentro del laboratorio.

<div align="center">

[![License: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s-326CE5?logo=kubernetes&logoColor=white)](https://k3s.io/)
[![Docker](https://img.shields.io/badge/Contenedores-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Orquestación-Docker_Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![PostgreSQL](https://img.shields.io/badge/Base_de_datos-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Spark](https://img.shields.io/badge/Procesamiento-Apache_Spark-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Terraform](https://img.shields.io/badge/IaC-Terraform-844FBA?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Configuración-Ansible-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)

</div>

## Contenido

- [Arquitectura del laboratorio](#arquitectura-del-laboratorio)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Complejidad del proyecto](#complejidad-del-proyecto)
- [Reproducción por etapas](#reproducción-por-etapas)
- [Comprobación rápida](#comprobación-rápida)
- [Seguridad y buenas prácticas](#seguridad-y-buenas-prácticas)
- [Licencia](#licencia)

## Arquitectura del laboratorio

![Topología de red de Exalmar](Documents/TOPOLOGIA.png)

La infraestructura se organiza en tres zonas principales:

| Zona | Red | Componentes principales |
|---|---:|---|
| Gestión | `10.44.10.0/24` | OPNsense, administración del laboratorio y accesos internos |
| Servicios | `10.44.20.0/24` | Control k3s, workers, MetalLB, Traefik, Odoo, Metabase y carga |
| Datos | `10.44.30.0/24` | Pesaje, PostgreSQL, MariaDB y almacenamiento local |

- **Sede Lima simulada:** cliente WireGuard en Windows con el endpoint local `127.0.0.1:51824`; túnel hacia `10.44.40.0/24`.
- **OPNsense:** funciona como router, firewall y punto de entrada del túnel.
- **Clúster k3s:** un nodo Control y dos Workers administrados por Tailscale.
- **Aplicaciones:** Odoo se ejecuta sobre PostgreSQL y Metabase utiliza PostgreSQL como fuente de datos.
- **Pesaje:** prototipo independiente desplegado en una VM del laboratorio con PHP y MariaDB.
- **Acceso:** Traefik publica los servicios; MetalLB entrega balanceo de carga dentro de la red.
- **Observabilidad:** Grafana, Loki, Alloy y Prometheus supervisan servicios y recursos.

### Arquitectura lógica

```mermaid
flowchart LR
    Windows["Cliente WireGuard<br/>Windows"] -->|10.44.40.0/24| OPN["OPNsense<br/>Router y firewall"]
    OPN --> Control["Control k3s"]
    OPN --> VLAN10["VLAN 10<br/>Gestión"]
    OPN --> VLAN20["VLAN 20<br/>Servicios"]
    OPN --> VLAN30["VLAN 30<br/>Datos"]

    Control --> Worker1["Worker 1"]
    Control --> Worker2["Worker 2"]

    VLAN20 --> Odoo["Odoo"]
    Odoo --> PostgreSQL["PostgreSQL"]
    VLAN20 --> Metabase["Metabase"]
    Metabase --> PostgreSQL
    VLAN30 --> Pesaje["Pesaje<br/>PHP + MariaDB"]
```

## Tecnologías utilizadas

### Plataforma e infraestructura

| Tecnología | Uso en el proyecto |
|---|---|
| VirtualBox | Creación de VM para Control, workers y servicios auxiliares |
| Ubuntu/Linux | Sistema operativo de las VM y los scripts de operación |
| k3s y Kubernetes | Orquestación de contenedores y despliegue por manifiestos |
| Docker y Docker Compose | Contenerización y ejecución local |
| OPNsense y WireGuard | Segmentación, firewall y conexión VPN |
| Tailscale | Comunicación privada entre los nodos del laboratorio |
| MetalLB y Traefik | Balanceo de carga e ingress |
| Terraform y Ansible | Aprovisionamiento y configuración de infraestructura |

### Aplicaciones y datos

| Tecnología | Uso en el proyecto |
|---|---|
| Odoo | Gestión operativa de la operación pesquera |
| PostgreSQL | Base de datos principal de Odoo y analítica |
| Metabase | Consultas y visualización de datos |
| PHP | Prototipo de interfaz de Pesaje |
| MariaDB | Persistencia del prototipo de Pesaje |
| Python y Apache Spark | Generación de datos y procesamiento distribuido |
| k6 | Pruebas de carga y rendimiento |

### DevOps y operación

| Tecnología | Uso en el proyecto |
|---|---|
| Gitea y Gitea Actions | Registro de imágenes y automatización de despliegues |
| Rancher | Administración visual del clúster |
| Helm | Instalación y gestión de herramientas de observabilidad |
| Grafana, Loki y Alloy | Métricas, tableros y recolección de logs |
| Prometheus | Métricas y alertas del entorno |
| Keycloak | Piloto de identidad y autenticación |
| MinIO | Almacenamiento compatible con S3 para analítica y respaldos |
| Velero | Copias de seguridad y restauración de recursos |
| Bash | Automatización de instalación, pruebas y operación |

## Complejidad del proyecto

El proyecto tiene una complejidad **alta**, principalmente por integrar infraestructura, red, aplicaciones y operación en un entorno distribuido.

- **Infraestructura:** tres VLAN, routing, firewall, VPN, múltiples VM y balanceo interno.
- **Orquestación:** clúster k3s con namespaces, Secrets, PVC, HPA, PDB y sondas.
- **Datos:** PostgreSQL, MariaDB, persistencia por volúmenes y restauración controlada.
- **Procesamiento:** comparación entre ejecución secuencial en Python y Apache Spark.
- **Automatización:** Terraform, Ansible, scripts Bash y pipeline en Gitea.
- **Operación:** monitoreo, escalabilidad, pruebas de carga, resiliencia y respaldos.
- **Nivel recomendado de preparación:** intermedio-avanzado. La instalación completa requiere conocimientos de Linux, redes, contenedores y Kubernetes.

## Reproducción por etapas

### 1. Preparar el entorno

1. Prepara VirtualBox, las VM Linux de Control y los dos workers. Usa OPNsense y la VM de Pesaje para reproducir la segmentación.
2. Configura la comunicación privada entre nodos, el acceso a Internet y el túnel VPN.
3. Copia las plantillas `.env.example` a `.env` donde corresponda y crea credenciales locales.
4. En k3s, prepara los Secrets de cada namespace y configura el registro de Gitea si se utiliza el pipeline.
5. Sigue el orden de las fases y verifica cada bloque antes de continuar.

### 2. Ejecutar cada fase

| Fase | Punto de entrada | Evidencia |
|---|---|---|
| 1. Diagnóstico | Inventario, supuestos y diseño base | Alcance y preparación del hipervisor |
| 2. Contenedores y clúster | `docker-compose.yml`, `odoo/`, `metabase/`, `k8s/` | Nodos Ready, servicios y volúmenes |
| 3. Procesamiento distribuido | `Exalmar-Fase-3/` | Comparación Python/Spark |
| 4. Red y Pesaje | `Exalmar-Fase-4/`, `legado/` | VPN, VLAN, acceso y publicación |
| 5. Orquestación y gestión | `Exalmar-Fase-5/` | Entornos, IaC, CI/CD y Rancher |
| 6. Monitoreo | `Exalmar-Fase-6/` | Dashboards, logs y alertas |
| 7. Escalabilidad | `Exalmar-Fase-7/` | HPA y resultados de k6 |
| 8. Arquitectura e identidad | `Exalmar-Fase-8/` | C4, patrones e identidad |
| 9. Resiliencia | `Exalmar-Fase-9/` | Respaldos y restauración |
| 10. Centro de datos | Documentos del proyecto | Dimensionamiento y comparación de costos |
| 11. Integración | Informe y anexos | Entrega final y trazabilidad |

### 3. Ejecutar el procesamiento distribuido

Desde `Exalmar-Fase-3/`:

```bash
cp -n .env.example .env
# Completa las variables locales antes de continuar.
docker compose up -d --build --scale worker=2
docker compose exec -T runner python3 generar.py
bash medir.sh
```

Los resultados quedan disponibles en `Exalmar-Fase-3/resultados/`.

## Comprobación rápida

### Probar Odoo y Metabase con Docker Compose

Desde la raíz del repositorio:

```bash
cp -n .env.example .env
# Completa POSTGRES_PASSWORD en .env.
docker compose up -d --build db odoo metabase
docker compose ps
```

- Odoo: `http://127.0.0.1:8069`
- Metabase: `http://127.0.0.1:3000`

Esta ruta usa volúmenes locales de Compose. El despliegue en k3s utiliza volúmenes y manifiestos propios.

### Comprobar el clúster

Ejecuta estos comandos en el nodo Control:

```bash
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl -n exalmar get pods,svc,pvc
sudo k3s kubectl -n exalmar-dev get pods,svc,pvc
sudo k3s kubectl -n monitoring get pods,pvc
sudo k3s kubectl -n exalmar-dev get hpa,pdb
sudo velero --kubeconfig /etc/rancher/k3s/k3s.yaml backup-location get
sudo velero --kubeconfig /etc/rancher/k3s/k3s.yaml backup get
```

Los nombres de pods, tiempos y ubicación pueden variar según la instalación.

## Seguridad y buenas prácticas

- Versiona plantillas, no archivos `.env`, tokens, claves privadas o credenciales reales.
- Excluye kubeconfigs, estados de Terraform, configuraciones reales de VPN, copias de bases y exportaciones de VM.
- Revisa capturas y registros antes de publicar para evitar credenciales o datos personales.
- Usa datos ficticios en todas las pruebas de carga, fallos y restauración.
- Conserva imágenes, respaldos y exportaciones de VM en almacenamiento autorizado.
- El pipeline de Gitea debe ejecutarse con Secrets internos y permisos mínimos.
- El despliegue actual es un laboratorio; no está diseñado como una configuración de producción.

## Licencia

Este proyecto está bajo la [Licencia MIT](LICENSE).

El repositorio contiene las guías, manifiestos y scripts necesarios para reproducir el laboratorio. El informe final reúne los resultados de las fases y la propuesta de infraestructura del curso de Servicios Cloud.
