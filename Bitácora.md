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
  
### 22/10/2025
* Al intentar retomar el proyecto, una de las computadoras tuvo que reiniciar la red debido a que los contedores peer se habían eliminado. Aprovechando esta situación, se grabaron las salidas de los errores registrados:
  * [Incompatibilidad en la configuración de IP al momento de levantar la red](https://drive.google.com/file/d/1101Ig0h28O0gM1nZ_U5MaZRIapviYLTd/view?usp=drive_link)
    * Se puede ver que se realizó la limpieza de forma correcta con el comando ```bash ./network.sh down```, pero al levantar la red con ```bash ./network.sh up createChannel -c mychannel -ca -s couchdb ``` la terminal muestra:
      * Los contenedores CA se crean exitosamente.
      * La red "fabric-test" necesita recrearse porque cambió la opción "com.docker.network.enable_ipv4".
      * La organización 1 quiso unirse al canal, pero no pudo.
    * Adicionalmente, ejecutando luego ```docker ps```, se muestra que únicamente se crearon los contenedores CA (ca_orderer, ca_org1 y ca_org2). 

### 23/10/2025
* Queriendo mostrar los distintos errores que puede haber al levantar la red, se siguió haciendo el alta y baja de la misma. Sin embargo, se volvió a notar que la blockchain eventualmente levanta sin ninguna razón aparente. 
  
* Se descubre que al iniciar sesión sin haber registrado algún usuario, Flask devuelve "Método no permitido". Se sospecha de alguna modificación errónea en algún archivo.

### 25/10/2025
* Se siguió buscando soluciones al problema de comunicación entre la API y la blockchain.
  * Se desarrollaron sitios web muy simples para probar únicamente esta comunicación, sin éxito.  

### 29/10/2025
* Analizando nuevamente el código (y de forma más profunda), se descubrió que se había deshabilitado la función de discovery del Gateway de HLF, imposibilitándole a la API descubrir la topología de la red. Al volver a habilitarla, la aplicación anduvo perfectamente.
  
### 30/10/2025
* Se decidió modificar la interfaz de la aplicación. 

### 31/10/2025
* El error "Método no permitido" (405) se debía a que el frontend enviaba la solicitud a la ruta "/", cuando el encargado de gestionar las peticiones era "/login".

***
## Noviembre

### 05/11/2025
* Se empezó el segundo informe de avance.
  
### 06/11/2025
* Ante la sugerencia del docente, empezamos a averiguar cosas adicionales que se puedan desarrollar en lo que queda de la cursada.

### 07/11/2025
* Ideas:
  * Implementar la eliminación de un asset por parte del Productor.
  * Alertas automáticas cuando el sensor DHT detecta condiciones críticas.
  * Visualización del estado histórico del producto a partir de gráficos que permitan un análisis rápido del mismo.
  * Exportación de datos en distintos formatos (CSV, PDF).
  
* Se realizó una nueva verificación de la aplicación, y se encontraron algunos errores:
  * Al crear un asset con un ID ya cargado, la API mostraba respuesta exitosa cuando el backend informaba del error en la consola.
  * La aplicación permite transferir un asset que no es propio.
    * El frontend muestra una respuesta exitosa, mientras que la API informa el error en la consola. Sin embargo, este error se puede desestimar porque en realidad se debe eliminar el botón que permite este comportamiento.

### 08/11/2025
* Se notó que si se dejaba conectado durante un tiempo al lector RFID, ya no leía. Para verificar que el código no era el problema, se usó un ejemplo implementado en arduino y se comprobó que el problema es el sensor. Como solución, se decidió implementar un reinicio forzado (por software) cuando sea adecuado. 
  
* Se soluciona el error del asset repetido.
  
* Se soluciona el problema de la transferencia de assets no propios.

* Se identificaron también algunas reglas de usuario sin cumplirse:
  * El transportista no debería poder modificar datos que no sean los de ubicación y estado del producto.

### 09/11/2025
* Se agrega en la sección Tablero la actividad histórica de la red.
* Se agregan las restricciones al transportista
* Entrega del segundo informe de avance

### 10/11/2025
* Se habilita la exportación de datos en formato .csv
  * Datos históricos de un único asset
  * Datos actuales de todos los assets del usuario
  * Datos históricos de todos los assets

### 19/11/2025
* Se agregó una sección de configuración de las variedades de uva, de forma tal que el Productor pueda modificar/eliminar esta información según lo deseé.
   
### 20/11/2025
* Se realiza una premuestra con el docente.
  * Se sugirió que la temperatura y la humedad se muestren actualizados al momento de crear/actualizar un asset. 

*** 
## Diciembre

### 02/12/2025
* Se implementó la sugerencia de la predemo.
  
### 09/12/2025
* Se realizan los últimos ajustes.
* Se finaliza el Informe Final.