# Ingesting FHIR Data with the Healthcare API - GSP457

## Objetivo del Lab

Aprender a ingestar, almacenar, desidentificar y analizar datos de salud en Google Cloud usando la Cloud Healthcare API, integrando FHIR stores con BigQuery y Pub/Sub.



## Introducción a la API de atención médica

La API de Cloud Healthcare ofrece una solución gestionada para almacenar y acceder a datos de atención médica en Google Cloud, lo que crea un puente fundamental entre los sistemas de atención existentes y las aplicaciones alojadas en Google Cloud.


La API consta de tres interfaces, cada una diseñada para una modalidad específica, que implementan estándares reconocidos a nivel industrial para el manejo de datos de atención médica:

- **FHIR**, un estándar emergente para el intercambio de datos de salud.
- **HL7v2**, el método más adoptado para la integración de sistemas de salud.
- **DICOM**, el estándar predominante en radiología y otras disciplinas relacionadas con la imagenología.


Cada interfaz está respaldada por un **almacén de datos** compatible con estándares de la industria, que permite realizar operaciones como lectura, escritura, búsqueda y otras sobre la información.

---



---
## Laboratorio

   ## Tarea 1. Definir las variables necesarias

   Definimos variables de entorno:

1. En Cloud Shell, ejecute lo siguiente para configurar las variables necesarias para este laboratorio:

   ```bash
   export PROJECT_ID=$(gcloud config list --format 'value(core.project)')
   export PROJECT_NUMBER=$(gcloud projects list --filter=projectId:$PROJECT_ID \
   --format="value(projectNumber)")
   export LOCATION=REGION
   export DATASET_ID=dataset1
   export FHIR_STORE_ID=fhirstore1
   export TOPIC=fhir-topic
   export HL7_STORE_ID=hl7v2store1

   ```
   
#

## Tarea 2. Habilitar la API de atención médica

   1. vaya al **menú de navegación** (Icono del menú de navegación) desplácese hacia abajo hasta la sección **Analytics** y luego seleccione **Healthcare**.

   2. Haga clic en **Enable**.

   3. desde Cloud Shell:

   ```bash
   # para ver si la Api esta habilitada

   gcloud services list --enabled --filter=healthcare.googleapis.com
   ```
   Si no , habilitala con:

   ```bash
   gcloud services enable healthcare.googleapis.com
   ```
   ![alt text](14.png)

   #
   ## Tarea 3. Crear conjuntos de datos de BigQuery

   Vamos a  crear **dos datasets** en BigQuery: uno normal y otro para datos desidentificados y dar permisos a la cuenta de servicio de Healthcare API.

   - `dataset1` → datos originales.
   - `de_id` → datos desidentificados.


      **NOTA:** Los **datos desidentificados** son datos que han sido modificados o tratados de manera que no se pueda identificar a la persona a la que pertenecen, directa o indirectamente. Es una técnica muy usada en salud, investigación y análisis de datos para proteger la privacidad.

   1. Ejecute lo siguiente en Cloud Shell para crear un conjunto de datos en BigQuery:

      ```bash
      bq --location=REGION mk --dataset --description HCAPI-dataset $PROJECT_ID:$DATASET_ID
      ```

      Verás un mensaje de éxito:

      ![alt text](1.png)

   2. Cree un segundo conjunto de datos en BigQuery:

      ```bash
      bq --location=REGION mk --dataset --description HCAPI-dataset-de-id $PROJECT_ID:de_id
      ```
      ![alt text](2.png)

      ![alt text](3.png)
      ![alt text](4.png)

   
   3. Configure los **permisos** adecuados para habilitar la exportación de datos **desde el almacén FHIR a BigQuery**:
   
      ```sh
      gcloud projects add-iam-policy-binding $PROJECT_ID \
      --member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com \
      --role=roles/bigquery.dataEditor
      gcloud projects add-iam-policy-binding $PROJECT_ID \
      --member=serviceAccount:service-$PROJECT_NUMBER@gcp-sa-healthcare.iam.gserviceaccount.com \
      --role=roles/bigquery.jobUser
      ```



      Le estás otorgando permisos a una **cuenta de servicio de Google Cloud Healthcare** para que pueda editar datos en BigQuery dentro de tu proyecto (bigquery.dataEditor).

      Le das permiso a la misma cuenta de servicio para **ejecutar trabajos en BigQuery** (por ejemplo, consultas o cargas de datos)(bigquery.jobUser).

