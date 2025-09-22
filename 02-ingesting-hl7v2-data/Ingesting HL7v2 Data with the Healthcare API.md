# Ingesting HL7v2 Data with the Healthcare API - GSP628

## Descripción general
En este laboratorio descubrirá y utilizará la funcionalidad básica de la API de Cloud Healthcare mediante mensajes HL7v2.

### Objetivo:

Ingerir mensajes **HL7 v2** en Google Cloud Healthcare API, usando el **MLLP Adapter** como puente, y validar que los mensajes llegan al HL7v2 store y disparan notificaciones por Pub/Sub.


### Conceptos clave

- **HL7 v2**: estándar para mensajes clínicos (admisión, alta, órdenes, resultados, etc.).

- **MLLP (Minimal Lower Layer Protocol)**: protocolo de transporte típico para HL7 v2 sobre TCP; usa SB (0x0B) como inicio y EB (0x1C) + CR (0x0D) como fin de mensaje.

- **Healthcare API (Dataset & Stores)**: datasets contienen stores de distintos “modos” (FHIR, DICOM, HL7v2), cada uno con su API.

- **Service Agent:** cuenta gestionada por Google que opera recursos de Healthcare en tu proyecto; necesita permisos claros.



#
## Tarea 1. Crear un conjunto de datos de atención médica
- En la Consola en la nube, desde el Menú de navegación , desplácese hacia abajo hasta la sección **Análisis**, luego seleccione **Healthcare** y haga clic en **Habilitar**.

- Haga clic en **Create Dataset** .


    ![alt text](4.png)


- Nombra el conjunto de datos como : **dataset1**, dentro de la región **REGIÓN** y haga clic en **Create**.

    ![alt text](7.png)


#

## Tarea 2. Configurar permisos de IAM

- Navegue a **IAM y administrador > IAM** 

- En la página IAM , seleccione la casilla **Include Google-provided role grants** .

- Para editar los permisos de su **Cloud Healthcare Service Agent** , localícelo en la lista de IAM y seleccione el icono del lápiz. La cuenta de servicio tendrá el dominio `@gcp-sa-healthcare.iam.gserviceaccount.com`.



- Haga clic en **add another role** en el cuadro de diálogo y luego seleccione el rol apropiado.
    - **BigQuery > BigQuery Admin**
    - **Cloud Storage > Storage Object Admin**
    - **Cloud Healthcare > Healthcare Dataset Administrator**
    - **Pub/Sub > Pub/Sub Publisher**

Cuando se hayan agregado todos los roles anteriores, haga clic en **Save** para confirmar las actualizaciones.

![alt text](5.png)

![alt text](6.png)
#

## Tarea 3. Definir las variables necesarias

En Cloud Shell, ejecute lo siguiente para configurar las variables necesarias para este laboratorio:

```sh
export PROJECT_ID=`gcloud config get-value project`
export REGION=REGION
export DATASET_ID=dataset1
export FHIR_STORE_ID=fhirstore1
export DICOM_STORE_ID=dicomstore1
export HL7_STORE_ID=hl7v2store1
```
#

## Tarea 4. Crear un tema y una suscripción de Cloud Pub/Sub

Debe configurar un **topico** de Cloud Pub/Sub con su **HL7v2 store** para recibir notificaciones cuando se ingieran mensajes.

Crea un tema usando el siguiente comando:

```sh
## crea un tópico de Pub/Sub en Google Cloud llamado hl7topic

gcloud pubsub topics create projects/$PROJECT_ID/topics/hl7topic
```  

Esto devolverá:

 ![alt text](1.png) 

Suscríbete al tema usando el siguiente comando:

```sh
## crea una suscripción a un tópico de Pub/Sub

gcloud pubsub subscriptions create hl7_subscription --topic=hl7topic
```
Esto devolverá:

![alt text](2.png)

![alt text](8.png)

#

## Tarea 5. Crear almacenes de datos

La **Cloud Healthcare API** permite almacenar, acceder y gestionar datos clínicos de acuerdo con estándares del sector salud.  
Cada **almacén (store)** se identifica mediante:  

- **Proyecto** (`PROJECT_ID`)  
- **Ubicación** (`REGION`)  
- **Dataset** (`DATASET_ID`)  
- **Tipo de almacén** (FHIR, DICOM, HL7v2)  
- **Nombre del almacén** (`STORE_ID`)  

En particular:  
- **FHIR** → historias clínicas electrónicas estructuradas.  
- **DICOM** → imágenes médicas.  
- **HL7v2** → mensajes de interoperabilidad entre sistemas hospitalarios.  

---

## 📂 HL7v2 en Google Cloud

La API de **HL7v2** permite:  
- Leer mensajes clínicos HL7v2.  
- Buscar mensajes mediante criterios de mensaje o segmentos.  
- Integrar mensajes con sistemas externos mediante **Pub/Sub**.

### Crear un almacén HL7v2

Ejecuta el siguiente comando para crear un store HL7v2:

```sh
gcloud healthcare hl7v2-stores create $HL7_STORE_ID \
  --dataset=$DATASET_ID \
  --location=$REGION \
  --notification-config=pubsub-topic=projects/$PROJECT_ID/topics/hl7topic
```
![alt text](9.png)
#

