# De-identify DICOM Data with the Healthcare API - GSP626


En este laboratorio, descubrirá y utilizará la funcionalidad de **desidentificación** de la API de Cloud Healthcare utilizando el modelo de datos de Imágenes digitales y comunicaciones en medicina (DICOM).





---

## En este laboratorio, usted:

Obtenga una comprensión general de la API de Cloud Healthcare y su función en la gestión de datos de atención médica.
Aprenda a crear conjuntos de datos y almacenes de API de Cloud Healthcare.
Importe y exporte datos DICOM utilizando la API de Cloud Healthcare. 

---

## 📝 Pasos del laboratorio

### Task 1. Crear un dataset de Healthcare

En este ejercicio, utilizará la interfaz de usuario para crear un conjunto de datos de API de Cloud Healthcare.

1. En la consola de Google Cloud, busca **Healthcare** en la barra superior.  
2. Haz clic en **Enable** para activar la **Cloud Healthcare API**.  
3. En el navegador de Healthcare selecciona **Create Dataset**.  
4. Nombra el dataset `dataset1`, elige la región **REGION** y haz clic en **Create**.  

✅ Dataset creado.

![alt text](6.png)
---
---
![alt text](1.png)
---
![alt text](9.png)

---

### Task 2. Configurar permisos IAM
1. Ve a **IAM & Admin > IAM**.  
2. Marca **Include Google-provided role grants**.  
3. Localiza la cuenta de servicio de Healthcare (`@gcp-sa-healthcare.iam.gserviceaccount.com`) y edítala.  
4. Agrega los roles:  
   - **Storage Object Admin**  
   - **Healthcare Dataset Administrator**  
   - **Healthcare DICOM Editor**  
5. Guarda los cambios.  

✅ Permisos configurados.
---
![alt text](7.png)
---

### Task 3. Habilitar registros de acceso (Audit Logs)
1. En **IAM & Admin**, entra en **Audit Logs**.  
2. Busca **Cloud Healthcare** y selecciónalo.  
3. En el panel derecho, marca:  
   - **Data Read**  
   - **Data Write**  
4. Haz clic en **Save**.  

✅ Auditoría de accesos habilitada.

#### ✅ ¿Para qué sirve?

se hace para que cada acceso o modificación a los datos de salud quede registrado en los **Audit Logs de Cloud Logging**, asegurando control, seguridad y cumplimiento normativo.


---
![alt text](8.png)
---

### Task 4. Definir variables en Cloud Shell
En Cloud Shell, define las variables que usarás en el laboratorio:

```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION="REGION"
export DATASET_ID=dataset1
export DICOM_STORE_ID=dicomstore1
```

---

### Task 5. Crear Data Stores

La API de Cloud Healthcare permite acceder y gestionar datos médicos mediante una API REST, donde cada almacén se identifica por proyecto, ubicación, conjunto de datos, tipo y nombre.

Crea un DICOM store con:

```sh
gcloud beta healthcare dicom-stores create $DICOM_STORE_ID \
  --dataset=$DATASET_ID --location=$REGION
```
Para ver el Almacen recien creado : 

  **Menú principal (☰) → Healthcare API → Dataset → DICOM stores.**

![alt text](10.png)

También puedes usar curl para crear otro almacén FHIR secundario utilizando el siguiente comando::

```sh
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json; charset=utf-8" \
"https://healthcare.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID/dicomStores?dicomStoreId=dicomstore2"
```

![alt text](11.png)

✅ Data stores creados.

---

### Task 6. Importar datos DICOM

En esta sección, importará datos del conjunto de datos de radiografías de tórax del NIH a un almacén DICOM:

```sh
gcloud beta healthcare dicom-stores import gcs $DICOM_STORE_ID \
  --dataset=$DATASET_ID --location=$REGION \
  --gcs-uri=gs://spls/gsp626/LungCT-Diagnosis/R_004/*
```

✅ Datos importados.(pero NO los puedo visualizar)

---

### Task 7. Configurar el visor OHIF


El visualizador de la Open Health Imaging Foundation (OHIF) es un visualizador de imágenes médicas de código abierto y basado en la web. En este laboratorio, utilizará el visualizador de OHIF para visualizar su conjunto de datos DICOM.

Los siguientes pasos le guiarán a través de la configuración de OHIF Viewer para ver su conjunto de datos:


1. Ve a **APIs & Services > OAuth Consent Screen**.

2. Seleccionar **Branding** --->  **Get started**

    - App name: **QL-de-identify**

    - User support email: tu email de estudiante

    - Developer contact: mismo email


