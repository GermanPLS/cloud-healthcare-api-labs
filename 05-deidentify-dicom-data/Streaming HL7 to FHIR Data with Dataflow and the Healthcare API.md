# # GSP894 - Transmisión de datos HL7 a FHIR con Dataflow y la API de atención médica


En el sector sanitario actual, datos como los **historiales clínicos electrónicos (HCE)** se encuentran en formatos y compartimentos aislados, que a menudo no son interoperables, lo que impide que la información pueda compartirse de manera sencilla entre ellos.. Además, la comunidad sanitaria global ha adoptado **FHIR** como el formato principal para aplicaciones web. Integrar estos diversos formatos en FHIR ha sido un reto para muchas organizaciones sanitarias.


En este laboratorio, explorará algunas de las características de la **API de Cloud Healthcare (HCAPI)** y la herramienta **Healthcare Data Harmonization** para transmitir mensajes **HL7v2** a almacenes de datos **HCAPI** y convertir **HL7v2** en recursos de interoperabilidad rápida de atención médica **(FHIR)**, luego importará los datos FHIR a BigQuery para uso analítico.

![alt text](1.png)

---

# API de Cloud Healthcare en Google Cloud

## Descripción general

La **API de Cloud Healthcare** permite almacenar, gestionar y compartir datos médicos electrónicos en la nube de forma segura y cumpliendo con los estándares internacionales. Su objetivo principal es **interoperar** con los sistemas actuales y preparar el camino hacia la próxima generación de aplicaciones de atención médica.

---

## Funciones clave

| **Función**                     | **Beneficio principal**                                                                 |
|---------------------------------|-----------------------------------------------------------------------------------------|
| Interoperabilidad basada en estándares | Compatibilidad con FHIR (STU3), DICOMweb y futuros estándares para integrar sistemas de salud. |
| Cumplimiento normativo          | Soporte para HIPAA (EE. UU.), PIPEDA (Canadá) y otros marcos de privacidad internacionales. |
| Control de ubicación de datos   | Posibilidad de elegir la región de almacenamiento alineada con la infraestructura de Google Cloud. |
| Seguridad avanzada              | Gestión de accesos con IAM y protección extra mediante Apigee (detección de amenazas y control de tráfico). |
| Importación y exportación masiva| Transferencia rápida y eficiente de grandes volúmenes de datos FHIR y DICOM.            |
| Desidentificación               | Eliminación de datos sensibles en imágenes médicas para investigación o análisis sin riesgo de privacidad. |
| Auditabilidad                   | Registro y monitoreo de accesos y operaciones con Google Cloud Observability.           |
| Alta disponibilidad             | Infraestructura redundante y confiable para entornos de misión crítica.                 |

---

## Estructura general de la API

La API expone interfaces que permiten distintas operaciones sobre los datos médicos:

| **Categoría**            | **Descripción**                                                                 |
|---------------------------|---------------------------------------------------------------------------------|
| **Administrativas**      | Crear o enumerar **conjuntos de datos** y **almacenes**.                        |
| **Acceso a datos**       | Crear, actualizar, eliminar, buscar, importar y exportar datos masivamente.     |
| **Seguridad**            | Aplicar controles de acceso con **IAM** para proteger datos sensibles.           |
| **Desidentificación**    | Reemplazar u ofuscar datos sensibles (ePHI) para investigación o análisis.       |
| **Metadatos**            | Recuperar información de capacidades (ej. FHIR Capability Statement).            |

### Modalidades soportadas
- **FHIR** → API conforme al estándar FHIR.  
- **HL7 v2** → Operaciones específicas para datos estructurados HL7 v2.  
- **DICOM** → Intercambio de imágenes médicas con DICOMweb.  

---

## Conjuntos de datos y almacenes

