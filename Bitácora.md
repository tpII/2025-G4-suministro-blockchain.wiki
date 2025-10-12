# Bienvenidx a la bitácora del repositorio 2025-G4-suministro-blockchain

***
## Agosto
### 18/08/2025
* Formación del grupo: 
    * Lola Dell'Oso (03088/5) 
    * Federica Montagna (02849/9)
    * Juliana Soto (03157/1)

### 22/08/2025
* Asignación del proyecto _G4. Continuación del proyecto G5: Sistema de seguimiento de la cadena de suministro
con múltiples organizaciones en Hyperledger Fabric_.

### 23/08/2025
* Apertura del repositorio del grupo G5 del año 2023 (https://github.com/tpII/2023-G5-BLOCKCHAIN).

* Instalación de prerrequisitos establecidos en el repositorio.

### 25/08/2025
* Lectura de la [Bitácora](https://github.com/tpII/2023-G5-BLOCKCHAIN/wiki/Bitacora) del proyecto G5 del año 2023.

### 28/08/2025
* Se recibió el informe final del grupo G5 del año 2023.

### 29/08/2025
* Lectura del informe final del grupo G5 del año 2023.

### 30/08/2025
* Se intentó crear la blockchain siguiendo las instrucciones de la bitácora, pero se descubrieron incompatibilidades entre versiones de Hyperledger Fabric, Fabric CA, las imágenes Docker y los binarios del test-network.


***
## Septiembre

### 01/09/2025
* Inicio del plan de proyecto
    * Se inicia la escritura del plan de proyecto 2025 basado en el plan de proyecto del año 2023.

### 02/09/2025
* Se crea la blockchain con 3 organizaciones.
  
* Problemas de autenticación con la API.

### 04/09/2025
* Creación y actualización de la bitácora.

* Se intenta levantar la aplicación web, pero se encuentran incompatibilidades de versiones y servicios deprecados.

* Ante las continuas dificultades de instalación debido a incompatibilidades de versiones y servicios deprecados u obsoletos, se decide actualizar el proyecto a las últimas versiones estables disponibles. 

### 05/09/2025
* Investigación de instalación de Hyperledger Fabric.

### 06/09/2025
* Instalando de cero, se tienen los mismos problemas. 
  * Certificados que no se hacen.
  * La red fabric_test cambia de configuración de IP, y necesita ser recreada.
  
### 10/09/2025
* Se completa el informe del Plan de Proyecto y se inicia con la presentación y el video solicitado.
* Se investiga sobre los problemas obtenidos, pero las soluciones encontradas no tienen éxito.

### 14/09/2025
* Entrega del Plan de Proyecto

### 18/09/2025
* Devolución del Plan de Proyecto.
* Se decide volver a los archivos originales del proyecto y volver a intentar replicar el proyecto.  
  
* Recepción de materiales
    * Microcontrolador ESP8266
    * Lector RFID RFC522
    * Tag RFID
    * Sensor DHT11
    * Jumpers
    * Soporte para lector RFID

### 19/09/2025
* Se logra levantar la aplicación con una blockchain funcional.
  * Se logra registrar un nuevo usuario Productor.
  * Se logra registrar un nuevo usuario Transportista.
  * Se logra registrar un nuevo usuario Cliente.
  
* Se empieza con el testeo de los materiales:
    * El archivo TP2-ESCANER-RFID.ino desarrollado por el grupo G5 del año 2023 está implementado usando un microcontrolador ESP32, por lo que se modifican las librerías y pines necesarios para que funcione en un ESP8266.
    * Conexión a WiFi exitosa
    * Conexión con MQTT Broker exitosa
    * Problemas con el lector RFID: el microcontrolador no lo detecta, se sospecha de algún cable defectuoso.


### 20/09/2025 
* Se continúa con el testeo de los materiales:
  * Lector RFID: se descubrió que la terminal D0 del ESP8266 no funciona. Al modificar el puerto, el lector funcionó.

* Se decidió mantener ambas implementaciones en el mismo archivo TP2-ESCANER-RFID.ino del ESP32 y del ESP8266, utilizando directivas del preprocesador para seleccionar la versión correspondiente según la placa.
  
* Problemas con la aplicación: se descubren incompatibilidades en la comunicación de la app (WebSocket vs Polling), y también una incompatibilidad entre python 3.12 y la librería eventlet. Se investigan estos problemas.  

### 22/09/2025
* Se realizaron distintos intentos para solucionar los problemas de incompatibilidad en la aplicación, sin éxito.

### 23/09/2025
* Se descubrió que la IP configurada para la API era incorrecta: la IP de WSL no es la misma que la de la PC.
* Al iniciar sesión como Productor e intentar crear un nuevo asset, la página devuelve un código de error 401, comunicado como "Error: No autorizado. Se requiere autenticación.".

### 24/09/2025
* Se comprueba que como Transportista, se tiene el mismo error. 

### 30/09/2025
* Se comprueba que el dht11 funciona.
* Se resuelve el problema de autenticación, pero ahora hay un error interno del servidor (código 500): está fallando la integración con la blockchain.
  * Las API_KEYS están duplicadas en dos archivos .env, tienen que tener los mismos valores.

***
## Octubre

### 03/10/2025
* Se tuvo una reunión de seguimiento con el ayudante.

### 06/10/2025
* Se comienza a redactar el Informe de Avance de octubre.

### 10/10/2025
* Se toman capturas de pantalla del software del sistema e imágenes de los componentes de hardware.

### 12/10/2025
* Se termina de redactar el Informe de avance.
* Se realiza el video que muestra el funcionamiento del sistema.