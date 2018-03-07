# División de componentes

## Diagrama de componentes

![Diagrama de componentes](https://github.com/alfouz/a-todo-gas/blob/master/doc/diagrams/activities.png)

## Descripción de componentes

### Autenticación
1. **Created:** Inicio de la interfaz de usuario.
2. **Started:** Comunicación con el servicio de autenticación de Google, si se está autenticado, comprobar si es la primera vez, si la es, ir a la actividad primera vez, si no ir a inicio, a no ser que haya un seguimiento en activo, en cuyo caso ir directamente a la actividad dashboard.
3. **Resumed:** -
4. **Paused:** -
5. **Stopped:** Descarte de recursos
6. **Destroyed:** Destrucción de la actividad

### Primera vez
1. **Created:** Comprobación si es la primera vez, si lo es, crear interfaz de usuario, si no, redirigir a inicio.
2. **Started:** Carga de datos para selección de primera vez.
3. **Resumed:** Incorporar datos seleccionados/de ejemplo al formulario actual.
4. **Paused:** Mantener los datos seleccionados en almacenamiento.
5. **Stopped:** Descartar datos almacenados del formulario.
6. **Destroyed:** Destrucción de la actividad.

### Inicio
1. **Created:** Inicio de la interfaz de usuario, tanto de la aplicación como la barra superior/inferior.
2. **Started:** Comprobar comunicación con red y con dispositivo bluetooth, indicar en la interfaz si el dispositivo se está usando. Cargar los últimos elementos del almacenamiento local y mostrarlos en la pantalla.
3. **Resumed:** Mantener  comunicación abierta con Bluetooth para mantener comprobada la conexión con el OBD.
4. **Paused:** Liberar la interfaz Bluetooth.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### DashBoard
1. **Created:** Inicio de la interfaz de usuario. Crear un servicio de seguimiento en segundo plano.
2. **Started:** Comprobación del dispositivo OBD por bluetooth. Abrir conexiones con servicio de seguimiento que utiliza diferentes sensores para obtener la información y suministrarla. Mostrar datos iniciales en la interfaz, como conexión con el OBD y los datos que empiece a proporcionar el mismo. 
3. **Resumed:** Mantener conexiones con el servicio del seguimiento y comenzar a monitorear los mismos para mostrar los datos en esta actividad.
4. **Paused:** Detener la muestra de datos en la actividad, manteniendo aún las conexiones de la misma.
5. **Stopped:** Para la conexión con el servicio de seguimiento (manteniendo el mismo activo). Crear una notificación interactiva que informe al usuario que se sigue ejecutando el seguimiento del vehículo, pese a haber cerrado esta actividad. Dicha notificación permitirá abrir de nuevo esta actividad y detener el seguimiento directamente.
6. **Destroyed:** Destrucción de la actividad, destrucción del servicio asociado.

### Localización
1. **Created:** Inicio de la interfaz de usuario
2. **Started:** Comunicación con el API de Google Maps. Muestra de mapa en la pantalla. Comunicación con el servicio de ubicación del dispositivo.
3. **Resumed:** Carga de los datos necesarios (posición actual, etiquetas del usuario, etc)
4. **Paused:** Almacenamiento temporal de los datos en pantalla.
5. **Stopped:** Descarte de recursos, pausar comunicación con servicios externos y con la ubicación del dispositivo.
6. **Destroyed:** Destrucción de la actividad.

### Diagnóstico (ejecutar)
1. **Created:** Inicio de la interfaz de usuario
2. **Started:** Comprobación del interfaz Bluetooth y del dispositivo OBD.
3. **Resumed:** -
4. **Paused:** -
5. **Stopped:** Descarte de recursos. Liberar interfaz Bluetooth.
6. **Destroyed:** Destrucción de la actividad.

### Diagnóstico (resultados)
1. **Created:** Recepción de datos desde actividad de ejecución del diagnóstico. Muestra de interfaz de usuario.
2. **Started:** -
3. **Resumed:** Maquetación de todos los datos recibidos (o los últimos almacenados, con su correcto aviso) en la aplicación.
4. **Paused:** Almacenamiento local de los datos actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Error Diagnóstico (resultados)
1. **Created:** Inicio interfaz de usuario. Obtener información del error recibido.
2. **Started:** Obtención de datos del error desde el almacenamiento local.
3. **Resumed:** Maquetado de la información del error en la pantalla.
4. **Paused:** Mantener datos en memoria.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Historial (viajes)
1. **Created:** Inicio interfaz de usuario.
2. **Started:** Carga de los datos iniciales desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados)
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación.
4. **Paused:** Almacenamiento local de los datos actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Viaje Historial (viajes)
1. **Created:** Inicio interfaz de usuario. Obtener información del viaje recibido.
2. **Started:** Obtención de los datos concretos del viaje seleccionado.
3. **Resumed:** Maquetado de los datos en la pantalla.
4. **Paused:** Mantener recursos en memoria.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Historial (estadísticas)
1. **Created:** Inicio interfaz de usuario.
2. **Started:** Carga de los datos estadísticos desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados)
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de las correspondientes gráficas.
4. **Paused:** Almacenamiento local de los datos y configuración de filtros actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Perfil (resumen)
1. **Created:** Inicio interfaz de usuario.
2. **Started:** Carga de los datos de perfil desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de las correspondientes gráficas y/o imágenes.
4. **Paused:** Almacenamiento local de los datos actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Perfil (logros)
1. **Created:** Inicio interfaz de usuario.
2. **Started:** Carga de los datos de perfil y la lista de logros desde el almacenamiento local (o intenta desde remoto en caso de que no haya en local datos adecuados).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de la lista con los elementos adecuados.
4. **Paused:** Almacenamiento local de los datos actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Detalles Logro Perfil (logros)
1. **Created:** Inicio interfaz de usuario. Recibir datos de logro seleccionado.
2. **Started:** Obtener información sobre el logro recibido.
3. **Resumed:** Maquetar en pantalla los datos del logro.
4. **Paused:** Mantener la información en memoria.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.

### Ajustes
1. **Created:** Inicio interfaz de usuario.
2. **Started:** Carga de los datos de configuración y los datos de la aplicación. Comprueba los servicios disponibles en el dispositivo (ubicación, sensores, etc).
3. **Resumed:** Maquetación de todos los datos obtenidos en la aplicación con la creación de la lista con los elementos de configuración.
4. **Paused:** Almacenamiento local de las preferencias actuales.
5. **Stopped:** Descarte de recursos.
6. **Destroyed:** Destrucción de la actividad.