3. **Create**


![alt text](12.png)
![alt text](13.png)


4. Vaya a la página de **Data Access** ( en el panel ,a la izquierda), haga clic en **ADD OR REMOVE SCOPES** .

5. Desplácese hasta la parte inferior de la ventana emergente hasta la sección **Manually add scopes**.

6. Agrega los scopes manualmente:
```
https://www.googleapis.com/auth/cloudplatformprojects.readonly
https://www.googleapis.com/auth/cloud-healthcare
```
![alt text](14.png)


7. Haga clic en **Add to table** y luego haga clic en **Update** .

8. Haga clic en **Save**


A continuación, necesitará un **OAuth Client ID** para conectar **OHIF Viewer** a sus recursos de **Cloud Healthcare** .

9. Seleccione **Credentials** en el menú **APIS & Services** .

10. En la página **Credentials** , haga clic en **+ Create Credentials > OAuth Client ID** :

![alt text](15.png)

11. Para su **Application Type** , elija **Web application**.


12. Entonces, por ahora, deje todo como predeterminado y haga clic en **Create** .

    Ahora verá su **Client ID** y su **Client Secret** en la siguiente **ventana**.

13. Haga clic en **Ok** para cerrar la ventana.

Ahora, implemente el contenedor **OHIF Viewer** en Cloud Run y ​​conéctelo con su **ID de cliente OAuth**.

Para simplificar la configuración, la imagen de Docker de OHIF Viewer ya existe en el registro de contenedores de un proyecto al que tiene acceso, por lo que puede implementar el contenedor directamente en Cloud Run .

14. En Cloud Shell , implemente el contenedor OHIF Viewer en Cloud Run con este comando sustituyendo **PASTE-CLIENT-ID-HERE** el ID de cliente del cliente OAuth que acaba de crear:


```sh
gcloud run deploy ohif-viewer \
  --image=gcr.io/qwiklabs-resources/ohif-viewer:latest \
  --platform=managed --region=$REGION \
  --allow-unauthenticated \
  --set-env-vars=CLIENT_ID=[TU-CLIENT-ID] \
  --max-instances=3
```
![alt text](16.png)

15. Si se le solicita habilitar la API de Cloud Run , ingrese **Y** y continúe.
Una vez que se complete la implementación de Cloud Run, recibirá una URL de servicio única similar a esta:

![alt text](17.png)

16. Ahora puede regresar a su ID de cliente OAuth y actualizar los dominios con esta URL de servicio .

17. Si todavía no se encuentra en la página Credenciales , seleccione API y servicios > Credenciales en el menú de Navegación en la consola de Cloud.

18. Edite su ID de cliente haciendo clic en el ícono de lápiz.

    El ícono de lápiz resaltado junto al ID de cliente en la página de ID de cliente de OAuth 2.0
![alt text](18.png)

19.Agregue su URI de servicio único a Orígenes de Javascript autorizados .

20.Agregue su URI de servicio único **+ /callbacka** las URI de redireccionamiento autorizadas .

![alt text](19.png)

21.Haga clic en **Save** .

✅ OHIF Viewer listo.



---
### Task 8. De-identificación de datos

La **de-identificación** elimina datos sensibles de las imágenes médicas.
La desidentificación (redacción o transformación) de datos sensibles suele ser un paso importante en el preprocesamiento de datos de salud para que estén disponibles para análisis, modelos de aprendizaje automático y otros casos de uso. La API de Cloud Healthcare permite desidentificar los datos almacenados en el servicio, lo que facilita el análisis por parte de investigadores o el análisis de aprendizaje automático para análisis avanzados de anomalías.


1. Primero, dirígete a la URL del servicio de tu aplicación ohif-viewer Cloud Run e inicia sesión con tus credenciales de laboratorio. Si has perdido la URL de tu servicio, puedes encontrarla con este comando:

    ```
    gcloud run services list --platform managed
    ```

2. Una vez en la página **OHIF-Viewer** , seleccione su ID de proyecto para el proyecto .

    ![alt text](20.png)

3. Seleccionar **REGIÓN** para la ubicación.

4. Seleccione **dataset1** para su conjunto de datos.

5. Seleccione **dicomstore1** en la ventana DICOM Store.

![alt text](21.png)

Verá una entrada, **R_004** con información sobre su número de identificación, fecha de estudio y descripción:

6. Haga clic en la entrada para inspeccionarla más a fondo y ver las imágenes asociadas.