![alt text](15.png)
   #
   ## Tarea 4. Configuración de la API de atención médica

   Vamos a crear un dataset dentro de Healthcare API.

  **Store**: Son **almacenes especializados** dentro del dataset que organizan y contienen los datos. Cada store está diseñado para soportar un estándar específico, lo que garantiza que los datos almacenados sigan un formato uniforme y sean fácilmente interoperables con sistemas que usan ese estándar:

  - **FHIR store**: para datos clínicos estructurados en formato FHIR (ej. pacientes, observaciones, recetas).
  - **DICOM store**: para imágenes médicas en formato DICOM (ej. radiografías, resonancias).
  - **HL7v2 store**: para mensajes clínicos en formato HL7v2 (ej. admisiones, altas, transferencias).

 Creamos el conjunto de datos para que los almacenes de datos de la API de atención médica :

   ```sh
   gcloud healthcare datasets create $DATASET_ID \
   --location=$LOCATION
   ```

   ```
   Project  
      └── Dataset1   
   ```

   ![alt text](5.png)
   #
   ## Tarea 5. Crear un almacén FHIR

Vamos a crear **dos FHIR stores** (uno principal y uno para datos desidentificados).

### 1. Crear el primer almacén FHIR
1. Desde la pantalla **Dataset Browser** ,en Healthcare Api, haz clic en el ícono **Refresh** para actualizar la vista.  
2. Selecciona el dataset **dataset1**.  
3. Haz clic en **Create Data Store**.  
4. En **Tipo**, selecciona **FHIR**.  
5. En el campo **ID**, ingresa el nombre: `fhirstore1`.  
6. Haz clic en **Next**.  
7. En la sección **Configurar FHIR store**, elige la versión **R4**.  
8. Haz clic en **Next**.  
9. En **Stream resource changes to BigQuery**, deja la configuración por defecto y haz clic en **Next**.  
10. En la sección **Receive notifications from Cloud Pub/Sub**:  
    - Haz clic en **Add a Cloud Pub/Sub topic** → **Select a Cloud Pub/Sub topic** → **Create a topic**.  
    - Nombra el tópico `fhir-topic` y confirma con **Create**.  
11. Haz clic en **Create** para finalizar.  

✅ ¡Listo! Tu primer **FHIR store** (`fhirstore1`) ya está creado.  

---

### 2. Crear un segundo almacén FHIR
1. Haz clic nuevamente en **Create Data Store**.  
2. En **Tipo**, selecciona **FHIR**.  
3. En el campo **ID**, escribe: `de_id`.  
4. Haz clic en **Next**.  
5. En la sección de configuración, selecciona la versión **R4**.  
6. Haz clic en **Create**.  

✅ ¡Perfecto! Ya tienes creado tu segundo **FHIR store** (`de_id`).  

---

### 📋 Resultado
En la vista de **Data Stores**, ahora deberías ver ambos almacenes creados y listos para usar:  

- `fhirstore1` → almacén principal (datos originales).
- `de_id` → almacén de datos desidentificados.  

```text
Proyecto
         └── Dataset1
            ├── FHIR store (fhirstore1) → Principal
            │     │
            │     ├── Notificaciones → Tema Pub/Sub (fhir-topic)
            │     └── Enviar cambios de recursos → BigQuery (tabla: dataset1)
            │
            └── FHIR store desidentificado (de_id) → Datos desidentificados
                  │
                  └── Enviar cambios de recursos → BigQuery (tabla: de_id)

            BigQuery
               └── Tabla dataset1 (recibe datos de fhirstore1)
               └── Tabla de_id (recibe datos del FHIR store desidentificado)

            Pub/Sub
               └── Tema fhir-topic
                     └── Recibe notificaciones de fhirstore1      
```


![alt text](6.png)


#
## Tarea 6. Creación de datos

### 6.1 - Trabajamos con FHIR store (fhirstore1) → Principal → BigQuery (tabla: dataset1)

#### Importar a almacenes de datos FHIR

Ahora importará datos de muestra a los almacenes FHIR y los transmitirá a BigQuery.

Los datos se extraen de un bucket de Cloud Storage existente y se cargan en un almacén FHIR:

```
gcloud healthcare fhir-stores import gcs $FHIR_STORE_ID \
--dataset=$DATASET_ID \
--location=$LOCATION \
--gcs-uri=gs://spls/gsp457/fhir_devdays_gcp/fhir1/* \
--content-structure=BUNDLE_PRETTY
```
Esto puede tardar un par de minutos en completarse.

Haga clic en la pestaña **Operaciones** para supervisar el proceso.



![alt text](17.png)

Haga clic en la pestaña **Data Stores** para verlos nuevamente.




#### Exportación masiva de FHIR

Con Cloud Shell, exporte en masa los datos FHIR en **fhirstore1** al **primer conjunto de datos de BigQuery creado**:

