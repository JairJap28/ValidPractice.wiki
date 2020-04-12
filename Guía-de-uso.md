Al iniciar la aplicación se realizará la petición al servicio para obtener los datos, cabe resalta que si se abre la aplicación por primera vez sin estar conectado a internet, no se mostraran los datos, se mostrará una pantalla informativa.  

De la siguiente manera se podrá refrescar la información u obtener más registros, funciona en forma de paginado, cada vez que se refresca, se traen los datos relacionados a la siguiente pagina.

### **Carga de datos**  

Se puede observar como al deslizar hacia abajo o hacia arriba se realiza la carga de más datos. Ademas se puede observar que la carga se puede realizar con o sin conexión a internet.

![Carga datos](https://user-images.githubusercontent.com/40800776/79079745-7d953f00-7cd6-11ea-82f5-5ce65e056b91.gif) 
![Carga offline](https://user-images.githubusercontent.com/40800776/79079929-8df9e980-7cd7-11ea-8808-6aa67c5bc2ee.gif)

### **Visualización detalle**  

Se mostrará la información relacionado con el track seleccionado, ademas se permitirá navegar a la pagina web del track o a la pagina web del artist. Se puede observar la visualización cuando el dispositivo se encuentra con orientación vertical o cuando se encuentra con orientación horizontal.

![Detalle track](https://user-images.githubusercontent.com/40800776/79079810-f1374c00-7cd6-11ea-9924-c0cdf21b5937.gif)
![landscape](https://user-images.githubusercontent.com/40800776/79079988-f47f0780-7cd7-11ea-9d5d-e93d0afee8c8.gif)

### **Eliminación Datos**  

Para eliminar los datos se presiona la opción de Borrar Todos del menú superior, si se esta conectado se vuelve a realizar la petición al API en caso contrario saldrá una alerta.  

![eliminar datos](https://user-images.githubusercontent.com/40800776/79080987-eb456900-7cde-11ea-8b1a-171b028d0b3a.gif)