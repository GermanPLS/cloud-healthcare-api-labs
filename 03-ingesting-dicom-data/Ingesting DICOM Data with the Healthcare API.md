# Ingesting DICOM Data with the Healthcare API - GSP615

## Objetivo del Lab
Aprender a **ingestar datos DICOM** en Google Cloud usando la **Healthcare API**, comprendiendo cómo:  
1. Crear un DICOM Store en un Dataset de Healthcare.  
2. Subir y validar archivos DICOM en el store.  
3. Configurar notificaciones y verificar la ingestión de datos.  

Este lab es parte del aprendizaje práctico de la gestión de datos de salud en la nube y prepara para trabajar con imágenes médicas en proyectos de análisis y procesamiento.

#
## Laboratorio
#

## Tarea 1. Crear un conjunto de datos de atención médica

1. En la consola de la nube, vaya al menú de Navegación , haga clic en Ver todos los productos y, en **Analytics**, seleccione **Healthcare**.

   ![alt text](1.png)

- **ENABLE** la API.

- Ahora haga clic en **+CREATE DATASET** .

- Nombre el conjunto de datos **"dataset1"** y seleccione elregión.

- Luego haga clic en **Create** .

   ![alt text](2.png)

#
## Tarea 2. Configurar permisos de IAM
Edite los permisos para su agente de servicio de atención médica en la nube ejecutando el siguiente comando en Cloud Shell :

```sh
export PROJECT_ID=$(gcloud config list --format 'value(core.project)')
export PROJECT_NUMBER=$(gcloud projects list --filter=projectId:$PROJECT_ID --format="value(projectNumber)")
gcloud projects add-iam-policy-binding $PROJECT_ID --member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com --role=roles/bigquery.admin
gcloud projects add-iam-policy-binding $PROJECT_ID \
--member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/storage.objectAdmin
gcloud projects add-iam-policy-binding $PROJECT_ID \
--member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/healthcare.datasetAdmin
gcloud projects add-iam-policy-binding $PROJECT_ID \
--member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com \
--role=roles/healthcare.dicomStoreAdmin
```

![alt text](3.png)

#

## Tarea 3. Definir las variables necesarias

- En Cloud Shell, ejecute lo siguiente para configurar las variables necesarias para este laboratorio:

```sh
export PROJECT_ID=`gcloud config get-value project`
export REGION="Filled in at lab startup."
export DATASET_ID=dataset1
export FHIR_STORE_ID=fhirstore1
export DICOM_STORE_ID=dicomstore1
export HL7_STORE_ID=hl7v2store1
```

#

## Tarea 4. Crear almacenes de datos

Se puede **acceder y gestionar los datos** de los datasets y stores de la API de Cloud Healthcare a través de una API REST, donde cada store se identifica mediante su proyecto, ubicación, dataset, tipo y nombre. Esta API **ofrece estándares de acceso específicos según la modalidad de los datos**, garantizando compatibilidad con los estándares del sector para cada tipo de información.


1. Llame a la API para crear una tienda DICOM:

```sh
gcloud healthcare dicom-stores create $DICOM_STORE_ID \
  --dataset=$DATASET_ID \
  --location=$REGION

```
![alt text](4.png)

También es posible utilizar la utilidad `curl` para realizar llamadas a la API de Cloud Healthcare. `curl` viene preinstalada en Cloud Shell, por lo que no es necesario instalarla.

Por defecto, `curl` no muestra los códigos de estado HTTP ni información de la sesión. Si deseas visualizar estos detalles durante las llamadas a la API, puedes agregar la opción `-v` a todos los comandos, lo que permitirá depurar y verificar las respuestas de manera más completa.

2. Intente crear un almacén DICOM secundario utilizando el siguiente comando:

```sh
curl -X POST \
     -H "Authorization: Bearer "$(sudo gcloud auth print-access-token) \
     -H "Content-Type: application/json; charset=utf-8" \
"https://healthcare.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID/dicomStores?dicomStoreId=dicomstore2"

```
![alt text](5.png)


Las operaciones que acceden a un store específico de una modalidad utilizan una ruta de solicitud compuesta por dos partes: una ruta base y una ruta específica de la modalidad.

- Las operaciones administrativas, que generalmente actúan sobre ubicaciones, datasets y stores, utilizan únicamente la ruta base, ya que no necesitan acceder a datos concretos dentro del store.

- En cambio, las operaciones de recuperación de datos, propias de cada modalidad, utilizan tanto la ruta base (para identificar el store al que se accederá) como la ruta específica de la modalidad (para localizar los datos exactos que se desean recuperar).

De esta manera, la API distingue claramente entre gestión de recursos y acceso a datos, garantizando un control preciso y seguro sobre la información de salud.

#

## Tarea 5. Importar a conjuntos de datos DICOM.


1. Llame a la API para utilizar la funcionalidad de importación:

```sh
gcloud healthcare dicom-stores import gcs $DICOM_STORE_ID \
  --dataset=$DATASET_ID \
  --location=$REGION \
  --gcs-uri=gs://gcs-public-data--healthcare-nih-chest-xray/dicom/000000*.dcm

```



2. Continúe emitiendo esta solicitud de estado de opción hasta que el resultado se muestre `done` en la respuesta.

![alt text](10.png)

![alt text](9.png)

#

## Tarea 6. Exportación de metadatos a BigQuery


1. Ejecute lo siguiente para crear un conjunto de datos en BigQuery:


```sh
bq mk --dataset --location="Filled in on lab startup." --description DICOM $PROJECT_ID:$DATASET_ID
```

2. Exportar los metadatos a una nueva tabla:

```sh
curl -X POST \
    -H "Authorization: Bearer "$(gcloud auth print-access-token) \
    -H "Content-Type: application/json; charset=utf-8" \
    --data "{
      'bigqueryDestination': {
        'tableUri': 'bq://$PROJECT_ID.$DATASET_ID.$DICOM_STORE_ID'
      }
    }" "https://healthcare.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID/dicomStores/$DICOM_STORE_ID:export"
```

![alt text](11.png)

#

##  Tarea 7. Exploración de los datos en BigQuery

1. En la **Consola de Google Cloud**, navegue a **Menú de navegación > BigQuery.**

2. En el **Explorador de BigQuery**, localice el **ID de su proyecto** y expanda el menú desplegable para ver sus datasets.

3. Busque el **dataset**  `dataset1` y expanda su menú desplegable.

4. Seleccione `dicomstore1` dentro del dataset y abra la pestaña Vista previa.

   - Aquí se muestran los metadatos de los estudios DICOM que se importaron recientemente.

   - Desplácese hacia la derecha para revisar los datos completos importados en la tabla.

5. Para consultar datos específicos, haga clic en **consulta SQL (+)**  y agregue la consulta correspondiente, para averiguar los hallazgos del paciente con ID 25290 y haga clic en **RUN**.




```sql
SELECT StudyDescription
FROM dataset1.dicomstore1
where PatientID='88'
```

![alt text](6.png)

6. ahora agregue la siguiente consulta para saber quiénes son los pacientes sin hallazgos:

```sql
SELECT PatientID
FROM dataset1.dicomstore1
where StudyDescription='No Finding'
```

![alt text](7.png)

---