```
gcloud healthcare fhir-stores export bq $FHIR_STORE_ID \
--dataset=$DATASET_ID \
--location=$LOCATION \
--bq-dataset=bq://$PROJECT_ID.$DATASET_ID \
--schema-type=analytics
```
Esto puede tardar un par de minutos en completarse.

Puede ver el progreso en la pestaña **Operaciones** en la Consola.

Haga clic en la pestaña **Data Stores** para volver a verlos una vez que se complete la operación.

![alt text](18.png)

#### - En Bigquery:

![alt text](22.png)


---

### 6.2 - Trabajamos con FHIR store desidentificado (de_id) → Datos desidentificados →  BigQuery (tabla: de_id)


#### Desidentificación de datos FHIR


1. Haga clic en el botón **Actions** para **fhirstore1** .

2. En el menú desplegable, seleccione **de-identify** .

3. Seleccione **dataset1** como el conjunto de datos y **de_id** como el almacén de datos de destino.

4. Haga clic en **Append** para que aparezca la ventana emergente.

5. Haga clic en **Next** .

6. Haga clic en **de-identify** .

7. Puede ver el progreso en la pestaña Operaciones en la Consola.

8. Haga clic en la pestaña **Data Stores** para volver a verlos una vez que se complete la operación.

Espere a que se complete esta operación antes de pasar al siguiente paso .

#### Que estamos haciendo aca ?

Ejecutamos la operación **De-identify** sobre `fhirstore1`, con destino `de_id`.  
Esto elimina o enmascara campos sensibles como nombre, apellido, dirección o fecha exacta de nacimiento.

![alt text](19.png)

![alt text](20.png)


#### Exportación masiva de FHIR

Con Cloud Shell, exporte masivamente los datos FHIR en **de_id** al **segundo conjunto de datos de BigQuery** creado anteriormente. Antes de ejecutarlo, asegúrese de que la exportación masiva anterior se haya completado.

```
gcloud healthcare fhir-stores export bq de_id \
--dataset=$DATASET_ID \
--location=$LOCATION \
--bq-dataset=bq://$PROJECT_ID.de_id \
--schema-type=analytics
```


![alt text](21.png)

 ![alt text](23.png)  


   

#
## Tarea 7. Exploración de datos en BigQuery


Comparar datos en tablas `Patient` de los dos datasets (`dataset1` y `de_id`).

1. Abra **BigQuery** desde el menú de navegación.
2. Debería visualizar los dos datasets creados recientemente: `dataset1` y `de_id`.

3. Haga clic en el ícono **+** para abrir una nueva pestaña del **Editor de consultas**.
4. Ingrese el siguiente comando SQL para consultar los datos de pacientes que fueron exportados desde los FHIR stores:




   ```sql
   -- ver los primeros 10 pacientes del dataset Patient

   SELECT
   id AS patient_id,
   name[safe_offset(0)].given AS given_name,
   name[safe_offset(0)].family AS family,
   birthDate AS birth_date
   FROM dataset1.Patient LIMIT 10
   ```
   ![alt text](10.png)


Después de ejecutar la consulta sobre los datos originales, podemos revisar los datos desidentificados exportados desde el **FHIR store desidentificado (`de_id`)**.

1. Abra una nueva pestaña en el **Editor de consultas** de BigQuery.
2. Ingrese el siguiente comando SQL para consultar los primeros 10 registros de pacientes desidentificados:


   ```sql
   SELECT
   id AS patient_id,
   name[safe_offset(0)].given AS given_name,
   name[safe_offset(0)].family AS family,
   birthDate AS birth_date
   FROM de_id.Patient LIMIT 10
   ```

   ![alt text](11.png)

### ¿Ves la diferencia en los datos? 

Al comparar los **datos originales (FHIR store (fhirstore1))** con los del **FHIR store desidentificado (`de_id`)**:

- **Nombre y apellido**: han sido eliminados o enmascarados.  
- **Fecha de nacimiento**: ha sido modificada para proteger la identidad del paciente.  
- **ID del paciente**: se mantiene, pero no contiene información sensible (no PHI).  

Esto permite trabajar con los datos para análisis o investigación sin comprometer la privacidad de los pacientes.

- **RECORDEMOS**: Desidentificación (de-identification): proceso de **eliminar o modificar** información que puede identificar a una persona (PHI – Protected Health Information).

#
## Tarea 8. Exportación de datos en streaming

En esta sección, se creará un **nuevo recurso de paciente** en el **FHIR store (fhirstore1)** y se exportará inmediatamente a **BigQuery** usando **streaming (Pub/Sub)**.

