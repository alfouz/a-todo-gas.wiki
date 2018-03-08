# División de componentes

## Diagrama de componentes

![Diagrama de componentes](https://github.com/alfouz/a-todo-gas/blob/master/doc/diagrams/activities.png)

## Descripción de componentes

### Autenticación
1. **Created:** Se produce tras la apertura de la app por parte del usuario. Se realiza la comunicación con el servicio de autenticación de Google para verificar si el usuario se encuentra autenticado. Si ya lo está, se destruye la actividad y se lanza la actividad _Inicio_ (a no ser que haya un seguimiento en activo, en cuyo caso se lanza la actividad _Dashboard_), si no lo está se realiza el inicio de la interfaz de usuario.
2. **Started:** Maquetación de la interfaz.
3. **Resumed:** -
4. **Paused:** -
5. **Stopped:** Se produce si el usuario ya se encuentra autenticado o, de no ser así, una vez el usuario hace clic en el botón de autenticación. Supone el descarte de los recursos.
6. **Destroyed:** Una vez se descartan los recursos (estado stopped), se procede a la destrucción de la actividad.

### Primera vez
1. **Created:** Se produce una vez el usuario se ha autenticado en la app. Se realiza la comprobación de si es la primera vez que se autentica, de serlo se crea la interfaz de usuario, si no, se destruye la actividad y se redirige a la actividad _Inicio_.
2. **Started:** Carga de datos para selección de primera vez.
3. **Resumed:** Maquetación de los datos en la interfaz.
4. **Paused:** -
5. **Stopped:** Se produce una vez el usuario completa el formulario o hace clic en el botón de _Saltar_. Se descartan los recursos de la actividad.
6. **Destroyed:** Una vez se descartan los recursos (estado stopped), se procede a la destrucción de la actividad.

### Inicio
1. **Created:** Se produce una vez el usuario se encuentra autenticado en la app bien por lanzamiento directo de la actividad _Autenticación_ o bien por el lanzamiento de la actividad _Primera vez_. Se inicia la interfaz de usuario, tanto de la actividad como de la barra superior e inferior.
2. **Started:** Se cargan los últimos registros del almacenamiento local referentes a los datos a mostrar en la pantalla de inicio y se crea una comunicación con el servicio Bluetooth para poder mostrar en la interfaz el estado de la conexión con el OBD.
3. **Resumed:** Maquetación de los datos en la interfaz.
4. **Paused:** Sucede o bien porque el usuario hace clic en _Conducir_ lanzando la actividad _Dashboard_ (en este caso se comparte con la actividad _Dashboard_ la comunicación abierta con el servicio Bluetooth) o bien porque el usuario abre el menú flotante de tres puntos (esquina derecha de la barra superior).
5. **Stopped:** Se produce cuando el usuario lanza una actividad diferente a _Dashboard_. Se descartan los recursos de la actividad.
6. **Destroyed:** Una vez se descartan los recursos (estado stopped), se procede a la destrucción de la actividad.

### DashBoard
1. **Created:** Se produce una vez el usuario selecciona _iniciar conducción_. Inicio de la interfaz de usuario. Crear un servicio de seguimiento en segundo plano.
2. **Started:** Comprobación del dispositivo OBD por bluetooth. Abrir conexiones con servicio de seguimiento que utiliza diferentes sensores para obtener la información y suministrarla. Mostrar datos iniciales en la interfaz, como conexión con el OBD y los datos que empiece a proporcionar el mismo. 
3. **Resumed:** Mantener conexiones con el servicio del seguimiento y comenzar a monitorear los mismos para mostrar los datos en esta actividad.
4. **Paused:** Detener la muestra de datos en la actividad, manteniendo aún las conexiones de la misma.
5. **Stopped:** Se produce cuando el usuario selecciona _detener conducción_ Para la conexión con el servicio de seguimiento (manteniendo el mismo activo). Crear una notificación interactiva que informe al usuario que se sigue ejecutando el seguimiento del vehículo, pese a haber cerrado esta actividad. Dicha notificación permitirá abrir de nuevo esta actividad y detener el seguimiento directamente.
6. **Destroyed:** Destrucción de la actividad, destrucción del servicio asociado.

### Localización
1. **Created:** Se produce cuando el usuario selecciona en el panel inferior el menú _Localización_. Inicio de la interfaz de usuario
2. **Started:** Comunicación con el API de Google Maps. Muestra de mapa en la pantalla. Comunicación con el servicio de ubicación del dispositivo.
3. **Resumed:** Carga de los datos necesarios (posición actual, etiquetas del usuario, etc)
4. **Paused:** Se produce al ejecutar el menú flotante de los tres puntos. Almacenamiento temporal de los datos en pantalla.
5. **Stopped:** Se produce al cambiar de menú en la aplicación. Descarte de recursos, pausar comunicación con servicios externos y con la ubicación del dispositivo.
6. **Destroyed:** Destrucción de la actividad.

### Diagnóstico (ejecutar)
1. **Created:** Se produce cuando el usuario selecciona en el panel inferior el menú _Diagnóstico_. Inicio de la interfaz de usuario
2. **Started:** Comprobación del interfaz Bluetooth y del dispositivo OBD.
3. **Resumed:** -
4. **Paused:** Se produce cuando empieza a realizar el escaneo y aparece el flotante de la carga o cuando se selecciona el menú flotante de los tres puntos.
5. **Stopped:** Se produce al cambiar de menú en la aplicación. Descarte de recursos. Liberar interfaz Bluetooth.
6. **Destroyed:** Destrucción de la actividad.

### Diagnóstico (resultados)
1. **Created:** Se produce cuando el escaneo de los resultados ha terminado. Recepción de datos desde actividad de ejecución del diagnóstico. Muestra de interfaz de usuario.
2. **Started:** -
3. **Resumed:** Maquetación de todos los datos recibidos (o los últimos almacenados, con su correcto aviso) en la aplicación.
4. **Paused:** Se produce cuando se selecciona o bien el menú flotante de tres puntos o el evento de reinicio del escaner, que generará un menú flotante que indica la carga de datos. Almacenamiento local de los datos actuales.
5. **Stopped:** Se produce al cambiar de menú en la aplicación. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Error Diagnóstico (resultados)
1. **Created:** Se produce al seleccionar un error en la lista de diagnóstico. Inicio interfaz de usuario. Obtener información del error recibido.
2. **Started:** Obtención de datos del error desde el almacenamiento local.
3. **Resumed:** Maquetado de la información del error en la pantalla.
4. **Paused:** Mantener datos en memoria.
5. **Stopped:** Se produce al regresar a la lista de errores. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Historial (viajes)
1. **Created:** Se produce al seleccionar el menú _Historial_ en la barra inferior o la pestaña "viajes" en la actividad _Historial(estadísticas)_. Inicio interfaz de usuario.
2. **Started:** Carga de los datos iniciales desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados)
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación.
4. **Paused:** Se produce al seleccionar el menú flotante de los tres puntos. Almacenamiento local de los datos actuales.
5. **Stopped:** Se produce al cambiar de menú o de pestaña en la aplicación. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Viaje Historial (viajes)
1. **Created:** Se produce al seleccionar un viaje en el historial. Inicio interfaz de usuario. Obtener información del viaje recibido.
2. **Started:** Obtención de los datos concretos del viaje seleccionado.
3. **Resumed:** Maquetado de los datos en la pantalla.
4. **Paused:** Mantener recursos en memoria.
5. **Stopped:** Se produce al regresar a la lista de viajes previa. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Historial (estadísticas)
1. **Created:** Se produce al seleccionar la pestaña _Estadísticas_ en la actividad _Historial(viajes)_. Inicio interfaz de usuario.
2. **Started:** Carga de los datos estadísticos desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados)
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de las correspondientes gráficas.
4. **Paused:** Se produce al seleccionar el menú flotante de los tres puntos. Almacenamiento local de los datos y configuración de filtros actuales.
5. **Stopped:** Se produce al cambiar de menú o de pestaña en la aplicación. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Perfil (resumen)
1. **Created:** Se produce al seleccionar el menú _Perfil_ en la barra inferior. Inicio interfaz de usuario.
2. **Started:** Carga de los datos de perfil desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de las correspondientes gráficas y/o imágenes.
4. **Paused:** Se produce al seleccionar el menú flotante de los tres puntos o al seleccionar alguna interacción con compartir por redes sociales. Almacenamiento local de los datos actuales.
5. **Stopped:** Se produce al seleccionar otro elemento del menú o al cambiar a la pestaña _Perfil(logros)_. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Perfil (logros)
1. **Created:** Se produce al seleccionar la pestaña _Perfil(logros)_ en la actividad _Perfil(Resumen)_. Inicio interfaz de usuario.
2. **Started:** Carga de los datos de perfil y la lista de logros desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de la lista con los elementos adecuados.
4. **Paused:** Se produce al seleccionar el menú flotante de los tres puntos. Almacenamiento local de los datos actuales.
5. **Stopped:** Se produce al cambiar de menú en la aplicación o al cambiar a la pestaña _Perfil(resumen)_. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Logro Perfil (logros)
1. **Created:** Se produce al seleccionar un logro en la actividad _Perfil(logros)_. Inicio interfaz de usuario. Recibir datos de logro seleccionado.
2. **Started:** Obtener información sobre el logro recibido.
3. **Resumed:** Maquetar en pantalla los datos del logro.
4. **Paused:** Mantener la información en memoria.
5. **Stopped:** Se produce al regresar a la lista de logros. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Ajustes
1. **Created:** Se produce al seleccionar _Ajustes_ en el menú flotante de los tres puntos. Inicio interfaz de usuario.
2. **Started:** Carga de los datos de configuración y los datos de la aplicación. Comprueba los servicios disponibles en el dispositivo (ubicación, sensores, etc).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de la lista con los elementos de configuración.
4. **Paused:** Se produce al lanzar algún menú flotante de confirmación o solicitud de datos. Almacenamiento local de las preferencias actuales.
5. **Stopped:** Se produce al regresar a la actividad previa. Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.