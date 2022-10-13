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