### Proyectos de Google Cloud
- Toda la API funciona en el **contexto de un proyecto de Google Cloud**.  
- Los proyectos incluyen administración de API, facturación, permisos y colaboradores.  
- Se pueden usar **uno o varios proyectos** para separar entornos (producción, pruebas, desarrollo).  

### Conjuntos de datos
- Los datos se almacenan en **conjuntos de datos**, ubicados en regiones específicas de Google Cloud.  
- Ejemplos:  
  - `us-central1` para aplicaciones en EE. UU.  
  - Regiones de la UE o Reino Unido para clientes en esas áreas.  
- Esto permite cumplir con **requisitos de localización de datos**.  

### Almacenes
- Cada conjunto de datos puede contener **uno o varios almacenes**, cada uno específico de una modalidad (FHIR, HL7 v2, DICOM).  
- Beneficios:  
  - Separar datos por **tipo de modalidad**.  
  - Organizar datos por **hospital, clínica o departamento**.  
  - Escalar sin afectar el rendimiento.  

### Buenas prácticas de diseño
Al diseñar la arquitectura de conjuntos de datos y almacenes se deben considerar:  
- **Localidad**  
- **Particionamiento**  
- **Control de acceso**  
- **Objetivos organizacionales**  

---

## Esquema visual (texto)


```
Proyecto de Google Cloud
│
├── Conjunto de datos A (ej. us-central1)
│ ├── Almacén FHIR
│ ├── Almacén DICOM
│ └── Almacén HL7 v2
│
└── Conjunto de datos B (ej. europa-west1)
├── Almacén FHIR
└── Almacén DICOM
```

El siguiente diagrama ilustra dos conjuntos de datos en un proyecto de Google Cloud, cada uno de los cuales contiene varias tiendas.

![alt text](2.png)


---

## Buenas prácticas para estructurar conjuntos de datos y almacenes

1. **Seguridad y control de acceso**  
   - Definir reglas a nivel de **conjunto de datos** o **almacén**.  
   - Agrupar datos de una aplicación en un mismo conjunto y limitar acceso solo a esa aplicación.  

2. **Requisitos de la aplicación**  
   - Aplicaciones que procesan múltiples modalidades pueden mantener todos sus datos en un solo conjunto para simplificar la gestión.  

3. **Sistemas fuente**  
   - Separar datos de diferentes sistemas fuente en conjuntos independientes facilita el procesamiento.  

4. **Uso previsto de los datos**  
   - Agrupar los datos según su finalidad: investigación, análisis o aprendizaje automático.  

5. **Separación de ePHI y datos anonimizados**  
   - Las funciones de desidentificación leen de un conjunto de origen y escriben los datos anonimizados en un nuevo conjunto.  
   - Esto permite mantener separados los datos sensibles de los destinados a investigación o análisis.  


## Adaptador MLLP

El **protocolo MLLP (Minimal Lower Layer Protocol)** es el estándar usado para transmitir **mensajes HL7v2** mediante **conexiones TCP/IP** dentro de una red, como la de un hospital.  

- **Compatibilidad con Cloud Healthcare API**:  
  - La **API HL7v2 de Cloud Healthcare** es una **API REST basada en HTTP**, por lo que **MLLP no se comunica directamente** con ella.  
  - Para integrar ambos sistemas, se utiliza un **adaptador MLLP**, que convierte los mensajes HL7v2 enviados por MLLP a un formato compatible con la API HTTP/REST de Cloud Healthcare.  

- **Uso recomendado**:  
  - Transmitir mensajes HL7v2 desde sistemas hospitalarios a través de MLLP.  
  - El adaptador MLLP de Google Cloud se encarga de transformarlos y enviarlos a la API de Cloud Healthcare.  
---
---


# Laboratorio

## Tarea 1 : Establecer los valores predeterminados del SDK

- Habilite las API de Google Cloud necesarias para el laboratorio ejecutando el siguiente comando:

```sh
gcloud config set compute/region "REGION"
gcloud config set compute/zone "ZONE"

```

#