## Tarea 6. Configuración del adaptador MLLP y conexión a la HL7v2 Store en la nube

El **MLLP Adapter** (Minimal Lower Layer Protocol Adapter) es un componente que permite a sistemas hospitalarios tradicionales enviar mensajes HL7v2 a Google Cloud:  

- **Entrada:** recibe mensajes HL7v2 a través de MLLP (protocolo usado por sistemas hospitalarios).  
- **Transformación:** los encapsula y los adapta al formato esperado por la **Cloud Healthcare API**.  
- **Salida:** los almacena en un **HL7v2 Store** en la nube.  

📍 El MLLP Adapter se ejecuta como un **contenedor Docker**, y también puede desplegarse en un clúster de **GKE** para escenarios productivos.

---

###  Descargar la imagen del MLLP Adapter

El contenedor ya está disponible en el registro público de Google Cloud Healthcare.  
Para obtenerlo, ejecuta:

```sh
# descarga la imagen más reciente del MLLP Adapter

docker pull gcr.io/cloud-healthcare-containers/mllp-adapter:latest
```

Esto puede tardar varios minutos en completarse.

Cuando finalice, aparecerá un banner con los detalles de los resultados:

![alt text](3.png)

#

## Tarea 7. Pruebas

La forma más sencilla de testear la configuración sin exponer el servidor a Internet es ejecutar el contenedor del **MLLP Adapter** con **port-forwarding**.

Ejecuta en Cloud Shell:

```
docker run \
    --network=host \
    gcr.io/cloud-healthcare-containers/mllp-adapter \
    /usr/mllp_adapter/mllp_adapter \
    --hl7_v2_project_id=$PROJECT_ID \
    --hl7_v2_location_id=$REGION \
    --hl7_v2_dataset_id=$DATASET_ID \
    --hl7_v2_store_id=$HL7_STORE_ID \
    --export_stats=false \
    --receiver_ip=127.0.0.1 \
    --pubsub_project_id=$PROJECT_ID \
    --pubsub_subscription=hl7_subscription \
    --mllp_addr=127.0.0.1:2575 \
    --logtostderr
```
### Qué hace este comando:

- Levanta el contenedor del MLLP Adapter.

- Se conecta al HL7v2 Store definido por $PROJECT_ID, $REGION, $DATASET_ID, $HL7_STORE_ID.

- Escucha mensajes entrantes por MLLP en localhost:2575.

- Envía los mensajes recibidos a la Cloud Healthcare API.



### Preparar cliente de pruebas

- Abre una segunda pestaña de Cloud Shell.

- Instala Netcat (herramienta para enviar mensajes por TCP):

    ```sh
    sudo apt update
    sudo apt install netcat-traditional
    ```

Escriba **"y"** cuando se le solicite confirmar esta acción.

- Netcat permite:

    - Conectarse a un puerto TCP/UDP (127.0.0.1:2575 en nuestro caso).

    - Enviar mensajes manualmente o desde un archivo (como un mensaje HL7).

- La versión traditional es importante porque soporta mejor ciertas opciones de envío que el MLLP Adapter requiere.


Descarga el archivo de ejemplo HL7v2:

```sh
curl https://cloud.google.com/healthcare-api/docs/resources/hl7v2-mllp-sample.txt --output hl7v2-mllp-sample.txt
```
![alt text](12.png)

En la misma carpeta donde descargaste el archivo, ejecuta:

```sh
echo -n -e "\x0b$(cat hl7v2-mllp-sample.txt)\x1c\x0d" | nc localhost 2575
```

- `\x0b` y `\x1c\x0d` son los delimitadores **MLLP** obligatorios para enmarcar un mensaje HL7v2.

- El archivo `hl7v2-mllp-sample.txt` contiene un mensaje de ejemplo **HL7v2**.

- `nc localhost 2575` envía el mensaje al puerto donde escucha el **MLLP Adapter**.

Si todo funciona, verás una respuesta **ACK** similar a:

![alt text](14.png)

Esto confirma que el mensaje fue recibido e insertado en el **HL7v2 Store**.


Regrese a la primera pestaña de Cloud Shell y verifique el envío del mensaje mediante la salida. Debería haber líneas para marcar, aceptar, enviar y enviar el mensaje correctamente.

![alt text](13.png)

Aún en la primera pestaña de Cloud Shell, cierre la aplicación Docker en ejecución con **Ctrl+C**.

Para confirmar que el mensaje quedó almacenado en la Healthcare API:

```sh
curl -X GET \
     -H "Authorization: Bearer "$(gcloud auth print-access-token) \
     -H "Content-Type: application/json; charset=utf-8" \
     "https://healthcare.googleapis.com/v1/projects/$PROJECT_ID/locations/$REGION/datasets/$DATASET_ID/hl7V2Stores/$HL7_STORE_ID/messages"
```

El resultado será el siguiente:

![alt text](15.png)

---

✅ Resumen

- Levantamos el MLLP Adapter con Docker en modo local.

- Usamos Netcat para enviar un mensaje HL7v2 de prueba.

- El mensaje fue recibido, transformado y almacenado en el **HL7v2 Store** de la Cloud Healthcare API.

- Confirmamos la ingesta listando los mensajes vía API REST.