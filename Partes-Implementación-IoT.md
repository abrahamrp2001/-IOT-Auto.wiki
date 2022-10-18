# Partes de Implementación IoT
En la implementación de un componente IoT y Azure como gestor de nube, se identifican los siguientes componentes:

## 1. Sensores
En el apartado de sensores se tiene implementado un sensor de referencia [BME280](https://www.mouser.com/datasheet/2/783/BST-BME280-DS002-1509607.pdf), Este es capaz de medir presión, temperatura y humedad. Para este caso solo se obtienen los datos de temperatura y humedad, que son enviados al recurso de Azure.

![image](https://user-images.githubusercontent.com/48213179/195666205-fcfe523d-ef2b-43c0-82c8-80b0558920f9.png)

## 2. Sistema integrado 
Para la parte de sistemas integrados se dividen en 2 partes:
### a. Hardware
El hardware usado manejamos el sensor previamente mencionado, una Raspberry Pi, que es la encargada de realizar la conexión con el recurso de Azure, una protoboard para realizar las conexiones entre el sensor y la Raspberry Pi y un led que realiza la función de indicar el envío de mensajes.
### b. Software
El software utilizado se divide en la parte de Node.Js la cuas es ejecutada en la Raspberry Pi y se encarga de interpretar los datos recolectados por el sensor y enviarlos al IoT Hub de Azure. La segunda pare es el Hub IoT de Azure funcionando como una PaaS, aquí nos presenta un dashboard con todos los mensajes realizados y el contenido de cada uno de estos, permitiendo un amplio control.
![image](https://user-images.githubusercontent.com/48213179/196499763-fe2663c9-4a40-4758-bc2d-12d4649d2c44.png)

# Conectividad
Para el apartado de conectividad se identificó lo siguiente:

## 1.
La conexión entre los dispositivos se realizó mediante el protocolo MQTT, es cual es un protocolo de comunicación M2M (maquina a maquina). Este es basado en en TCP/IP el cual siempre mantiene activa entre las maquinas y reutiliza el mismo canal y solo finaliza hasta que el cliente cierra el canal.

## 2.
Para el apartado de envio de señales se realizo mediante el Raspberry Pi Web Cliente, este es el encargado de realizar los envios de información a la platadoforma de Azure.

## 3. 
Para la conexión entre el sensor y la Raspberry Pi se realizo mediante cables con ayuda de una protoboard.
![image](https://user-images.githubusercontent.com/48213179/196502236-9d98e89c-25b9-4783-8cfb-4443efc1e651.png)

# Análisis de Datos
En el apartado de análisis de datos se realizo gracias a la plataforma de Azure, la cual nos brinda un control completo sobre los mensajes recibidos y el envio de estos.
![image](https://user-images.githubusercontent.com/48213179/196502721-00aa69b9-94c5-402a-a25e-adfbd1b44a15.png)

Aqui nos permite revisar la cantidad de datos recibidos para cada uno de los dispositivos conectados al IoT Hub, Obteniendo datos como la cantidad de mensajes recibidos, los dispositivos conectados, cantidad de mensajes totales; todo en rangos de de 1 hora hasta 30 días.

# Proceso de Uso
Para utilizar esta herramienta tenemos 3 partes esenciales:
## 1. Creación IoT Hub Azure
Para la creación necesitamos una cuenta en Azure, en la cual crearemos un nuevo recurso, el IoT Hub
![image](https://user-images.githubusercontent.com/48213179/196504464-a66f7195-4aff-4cbe-96d7-b24eea5722bb.png)

Despues se configura el recurso comenzando por el nombre y pasado por apartado de network y management hasta finalizar.
![image](https://user-images.githubusercontent.com/48213179/196504678-2ea8928f-23a5-4e47-b75c-17e1bf7e691d.png)

Seguido a esto se creara un recurso, el cual es el encargado de realizar la conexión con el dispositivo IoT físico.
![image](https://user-images.githubusercontent.com/48213179/196504860-86328eb9-bc37-483d-98ee-11e8c447df6b.png)

Para finalizar necesitaremos obtener la Key que es la que identifica la conexión a realizar.
![image](https://user-images.githubusercontent.com/48213179/196505045-97b3f20f-3748-45be-a1ce-4b548a2a5797.png)

## 2. Dispositivo Físico.
Primero debemos configurar nuestro dispositivo de Iot, en este caso se utilizo una simulación en la cual se conectó la Raspberry Pi con el sensor, de la siguiente manera: 
![image](https://user-images.githubusercontent.com/48213179/196503636-2519ddce-6b58-411e-8804-978d1db69469.png)

Con esta instalación seremos capaces de obtener la información del sensor.

## 3. Configuración de Software
Finalmente necesitamos configurar el software del dispositivo físico y como se realizará la conexión.

Primero necesitamos definir las variables tanto de los puertos de conexión física, como la parte de conectividad con la plataforma.

![image](https://user-images.githubusercontent.com/48213179/196505732-ed28db5c-3a1e-45c0-a708-7bd1a3cc1a96.png)

Despues de esto se configuran las funciones principales, estas son la creación del mensaje y la funcion de envío de mensaje.

![image](https://user-images.githubusercontent.com/48213179/196505885-db600ed6-3936-457e-9999-6821f2309650.png)

Se escriben las funciones de inicio y finalización de mensajes.

![image](https://user-images.githubusercontent.com/48213179/196506140-17178087-4b5f-45b0-a7e8-27931cfb8f27.png)

Por ultimo las funciones de mensaje recibido, inicio de conexión y una funcion de indicación de conexion y estado mediante un led.

![image](https://user-images.githubusercontent.com/48213179/196506530-41f6c878-fdbe-49d8-bcad-42e21c1cf52b.png)

Con esto obtendremos al correr el programa los mensajes exitosos impresos en consola. 

![image](https://user-images.githubusercontent.com/48213179/196506660-7b148587-1d9d-4524-b0ee-672e35327221.png)

# Referencias
1. ¿Qué es MQTT? Su importancia como protocolo IoT. (2019, 17 abril). Luis Llamas. Recuperado 16 de octubre de 2022, de https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/
2. https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-raspberry-pi-web-simulator-get-started?classId=53fd5eb6-00ea-407b-a9f9-002b95549737&assignmentId=41f1cf25-871e-4e3c-bc00-6b398210cc29&submissionId=f40c0fc7-fbfa-9235-f2b8-4f3f6e007017
3. Raspberry Pi Azure IoT Web Simulator. (s. f.). Recuperado 18 de octubre de 2022, de https://azure-samples.github.io/raspberry-pi-web-simulator/ 