## Tarea 2 :

- Habilite las API de Google Cloud necesarias para el laboratorio ejecutando el siguiente comando:

```sh
gcloud services enable compute.googleapis.com container.googleapis.com dataflow.googleapis.com bigquery.googleapis.com pubsub.googleapis.com healthcare.googleapis.com
```

#

## Tarea 3 : 

- Exporte las variables necesarias para el laboratorio ejecutando los siguientes comandos:

```sh
export PROJECT_ID=$(gcloud config list --format 'value(core.project)')
export PROJECT_NUMBER=$(gcloud projects list --filter=${PROJECT_ID} --format='value(PROJECT_NUMBER)')
export COMPUTE_SA=${PROJECT_NUMBER}-compute
export LOCATION=$(gcloud config get-value compute/region)
export DATASET_ID=datastore
export FHIR_STORE_ID=fhirstore
export FHIR_TOPIC=fhirtopic
export HL7_TOPIC=hl7topic
export HL7_SUB=hl7subscription
export HL7_STORE_ID=hl7v2store
export BQ_FHIR=fhirdata
export PSSAN=pubsub-svc
export FILENAME=svca-key
export DEFAULT_ZONE=$(gcloud config get-value compute/zone)
export ERROR_BUCKET=${PROJECT_ID}-df-pipeline/error/
export MAPPING_BUCKET=${PROJECT_ID}-df-pipeline/mapping

```
#

## Tarea 4 : Crear temas y suscripciones de PubSub

Este laboratorio utiliza PubSub como bus de mensajes para los mensajes HL7v2/FHIR creados desde el Hospital Simulado. Una vez creado el tema, también creará una suscripción a este. Esto le permitirá a su trabajo de flujo de datos, que creará en pasos posteriores, convertir estos mensajes a FHIR.

- Los siguientes comandos crearán el tema HL7v2/FHIR y la suscripción HL7v2:

```sh
gcloud pubsub topics create ${HL7_TOPIC}
gcloud pubsub subscriptions create ${HL7_SUB} --topic=${HL7_TOPIC}
gcloud pubsub topics create ${FHIR_TOPIC}

```
#

## Tarea 5 : Crear un conjunto de datos de BigQuery

BigQuery se utilizará como destino final de los datos FHIR. Esto permite realizar análisis de los datos prácticamente en tiempo real.

- Cree el conjunto de datos de BigQuery para sus mensajes FHIR:


  ```sh
  bq mk --dataset --location=${LOCATION} --project_id=${PROJECT_ID} --description HCAPI-FHIR-dataset ${PROJECT_ID}:${BQ_FHIR}
  ```

#

## Tarea 6 : Crear un conjunto de datos y almacenes de datos de API de atención médica.

El conjunto de datos de la API de atención médica es donde se almacenarán y administrarán los datos HL7v2 y FHIR.

- Cree los conjuntos de datos donde residirán los almacenes FHIR y HL7v2:


```sh
gcloud healthcare datasets create ${DATASET_ID} --location=${LOCATION}
gcloud healthcare hl7v2-stores create ${HL7_STORE_ID} \
--dataset=${DATASET_ID} \
--location=${LOCATION} \
--notification-config=pubsub-topic=projects/${PROJECT_ID}/topics/${HL7_TOPIC}
gcloud healthcare fhir-stores create ${FHIR_STORE_ID} \
--dataset=${DATASET_ID} \
--location=${LOCATION} \
--version=R4 \
--pubsub-topic=projects/${PROJECT_ID}/topics/${FHIR_TOPIC} \
--disable-referential-integrity \
--enable-update-create

```
![alt text](6.png)


#

## Tarea 7 : Crear una cuenta de servicio y agregar un enlace de IAM.

