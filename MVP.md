La aplicación fue desarrollada bajo la arquitectura MVP (Modelo - Vista - Presentador), se constituye de las siguientes capas:
## Modelo

El modelo se encarga de la obtención, modificación y almacenamiento de los datos, cuenta con dos recursos de información:  
1. Api last.fm con el servicio de geo.getTopTracks.
2. Base de datos local mediante la biblioteca de persistencia de Room.  

Para hacer uso de cada uno de estos recursos se utiliza el patrón repositorio, el flujo de obtención de información que se realiza es el siguiente.

![image](https://user-images.githubusercontent.com/40800776/79078778-3310c400-7cd0-11ea-99d0-b9f96122d780.png)

## Vista
La vista se compone de dos actividades:  

**MainActivity** 

Pantalla principal es decir la pantalla de inicio en donde se muestra la lista de tracks obtenidos desde el api, la actividad trabaja con el MainPresenter, la actividad permite:
- Recargar la vista deslizando la lista hacía abajo si se encuentra en los primeros resultados o hacia arriba si se encuentra en los últimos resultados.
- Cada vez que se hace una recarga de datos, el número de pagina aumenta, siempre se inicia con la carga de los datos de la pagina 1.
- Si se selecciona uno de los tracks se comunica con el DetailsActivity
- Opción de menú para eliminar todos los datos que están almacenados de forma local
- En caso de que el dispositivo se encuentre offline y no tenga datos de forma local se mostrará un aviso.

MainActivity tiene asociado un ViewModel que se encarga de controlar ciertos datos para que en el momento en que se realice la rotación del celular, dichos datos no se pierdan debido al ciclo de vida del activity, aprovechando el ciclo de vida del view model.

**DetailsActivity** 

Se encarga de mostrar los datos relacionados con un track seleccionado, esta actividad recibe un track mediante un intent que se envía haciendo uso de la interface _Parceable_, una vez se obtiene el track se realiza el pintado de los datos seleccionados y se comunica con el DetailsPresenter para realizar lo siguiente:

## Presentador
La aplicación cuenta con dos presentadores que se encargan de realizar la siguiente funcion:  

**MainPresenter**
- Recibir el número de pagina que se debe obtener del servicio
- Comunicarse con el modelo para obtener los tracks mediante la implementación del api de last.fm, una vez que se obtenga la respuesta se notifica a la vista para que muestre los resultados.
- Comunicarse con el modelo para realizar la eliminación de los registros cuando el usuario así lo indique.

**DetailsPresenter**
- Comunicarse con el modelo para obtener el artist relacionado con dicha canción, una vez que se obtiene la respuesta se notifica a la vista para que se muestren los diferentes datos.
- Una vez que se tiene el artist, el presentador se comunica con la capa de datos para obtener el número de canciones que están asociadas a dicho artst, cuando se obtiene la respuesta se comunica con la vista para mostrar el resultado.