1. **Verificación inicial en BigQuery**  
   Primero, busque pacientes con apellido “Smith” en el dataset `dataset1`:

      ```sql
      SELECT   
      id AS patient_id,
      name[safe_offset(0)].given AS given_name,
      name[safe_offset(0)].family AS family,
      birthDate AS birth_date
      FROM `dataset1.Patient`
      where name[safe_offset(0)].family="Smith"
      ```
      ![alt text](12.png)

   Esta consulta no devolverá resultados, ya que todavía no se ha creado el paciente.

    Ahora, incorporará este paciente al conjunto de datos y realizará una nueva consulta para mostrar el recurso recién creado.

   Para permitir la exportación en tiempo real, se debe actualizar la configuración streamConfigs del FHIR store mediante una **solicitud PATCH**:

   ```sh
   curl -X PATCH \
      -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
      -H "Content-Type: application/json; charset=utf-8" \
      --data "{ 'streamConfigs': [ { 'bigqueryDestination': { 'datasetUri':
   'bq://$PROJECT_ID.$DATASET_ID', 'schemaConfig': { 'schemaType': 'ANALYTICS' } }
   } ] }" \
   "https://healthcare.googleapis.com/v1/projects/$PROJECT_ID/locations/$LOCATION/datasets/$DATASET_ID/fhirStores/$FHIR_STORE_ID?updateMask=streamConfigs"
   ```

   ### Qué hace este Comando:

      - Activa el streaming a BigQuery.

      - Cada recurso que se cree, actualice o elimine se publicará en un tópico Pub/Sub interno y luego se inyectará a BigQuery en tiempo casi real.



   Ahora, utilice la siguiente llamada **POST** para agregar el paciente **“Darcy Smith”** al **FHIR store fhirstore1**:

   ```sh
   curl -X POST \
      -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
      -H "Content-Type: application/fhir+json; charset=utf-8" \
      --data "{
         \"name\": [
         {
            \"use\": \"official\",
            \"family\": \"Smith\",
            \"given\": [
               \"Darcy\"
            ]
         }
         ],
         \"gender\": \"female\",
         \"birthDate\": \"1970-01-01\",
         \"resourceType\": \"Patient\"
      }" \
      "https://healthcare.googleapis.com/v1/projects/$PROJECT_ID/locations/$LOCATION/datasets/$DATASET_ID/fhirStores/$FHIR_STORE_ID/fhir/Patient"
   ```

   **Verificación en BigQuery**

   Ejecute nuevamente la consulta para pacientes con apellido “Smith”:

   ```sql
   SELECT
   id AS patient_id,
   name[safe_offset(0)].given AS given_name,
   name[safe_offset(0)].family AS family,
   birthDate AS birth_date
   FROM dataset1.Patient where name[safe_offset(0)].family='Smith'
   ```

   ![alt text](13.png)

#



#
## ✅ Conclusiones
Este lab muestra un flujo completo de **Data Engineering en salud**:
- Ingesta de datos clínicos desde Cloud Storage.  
- Organización en FHIR stores dentro de la Healthcare API.  
- Exportación masiva y en streaming a BigQuery.  
- Desidentificación de datos para cumplir con normativas de privacidad.  

De esta forma, se logra analizar información de salud en la nube sin comprometer la seguridad ni la confidencialidad de los pacientes.



---
---
- #### FHIR = Fast Healthcare Interoperability Resources / Recursos rapidos de interoperatividad Sanitaria


- #### HL7v2 = Health Level 7 version 2 / Nivel 7 de Salud versión 2

- #### DICOM = Digital Imaging and Communications in Medicine / Imágenes y Comunicaciones Digitales en Medicina

- #### MLLP = Minimal Lower Layer Protocol / Protocolo de Capa Inferior Mínima
#
### Resumen de estándares y protocolos

| Estándar / Protocolo | Tipo de dato            | Propósito                                         |
| -------------------- | ----------------------- | ------------------------------------------------- |
| FHIR                 | Datos clínicos JSON/XML | APIs modernas para interoperabilidad              |
| HL7v2                | Mensajes de texto       | Intercambio de datos hospitalarios clásicos       |
| DICOM                | Imágenes médicas        | Almacenamiento y transmisión de imágenes clínicas |
| MLLP                 | Protocolo de transporte | Enviar mensajes HL7v2 de forma segura y ordenada  |

#



## Referencias
- [FHIR](https://www.hl7.org/fhir/)  
- [HL7v2](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185)  
- [DICOM](https://www.dicomstandard.org/)  
- [Cloud Healthcare API](https://cloud.google.com/healthcare)  

👉 [Lab: Ingestión de datos FHIR con la API de Healthcare](https://www.cloudskillsboost.google/course_templates/697/labs/408057)


---