La cuenta de servicio se usará para administrar la ingesta de PubSub y HL7v2. También deberá configurar los permisos necesarios para exportar datos desde su almacén FHIR a BigQuery. Esto implica otorgar a la cuenta de servicio de la API de Salud (creada por proyecto) acceso a BigQuery, a los almacenes de datos de la API de Salud y a los buckets de Google Cloud donde almacenará los datos de muestra.

- Por último, a la cuenta de servicio de Compute Engine también se le otorgan los roles que permiten el acceso a la API de HC, Cloud Storage y PubSub para el trabajo de Dataflow:



```sh
gcloud iam service-accounts create ${PSSAN}
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${PSSAN}@${PROJECT_ID}.iam.gserviceaccount.com \
--role=roles/pubsub.subscriber
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${PSSAN}@${PROJECT_ID}.iam.gserviceaccount.com \
--role=roles/healthcare.hl7V2Ingest
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${PSSAN}@${PROJECT_ID}.iam.gserviceaccount.com \
--role=roles/monitoring.metricWriter
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/bigquery.dataEditor
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/bigquery.jobUser
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/storage.objectAdmin
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/healthcare.datasetAdmin
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/healthcare.dicomStoreAdmin
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${COMPUTE_SA}@developer.gserviceaccount.com \
--role=roles/pubsub.subscriber
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${COMPUTE_SA}@developer.gserviceaccount.com \
--role=roles/editor
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${COMPUTE_SA}@developer.gserviceaccount.com \
--role=roles/healthcare.hl7V2Consumer
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member=serviceAccount:${COMPUTE_SA}@developer.gserviceaccount.com \
--role=roles/healthcare.fhirResourceEditor

```

#

## Tarea 8 : Crear depósitos de almacenamiento para mapear configuraciones.

Cuando cree el trabajo de flujo de datos en pasos posteriores, se utilizarán archivos de mapeo para convertir HL7v2 a FHIR (R4).

- Ejecute este código para crear el depósito de Cloud Storage, clonar el repositorio git, modificar la ruta a la asignación y luego cargar los archivos modificados en el depósito:


```sh
gsutil mb gs://${PROJECT_ID}-df-pipeline
git clone https://github.com/GoogleCloudPlatform/healthcare-data-harmonization
sed -i 's|\$MAPPING_ENGINE_HOME|gs://'"${MAPPING_BUCKET}"'|g' healthcare-data-harmonization/wstl1/mapping_configs/hl7v2_fhir_r4/configurations/main.textproto
sed -i 's|local_path|gcs_location|g' healthcare-data-harmonization/wstl1/mapping_configs/hl7v2_fhir_r4/configurations/main.textproto
gsutil -m cp -r healthcare-data-harmonization/wstl1/mapping_configs gs://${PROJECT_ID}-df-pipeline/mapping/mapping_configs
touch empty.txt
gsutil cp empty.txt gs://${PROJECT_ID}-df-pipeline/error/empty.txt
gsutil cp empty.txt gs://${PROJECT_ID}-df-pipeline/temp/empty.txt

```
#

## Tarea 9 : Actualización de las configuraciones de los almacenes de datos de la API de HC


Ejecute los siguientes curlcomandos en la línea de comandos de Cloud Shell. Esto parcheará los almacenes de datos correspondientes para modificar su comportamiento.

1. Parchear la tienda HL7v2 para analizar HL7v2 a JSON:


```sh
curl -X PATCH \
   -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
   -H "Content-Type: application/json; charset=utf-8" \
   --data "{
     'parserConfig': {
       'schema': {
         'schematizedParsingType': 'HARD_FAIL',
         'ignoreMinOccurs' :true,
         'unexpectedSegmentHandling' : 'PARSE'
       }
     }
   }" "https://healthcare.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/datasets/${DATASET_ID}/hl7V2Stores/${HL7_STORE_ID}?updateMask=parser_config.schema"

```
2. Habilitar la transmisión desde FHIR Store a BigQuery:

```sh
curl -X PATCH \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "Content-Type: application/json; charset=utf-8" \
  --data "{
 'streamConfigs': [
   { 'bigqueryDestination': {
     'datasetUri': 'bq://${PROJECT_ID}.${BQ_FHIR}', 'schemaConfig': {
       'schemaType': 'ANALYTICS'
       }
     }
   }
 ]
}" "https://healthcare.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/datasets/${DATASET_ID}/fhirStores/${FHIR_STORE_ID}?updateMask=streamConfigs"

```

#

## Tarea 10 : Crear un clúster de GKE

Se necesita un clúster de GKE (K8S) para ejecutar SimHospital, Dataflow Job Creator y los contenedores del adaptador MLLP. Para el laboratorio, se le ha concedido acceso completo a la API de este clúster. Cree un clúster de Kubernetes ejecutando este bloque de código en la línea de comandos de Cloud Shell. Este comando tardará al menos cinco minutos en ejecutarse. Puede seguir la creación de este clúster de K8S desde el **Menú principal > Kubernetes Engine > Clústeres.**

- En un entorno de producción, siga los principios de privilegios mínimos para respaldar las buenas prácticas de seguridad:

```sh
gcloud container clusters create "hl7-fhir-gke" \
--project ${PROJECT_ID} \
--zone ${DEFAULT_ZONE} \
--no-enable-basic-auth \
--cluster-version "$(gcloud container get-server-config --flatten="channels" --filter="channels.channel=STABLE" --format="yaml(channels.channel,channels.defaultVersion)" --zone=${DEFAULT_ZONE} --verbosity=none | grep default | awk '{print $2}')" \
--release-channel "stable" \
--machine-type "e2-standard-4" \
--image-type "COS_CONTAINERD" \
--disk-type "pd-standard" \
--disk-size "100" \
--metadata disable-legacy-endpoints=true \
--scopes "https://www.googleapis.com/auth/cloud-platform" \
--max-pods-per-node "110" \
--enable-autoscaling \
--num-nodes "3" \
--min-nodes "2" \
--max-nodes "3" \
--logging=SYSTEM,WORKLOAD \
--monitoring=SYSTEM \
--enable-ip-alias \
--network "projects/${PROJECT_ID}/global/networks/default" \
--subnetwork "projects/${PROJECT_ID}/regions/${LOCATION}/subnetworks/default" \
--no-enable-intra-node-visibility \
--default-max-pods-per-node "110" \
--no-enable-master-authorized-networks \
--addons HorizontalPodAutoscaling,HttpLoadBalancing,GcePersistentDiskCsiDriver \
--enable-autoupgrade --enable-autorepair --max-surge-upgrade 1 --max-unavailable-upgrade 0 --enable-shielded-nodes \
--node-locations ${DEFAULT_ZONE}

```

Este paso puede tardar unos 7 minutos. Puede comprobar que el clúster de Kubernetes se ha creado accediendo a **Menú de navegación > Kubernetes Engine > Clústeres** y comprobando que el clúster está activo y listo.

![alt text](7.png)

#

## Tarea 11 : Configurar la autenticación para kubectl

- Una vez creado el clúster, debe configurar su autenticación para poder `kubectl` administrarlo desde la línea de comandos. Copie y pegue este bloque de código en la línea de comandos de Cloud Shell:

```sh
gcloud container clusters get-credentials hl7-fhir-gke

```
#

## Tarea 12. Crear implementación y servicio para el adaptador MLLP

HL7v2 es anterior al uso regular del protocolo TCP/IP. Por ello, el laboratorio necesita usar un adaptador o puerta de enlace MLLP para transferir los datos del almacenamiento HL7v2 a la canalización de Dataflow antes de que puedan transferirse tanto al almacén de datos FHIR de atención médica como al conjunto de datos de BigQuery. Por ello, una vez ejecutado el comando, el servicio debe iniciarse y, a continuación, debe crearse el punto final del balanceador de carga. Esto tardará aproximadamente cinco minutos en completar todas estas tareas. Si continúa con el siguiente paso antes de completarlo, el resto del laboratorio no funcionará correctamente.

