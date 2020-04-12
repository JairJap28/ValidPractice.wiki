En la aplicación se realizó la implementación de dos SDK de Firebase  

### **Crashlytics**
  
Permite llevar el registro de los crash que se presenten cuando se le da uso a la aplicación, estos reportes nos permiten conocer en que linea de código se presento el problema y nos muestra el stacktrace del mismo, ademas nos permite conocer diferentes datos del dispositivo en donde ocurrió el problema.  

**Ejemplo del stacktrace**  
![image](https://user-images.githubusercontent.com/40800776/79079430-b46a5580-7cd4-11ea-8297-f1f4135dfc54.png)

**Ejemplo datos del dispositivo**  
![image](https://user-images.githubusercontent.com/40800776/79079402-710fe700-7cd4-11ea-83d1-e1a1ce2e6fdb.png)

### **Remote Config**  

Mediante este SDK se realizó la implementación de algunos parámetros relacionados con el consumo del API de last.fm, acá se realizó la configuración del _api_key_ y del _country_ que serán necesarios para realizar las peticiones.  
Esto nos permite tener un mayor control sobre el _api_key_, en el momento que sea necesario se pueda realizar el cambio de la misma y los usuarios de la aplicación no se verían afectados ni sería necesario que recibieran una actualización sobre la aplicación.  

**Ejemplo configuración parámetro**  

![image](https://user-images.githubusercontent.com/40800776/79079545-630e9600-7cd5-11ea-9bd8-22529cbaae8e.png)  