7. Este conjunto de datos contiene imágenes preoperatorias del tórax. Puede desplazarse por ellas para verlas todas.

![alt text](24.png)
![alt text](22.png)

![alt text](23.png)

8. Cuando haya terminado de verlo, presione el botón **Back** en su navegador para regresar al menú principal de **OHIF-Viewer** .

A continuación, desidentificará este conjunto de datos.


9. Regrese a Cloud Shell y emita la siguiente solicitud para desidentificar el conjunto de datos::

```sh
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json; charset=utf-8" \
  --data "{
    'destinationDataset': 'projects/$PROJECT_ID/locations/$REGION/datasets/de-id',
    'config': {
      'dicom': {
        'filterProfile': 'ATTRIBUTE_CONFIDENTIALITY_BASIC_PROFILE'
      },
      'image': {
        'textRedactionMode': 'REDACT_NO_TEXT'
      }
    }
  }" \
"https://healthcare.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID:deidentify"
```
![alt text](25.png)

10. Puede emitir una solicitud de descanso para verificar el estado de una operación de ejecución prolongada, reemplazándola `<operation-ID>` con el ID de operaciones emitido en la salida anterior:

```
curl -X GET \
"https://healthcare.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID/operations/<operation-id>" \
-H "Authorization: Bearer "$(sudo gcloud auth print-access-token) \
-H 'Content-Type: application/json; charset=utf-8'

```
Si ve esto `"done": trueen` la salida del comando anterior, puede estar seguro de que su operación se ha completado.

![alt text](26.png)

Una vez completada la operación, de-idaparecerá un nuevo conjunto de datos en la página de interfaz de usuario de atención médica en la consola.

11. Confirme que se ha redactado la información identificable volviendo a `OHIF-Viewer` la pestaña de su navegador y seleccionando el botón **Change DICOM Store** .

12. En la ventana que aparece, seleccione su **Project ID** de Qwiklabs como Proyecto.

13. Seleccionar `REGIÓN` para la ubicación.

14. Seleccione **de-id** como el conjunto de datos.

15. Seleccione **dicomstore1** para la tienda DICOM.

Ahora verá una entrada en la Tienda DICOM, pero se han eliminado la información/etiquetas externas:

    Seleccione la entrada para confirmar que son las mismas imágenes copiadas del conjunto de datos anterior pero con la mayor parte de su información eliminada



✅ Dataset de-identificado.


![alt text](27.png)
![alt text](28.png)
![alt text](29.png)

---
#

### Task 9. Convertir imágenes DICOM

Crea un bucket en la región del lab.

1. Ir a **Cloud Storage > Buckets**

2. Haga clic en **Create bucket.**

3. Establezca el tipo de ubicación en Región y seleccione la región `REGIÓN`.

4. Haga clic en **Create** .


5. Usando Cloud Shell exporta la variable para el bucket recién creado, reemplazándola con el nombre del bucket:

```
export BUCKET_ID=<name of bucket>

```


Ahora puedes exportar las imágenes DICOM en JPEG o PNG usando un `gcloud` comando.

6. Exportar las imágenes DICOM a JPEG:

```sh
gcloud beta healthcare dicom-stores export gcs $DICOM_STORE_ID --dataset=$DATASET_ID --gcs-uri-prefix=gs://$BUCKET_ID/ --mime-type="image/jpeg; transfer-syntax=1.2.840.10008.1.2.4.50" --location=$REGION

```


**OR**

7. Exportar las imágenes DICOM a PNG:

```sh
gcloud beta healthcare dicom-stores export gcs $DICOM_STORE_ID --dataset=$DATASET_ID --gcs-uri-prefix=gs://$BUCKET_ID/ --mime-type="image/png" --location=$REGION

```

8. En la consola de Cloud, desde el menú de Navegación , navegue hasta **Cloud Storage** y haga clic en su  bucket.

9. Seleccione una carpeta, haga clic en una imagen y luego en la URL del enlace. Esto descargará la imagen.

10. Puede comprobar la extensión del archivo para verificar que su archivo sea correcto o hacer clic en la imagen para verlo.



✅ Imágenes exportadas en JPEG o PNG.

---

📌 Conclusión

En este laboratorio aprendiste a:

- Crear datasets y stores en Cloud Healthcare API.

- Configurar permisos y auditoría.

- Importar y visualizar imágenes DICOM con OHIF Viewer.

- Aplicar de-identificación para anonimizar datos.

- Exportar imágenes a formatos estándar.

Esto demuestra cómo usar Google Cloud para manejar datos médicos de manera segura y compatible con la industria.