1. Copie y pegue este bloque de código en la línea de comandos de Cloud Shell para ejecutar lo siguiente, que implementará un servicio para el adaptador MLLP en el clúster de GKE:

```sh
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
 name: mllp-adapter-deployment
spec:
 replicas: 1
 selector:
   matchLabels:
     app: mllp-adapter
 template:
   metadata:
     labels:
       app: mllp-adapter
   spec:
     containers:
       - name: mllp-adapter
         imagePullPolicy: Always
         image: gcr.io/cloud-healthcare-containers/mllp-adapter
         ports:
           - containerPort: 2575
             protocol: TCP
             name: "port"
         command:
           - "/usr/mllp_adapter/mllp_adapter"
           - "--port=2575"
           - "--hl7_v2_project_id=${PROJECT_ID}"
           - "--hl7_v2_location_id=${LOCATION}"
           - "--hl7_v2_dataset_id=${DATASET_ID}"
           - "--hl7_v2_store_id=${HL7_STORE_ID}"
           - "--logtostderr"
           - "--receiver_ip=0.0.0.0"
EOF
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
 name: mllp-adapter-service
 annotations:
   cloud.google.com/load-balancer-type: "Internal"
spec:
 type: LoadBalancer
 ports:
 - name: port
   port: 2575
   targetPort: 2575
   protocol: TCP
 selector:
   app: mllp-adapter
EOF

```

2. Para validar que el servicio del adaptador MLLP esté en ejecución, vaya a **Menú de navegación > Kubernetes Engine > Servicios e ingreso** y observe que se le haya asignado una dirección IP externa. Esto indica que el punto final del balanceador de carga se ha creado y está en ejecución. Compruebe que este servicio tenga una dirección IP externa asignada antes de continuar con el siguiente paso:


```sh
kubectl get pods

```

Producción:

![alt text](3.png)

#

## Tarea 13. Crear una implementación de SimHospital

La aplicación SimHospital generará datos simulados de HL7v2 que se usarán para probar la canalización de Dataflow. En el comando de Cloud Shell, copie el siguiente bloque de código y péguelo en la línea de comandos:

```sh
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
 name: simhospital-deployment
spec:
 replicas: 1
 selector:
   matchLabels:
     app: simhospital
 template:
   metadata:
     labels:
       app: simhospital
   spec:
     containers:
       - name: simhospital
         imagePullPolicy: Always
         image: us-docker.pkg.dev/qwiklabs-resources/healthcare-qwiklabs-resources/simhospital:latest
         ports:
           - containerPort: 8000
             protocol: TCP
             name: "port"
         command: ["/health/simulator"]
         args: ["-output=mllp", "-mllp_destination=$(kubectl get svc | grep mllp-adapter | awk {print'$4'}):2575"]
EOF
```
El siguiente bloque de código de Cloud Shell mostrará el estado del servicio SimHospital en su clúster de GKE.

```sh
kubectl get pods
```

Verifique que el pod de SimHospital esté en ejecución antes de continuar. Puede comprobar que el servicio SimHospital se está ejecutando accediendo a **Main Menu > Kubernetes Engine > Workloads** y comprobando que tanto MLLP como SimHospital estén en ejecución. El servicio SimHospital suele iniciarse en aproximadamente 3 minutos.

**Producción:**

![alt text](4.png)


#

## Tarea 14. Crear un trabajo de flujo de datos

Ahora que el contenedor está listo, puedes ejecutar el trabajo de Dataflow contra el clúster k8s:

