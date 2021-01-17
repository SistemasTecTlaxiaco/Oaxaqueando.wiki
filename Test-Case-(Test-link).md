# Test Case (Test link)

## **OBJETIVO**
Realizar un Plan de pruebas para nuestro software y comprender la relación que existe entre cada uno de los elementos que lo conforman. 
 
## **DESARROLLO** 
Haciendo uso del estándar MOPROSOFT, se definen las actividades a seguir para obtener el plan de pruebas necesario para validar nuestro sistema. 

![image](https://user-images.githubusercontent.com/62117067/104823150-90144a00-580d-11eb-95b8-d531aff2dd17.png)

A continuación, se define el Plan de pruebas definido para nuestro sistema. 

### **Tipos de pruebas** 
	
#### *Pruebas Unitarias:* 
Verificar la funcionalidad y estructura de cada componente individualmente del sistema una vez que ha sido codificado.  

![image](https://user-images.githubusercontent.com/62117067/104823174-dc5f8a00-580d-11eb-8ebe-8d7ff00aab56.png)

#### *Pruebas de integración:*
Verificar el correcto ensamblaje entre los distintos módulos que componen la solución una vez que han sido probados unitariamente con el fin de comprobar que interactúan correctamente a través de sus interfaces internas y externas, que cubren la funcionalidad establecida y se ajustan a los requisitos no funcionales especificados en las verificaciones correspondientes.

![image](https://user-images.githubusercontent.com/62117067/104823257-7cb5ae80-580e-11eb-8f5e-2eb4a553ea26.png)

#### *Pruebas de optimización del código:* 

![image](https://user-images.githubusercontent.com/62117067/104824117-d15c2800-5814-11eb-9d9f-df32ca2bcd9b.png)

#### *Pruebas de integridad de los datos y la base de datos:*  

![image](https://user-images.githubusercontent.com/62117067/104824158-2ef07480-5815-11eb-8b67-99816ba72fd0.png)

#### *Pruebas funcionales*

![image](https://user-images.githubusercontent.com/62117067/104827443-4171aa80-5823-11eb-9c2f-fb10a75cebef.png)

### *Pruebas de interfaz de usuario:*
![image](https://user-images.githubusercontent.com/62117067/104827469-92819e80-5823-11eb-8799-c675a83b5ee3.png)

### Comportamiento de ventanas y grillas: 
-	Se abren apropiadamente basados en los botones, o desde el menú. 
-	Todos los contenidos dentro de la ventana o grulla están correctos. 
-	Se regenera apropiadamente cuando es sobrescrita y después de re-llamada. 
-	Están todas las funciones habilitadas correctamente y operacionales. 
-	Están disponibles y se despliegan apropiadamente los menús, barras, diálogos, botones, mensajes, íconos y otros controles. 
-	Cuando se despliegan múltiples ventanas, se representan apropiadamente sus nombres, de forma que permiten identificarlos fácilmente.   

### Casos de Uso
 
### Desplegar productos  



Objetivos   asociados | OBJ-04   Gestionar información de los productos
-- | --
Requisitos   asociados | RI-04   Información de los datos del producto
Descripción | El sistema proveerá la información de   los productos requeridos deben estar previamente registrados en el sistema
Precondición | Los datos de los productos requeridos   deben estar previamente registrados en el sistema.
Secuencia   normal | Paso | Acción
1 | El   cliente elige el producto deseado
2 | El   cliente solicita la información del producto
3 | El   sistema muestra los datos
Postcondición |   | El   sistema muestra productos relacionados al requerido por el usuario.
Excepciones |   | -              Si el   producto no está registrado o no se encuentran coincidencias, no se arroja   ningún dato.    -              Si el   producto se encuentra agotado se mostrará la restricción correspondiente.
Rendimiento |   | 5   segundos
Frecuencia   esperada |   | 2500   veces/día
Estabilidad |   | Alta
Comentarios |   | La   frecuencia puede varia continuamente.
Resultados      de prueba | la | -              El   sistema realiza efectivamente la búsqueda de productos.    -              El   diseño de la página no coincide con la de las páginas anteriores
Veredicto |   | No aprobado, en revisión



### Ingresar a la página.  

Objetivos   asociados | OBJ-05   Gestionar información de los usuarios
-- | --
Requisitos   asociados | RI-03   Información de los usuarios
Descripción | El   sistema permitirá el ingreso de los usuarios a través del Loguin.
Precondición | El   usuario debe estar registrado previamente en la página,
Secuencia   normal | Paso | Acción
1 | El   usuario ingresa su usuario y contraseña
2 | El   sistema valida la información,
3 | El   sistema permite el acceso a la plataforma
Postcondición |   | El   sistema despliega la página de inicio para el usuario.
Excepciones |   | -              Si el   usuario no está registrado, el sistema solicitará que se registre.    -              Si los   datos son erróneos, el sistema le notificará al usuario para rectificar los   mismos.
Rendimiento |   | 5   segundos
Frecuencia   esperada |   | 2500   veces/día
Estabilidad |   | Alta
Comentarios |   | La   frecuencia puede varia continuamente.
Resultados      de prueba | la | -              El   sistema realizó la operación con éxito y sin presentar errores.    -              El   tiempo de ejecución está dentro del promedio
Veredicto |   | Aprobado

### *Test Rail*  

Cada uno de los casos de uso que se mencionan fueron registrados mediante el sistema Test Rail, a continuación, se muestra la secuencia en la que se realizó el testeo. 
En el software debemos crear un nuevo proyecto en donde se quedarán almacenados los datos que vayamos obteniendo sobre las pruebas de nuestra aplicación. 

![image](https://user-images.githubusercontent.com/62117067/104827868-6c123200-5828-11eb-8a87-2e48614041b6.png)

*Ilustración 47 Agregar un proyecto nuevo*

Crearemos una nueva sección para separar las pruebas unas de otras y que se nos facilite la comprensión de la información. 

![image](https://user-images.githubusercontent.com/62117067/104827891-a67bcf00-5828-11eb-8069-947c582c3c82.png)

*Ilustración 48 Edición de secciones*

En la siguiente imagen se puede apreciar que hemos ingresado los casos de uso, sobre los que nos estamos basando para realizar las pruebas del sistema. 

![image](https://user-images.githubusercontent.com/62117067/104827901-d32fe680-5828-11eb-8fee-5c3225bc1476.png)

*Ilustración 49 Secciones*

La siguiente muestra los detalles de cada uno de los casos de uso. Estos deben ser definidos por el Tester. 

![image](https://user-images.githubusercontent.com/62117067/104827911-fbb7e080-5828-11eb-82de-db0f10273684.png)

*Ilustración 50 Test cases*

Teniendo registrados los casos de prueba, añadiremos los resultados de cada uno de los casos, como se muestra a continuación, describiendo explícitamente cada una de las características que pudimos observar durante el desarrollo de la prueba. 

![image](https://user-images.githubusercontent.com/62117067/104827920-19854580-5829-11eb-8288-85c4874cb589.png)

*Ilustración 51 Resultados caso 1*

En la imagen anterior se muestra un caso positivo en la prueba y en la que aparece a continuación, informa que requiere de pruebas adicionales para determinar su estado. 

![image](https://user-images.githubusercontent.com/62117067/104827921-2b66e880-5829-11eb-9fab-f28df6e7038e.png)

*Ilustración 52 Resultado del Caso 2*

Para este caso, también es necesario realizar pruebas extras para extraer todos los puntos débiles dentro de la aplicación. 

![image](https://user-images.githubusercontent.com/62117067/104827938-57826980-5829-11eb-9ce7-2c975159d680.png)

*Ilustración 53 Resultados caso 3*

Al finalizar todas las pruebas Test Rail nos muestra una gráfica en donde se ve reflejado el porcentaje de cada uno de los estados que se han obtenido al realizar las prácticas. 

![image](https://user-images.githubusercontent.com/62117067/104827946-839dea80-5829-11eb-8c0b-4db52093a8c8.png)

*Ilustración 54 Grafica final*