```sh
cat <<EOF | kubectl replace --force -f -
apiVersion: v1
kind: Pod
metadata:
 labels:
   run: dataflow-pipeline
 name: dataflow-pipeline
spec:
 containers:
 - command:
   - /usr/local/openjdk-11/bin/java
   - -jar
   - /root/converter-0.1.0-all.jar
   - --pubSubSubscription=projects/${PROJECT_ID}/subscriptions/${HL7_SUB}
   - --readErrorPath=gs://${ERROR_BUCKET}read/read_error.txt
   - --writeErrorPath=gs://${ERROR_BUCKET}write/write_error.txt
   - --mappingErrorPath=gs://${ERROR_BUCKET}mapping/mapping_error.txt
   - --mappingPath=gs://${MAPPING_BUCKET}/mapping_configs/hl7v2_fhir_r4/configurations/main.textproto
   - --fhirStore=projects/${PROJECT_ID}/locations/${LOCATION}/datasets/${DATASET_ID}/fhirStores/${FHIR_STORE_ID}
   - --tempLocation=gs://${PROJECT_ID}-df-pipeline/temp
   - --runner=DataflowRunner
   - --project=${PROJECT_ID}
   - --region=${LOCATION}
   image: us-docker.pkg.dev/qwiklabs-resources/healthcare-qwiklabs-resources/dataflow-pipeline:v0.02
   imagePullPolicy: Always
   name: dataflow-pipeline
 restartPolicy: Never
EOF

```
Valide que el pod de Dataflow esté en **Running** y no en **Completed** o **Succeeded** . 

Para ello , vaya a **Main Menu > Kubernetes Engine > Workloads** antes de continuar. El trabajo podría tardar unos segundos en aparecer en la lista tras la ejecución. Si el trabajo de Dataflow no pudo iniciar la transmisión de datos, el estado será completado correctamente o incompletado correctamente . 

Intente reiniciar el trabajo **clonándolo (vaya a Menú principal > Dataflow > Trabajos y seleccione Clonar)** . También puede reiniciar el trabajo pegando el bloque de código de nuevo en Cloud Shell.


```sh
gcloud dataflow jobs list --region ${LOCATION}

```

**Producción:**

![alt text](5.png)


#

## Tarea 15. Pruebas


- Ahora que se ha implementado la aplicación SimHospital, asegúrese de que los datos HL7v2 estén almacenados en el almacén de datos HL7v2:


```sh
curl -X GET \
     -H "Authorization: Bearer "$(gcloud auth print-access-token) \
     -H "Content-Type: application/json; charset=utf-8" \
     "https://healthcare.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/datasets/${DATASET_ID}/hl7V2Stores/${HL7_STORE_ID}/messages"

```


### Validar datos FHIR

1. Tras confirmar que los datos HL7v2 existen en el almacén de datos HL7v2, asegúrese de que también se hayan ingresado en el almacén de datos FHIR. Una validación positiva debería ser la devolución de un bloque JSON sin mensajes de error.
Nota: Los mensajes pueden tardar entre 5 y 7 minutos en comenzar a mostrarse en la vista FHIR.

2. Utilizando el menú de Navegación , navegue hasta **Healthcare > FHIR viewer.** .

3. En el menú desplegable FHIR Store, seleccione **datastore > fhirstore** .

4. En el filtro de búsqueda, escriba **Patient** como Tipo de recurso.

![alt text](8.png)

5. Haga clic en **Patient** en Tipo de recurso y luego verá los datos.

![alt text](9.png)

### Explora los datos en BigQuery

Los datos también deben incorporarse a BigQuery para que puedas acceder a ellos mediante comandos SQL.

1. Utilizando el **menú de Navegación** , navegue hasta **BigQuery** .

2. En Recursos busque el **project ID** y luego expanda el menú desplegable.

3. En el menú desplegable, busque **fhirdata** y luego expanda el menú desplegable.

4. Seleccione la tabla **Patient** en el menú desplegable y luego navegue a la sección **Preview** , donde se mostrarán los datos exportados recientemente. Es posible que tenga que desplazarse hacia la derecha para ver los datos en las celdas.




![alt text](10.png)

---