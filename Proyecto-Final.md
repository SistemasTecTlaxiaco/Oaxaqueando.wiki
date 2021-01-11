
![2](https://user-images.githubusercontent.com/62117067/104138809-44285780-536c-11eb-9033-f90769aba12e.png)

> > > # **Instituto Tecnológico de Tlaxiaco**
> > > ### **Docente:** ING José Alfredo Román Cruz
> > > ### **Materia:** Gestión de Proyectos de Software
> > > ### **Equipo:**
> > > Natalia Santiago Santos 17620013

> > > Litzy Giovanna Martínez Martinez 17620038

> > > Obed Gómez Medrano 17620154

> > > Christopher Garcia Garcia 17620048

> > > ### **Carrera:** ING Sistemas Computacionales
> > > 7 US
> > > ### **Trabajo:** Proyecto Final
> > > ### Heroica Cuidad de Tlaxiaco 
___

# **Índice**
## **Lista de Figuras**
## **Lista de Tablas**
## **Participantes del proyecto**
## **Descripción del Sistema Actual**
## **Objetivo del Sistema**
## **Contrato de lanzamiento del equipo de desarrollo**
## **Catálogo de requisitos del Sistema**
## **Requisitos de almacenamiento de información**
## **Requisitos Funcionales**
## **Diagrama de casos de uso**
## **Definición de actores**
## **Casos de uso del sistema**
## **Requisitos no Funcionales**
## **Matriz de rastreabilidad objetivos/requisitos**
## **Contrato de inicio de lanzamiento del proyecto**
## **Planeación**
## **Estructura de desglose de proyecto**
## **Diagrama de actividades de Gantt**
## **Plan de Calidad**
## **Tareas del Plan de Calidad**
## **Test Case (Test link)**
## **Costos de desarrollo del proyecto**
## **Rol y perfil del equipo de desarrollo**
## **Producto DRA**
## **Vistas de Casos de Usos**
## **Diagrama de Clases**
## **Vistas de proceso**
## **Vistas de implementación**
## **Gestión de Repositorio Servidor de Producción**
## **Metodología de desarrollo**
## **Metodología de desarrollo Ejecución**
## **Sprint 1**
## **Sprint 2**
## **Sprint 3**
## **Sprint 4**
## **Conclusión**
## **Anexos Cierre (Acta de acuerdo de la reuniones)**
## **Acrónimos**


INTRODUCCIÓN 

ALCANCE DE LA ARQUITECTURA 

OBJETIVOS DE LA ARQUITECTURA 

INTERFAZ GRÁFICA (MOKUPS

DIAGRAMA DE CLASES 

DIAGRAMA DE SECUENCIA 

Vista se Datos (Diagrama Relacional)

DIAGRAMA DE COMPONENTES 

DIAGRAMA DE ESTADOS

DIAGRAMA DE DESPLIEGUE 

MODELO VISTA CONTROLADOR 

Resultado 

BIBLIOGRAFÍA 

CONCLUSIÓN
___

# **Tabla de Ilustraciones**

Ilustración 1 Pagina Principal 

Ilustración 2 Login

Ilustración 3 Próximamente

Ilustración 4 Envió Gratis

Ilustración 5 Contactos

Ilustración 6 Categorias

Ilustración 7 Ayuda

Ilustración 8 Ofertas 

Ilustración 9 Descripción Producto

Ilustración 10 Buscador

Ilustración 11 Diagrama de Clases

Ilustración 12 Sub Diagrama de Clases 

Ilustración 13 Diagrama de Secuencia 

Ilustración 14 Diagrama de Secuencia 

Ilustración 15 Diagrama de Secuencia 

Ilustración 16 Diagrama de Secuencia 

Ilustración 17 Vista de Datos Diagrama Relacional

Ilustración 18 Diagrama de Componentes

Ilustración 19 Diagrama Casos de uso- Usuario

Ilustración 20 Diagrama de estados Administrador

Ilustración 21 Diagrama de Despliegue

Ilustración 22 Modelo vista controlador

Ilustración 23 Resultado
___
# **Tablas**

Tabla 1 Participantes	

Tabla 2 Diagrama de Clases
	
Tabla 3 Diagrama Vista de Datos	

Tabla 4 Diagrama de componentes	

Tabla 5 Diagrama de despliegue	
___
## **INTRODUCCIÓN** 

En el presente documento se presenta la documentación detallada de la arquitectura
que nos permitirá como equipo de desarrollo considerar todos los posibles factores
involucrados en el desarrollo de nuestro sistema.
Demarcar todos los detalles para su ejecución, basándonos claro en los requisitos del
sistema previamente levantados y validados por el cliente y líder del proyecto, es de suma
importancia hacerlo con antelación para que el sistema tenga una estructura eficaz y una
buena funcionalidad.

## **PARTICIPANTES EN EL PROYECTO**
![image](https://user-images.githubusercontent.com/62117067/104148156-bca40e00-5396-11eb-9a7d-ac895d232b7d.png)

## **ALCANCE DE LA ARQUITECTURA**

La arquitectura de software forma la columna vertebral para construir un sistema de software,
es en gran medida responsable de permitir o no ciertos atributos de calidad del sistema entre
los que se destacan la confiabilidad y el rendimiento del software.

Este sistema es para ser implementado en la web, al menos por si momento, después será
implementado en una aplicación móvil. Cabe mencionar que para poder usar este sistema
los usuarios necesitan primeramente llenar un formulario, en donde se recaba información
esencial tal como su dirección de correo electrónico y una contraseña por así mencionar.
La arquitectura se empleará en un ambiente cliente/servidor, en un modelo de aplicación
distribuida, en la cual consiste en que las tareas fijadas anteriormente se reparten entre los
proveedores de recurso o servicios, denominados servidores y los que demandan el sistema
o la información clientes. Misma permitida al cliente realizar peticiones al servidor y este
responderá con una buena funcionalidad.
Cabe señalar que dicho software es una aplicación web, debe ejecutarse en cualquier
computador mismo que debe cumplir con ciertos requerimientos.

## **OBJETIVOS DE LA ARQUITECTURA** 

**Funcionalidad:** Ha sido diseñado de manera tal que todas las funcionalidades estén
integradas.

**Mantenible:** Que cumpla con su función y además a la vez pueda seguir evolucionando son
sus especificaciones.

**Confiablidad:** No debe causar daños físicos o económicos en el caso de fallos.

**Eficiencia:** El sistema no debe desperdiciar los recursos del sistema.

**Expansibilidad:** Mantendrá la expansibilidad necesaria para facilitar ese proceso de
desarrollar versiones posteriores

**Portabilidad:** Por estar diseñado en PHP, MYSQL Y JAVASCRIPT, ocupa muy poco
espacio en la memoria, lo que lo hace un sistema muy portátil.

**Reutilización:** El sistema puede transferirse de un sistema a otro.
___
### **Ilustración 1 INTERFAZ GRÁFICA (MOKUPS)**
![image](https://user-images.githubusercontent.com/62117067/104148618-954e4080-5398-11eb-8e57-63c395d3db25.png)
### **Ilustración 2 LOGIN**
![image](https://user-images.githubusercontent.com/62117067/104148774-35a46500-5399-11eb-8c25-919556fd57aa.png)
### **Ilustración 3 Próximamente** 
![image](https://user-images.githubusercontent.com/62117067/104148874-acd9f900-5399-11eb-9cdc-3b22fa7cd3b9.png)
### **Ilustración 4 Envió Gratis**
![image](https://user-images.githubusercontent.com/62117067/104148943-f9253900-5399-11eb-8e1b-dd2d74651c47.png)
### **Ilustración 5 Contactos**
![image](https://user-images.githubusercontent.com/62117067/104149152-cd568300-539a-11eb-96bf-b7c2eca9aae4.png)
### **Ilustración 6 Categorías**
![image](https://user-images.githubusercontent.com/62117067/104149216-fd9e2180-539a-11eb-9e42-511f609c20ab.png)
### **Ilustración 7 Ayuda**
![image](https://user-images.githubusercontent.com/62117067/104150322-35a76380-539f-11eb-924c-15367df3d775.png)
### **Ilustración 8 Ofertas**
![image](https://user-images.githubusercontent.com/62117067/104150455-7901d200-539f-11eb-9bf2-ff6fc4388fc2.png)
### **Ilustración 9 Descripción Producto**
![image](https://user-images.githubusercontent.com/62117067/104150507-a51d5300-539f-11eb-83f0-02a0d5b5afc3.png)
### **Ilustración 10 Buscador**
![image](https://user-images.githubusercontent.com/62117067/104150609-0a714400-53a0-11eb-865d-571550f8a9fa.png)
___
## **DIAGRAMA DE CLASES**
![image](https://user-images.githubusercontent.com/62117067/104150775-9b481f80-53a0-11eb-938e-3f3e91107348.png)
![image](https://user-images.githubusercontent.com/62117067/104151290-41e0f000-53a2-11eb-9763-091d3c07207c.png)
___
## **DIAGRAMA DE SECUENCIA**
![image](https://user-images.githubusercontent.com/62117067/104151163-e57dd080-53a1-11eb-94eb-5002e996f1b7.png)
![image](https://user-images.githubusercontent.com/62117067/104151437-a308c380-53a2-11eb-9768-1946e95560f5.png)
![image](https://user-images.githubusercontent.com/62117067/104151464-b9168400-53a2-11eb-8524-da40fbbe14a5.png)
![image](https://user-images.githubusercontent.com/62117067/104151505-ccc1ea80-53a2-11eb-8785-6bc0d6624c53.png)
___
## **Vista de Datos (Diagrama Relacional)**
![image](https://user-images.githubusercontent.com/62117067/104151543-ecf1a980-53a2-11eb-9102-b4b3e599ef8d.png)
___
## **DIAGRAMA DE COMPONENTES**
![image](https://user-images.githubusercontent.com/62117067/104151606-1ca0b180-53a3-11eb-8b9e-3deb7c10cf82.png)
___
## **DIAGRAMA DE ESTADOS**

### **USUARIO** 
![image](https://user-images.githubusercontent.com/62117067/104151942-dac43b00-53a3-11eb-8e68-37b11a945bb2.png)
### **ADMINISTRADOR**
![image](https://user-images.githubusercontent.com/62117067/104152253-9c7b4b80-53a4-11eb-8c0f-5be8cf1f251f.png)
___
## **DIAGRAMA DE DESPLIEGUE**
![image](https://user-images.githubusercontent.com/62117067/104152311-cfbdda80-53a4-11eb-8072-436adedf5cbb.png)
___
## **MODELO VISTA CONTROLADOR**
![image](https://user-images.githubusercontent.com/62117067/104152366-f1b75d00-53a4-11eb-8ef2-3c45b7a3d287.png)

Es un estilo de arquitectura de software que separa los datos de una aplicación,
la interfaz de usuario, y la lógica de control en tres componentes distintos.

• El **_Modelo_** que contiene una representación de los datos que maneja el
sistema, su lógica de negocio, y sus mecanismos de persistencia.

• La _**Vista**_, o interfaz de usuario, que compone la información que se envía
al cliente y los mecanismos interacción con éste.

• El _**Controlador**_, que actúa como intermediario entre el Modelo y la Vista,
gestionando el flujo de información entre ellos y las transformaciones
para adaptar los datos a las necesidades de cada uno.

_**El modelo es el responsable de:**_

• Acceder a la capa de almacenamiento de datos. Lo ideal es que el
modelo sea independiente del sistema de almacenamiento.

• Define las reglas de negocio (la funcionalidad del sistema). Un ejemplo
de regla puede ser: "Si la mercancía pedida no está en el almacén,
consultar el tiempo de entrega estándar del proveedor".

• Lleva un registro de las vistas y controladores del sistema.

• Si estamos ante un modelo activo, notificará a las vistas los cambios que
en los datos pueda producir un agente externo (por ejemplo, un fichero
por lotes que actualiza los datos, un temporizador que desencadena una
inserción, etc.).

_**El controlador es responsable de:**_

• Recibe los eventos de entrada (un clic, un cambio en un campo de texto,
etc.).

• Contiene reglas de gestión de eventos, del tipo "SI Evento Z, entonces
Acción W". Estas acciones pueden suponer peticiones al modelo o a las
vistas. Una de estas peticiones a las vistas puede ser una llamada al
método "Actualizar ()". Una petición al modelo puede ser
"Obtener_tiempo_de_entrega ( nueva_orden_de_venta )".

_**Las vistas son responsables de:**_

• Recibir datos del modelo y los muestra al usuario.

• Tienen un registro de su controlador asociado (normalmente porque
además lo instancia).

• Pueden dar el servicio de "Actualización ()", para que sea invocado por
el controlador o por el modelo (cuando es un modelo activo que informa
de los cambios en los datos producidos por otros agentes).


_**Capa de Interfaz Gráfica:**_ Es la capa que presenta todo lo que el usuario
puede observar, interactuar, utilizar, consultar datos del sistema.
Dependiendo el tipo de usuario, la interacción con el sistema se restringe y la
interfaz cambia.

_**Capa de Lógica:**_ En esta capa se reciben las llamadas al sistema para realizar la conexión
entre la interfaz gráfica y la base de datos.

_**Capa de Persistencia:**_ Esta permite las conexiones de la base de datos con
la interfaz gráfica, es la que ejecutan el comando de llamas al sistema.

**INTERFAZ**

Autenticación de usuario, se exigen dos requerimientos de información para
ingresar al sistema correo electrónico y contraseña.
Ingresar usuario y contraseña, de no estar registrado acceder a registro crear
cuenta
___

## **Resultado**
![image](https://user-images.githubusercontent.com/62117067/104152539-7ace9400-53a5-11eb-9d5b-7d553a46d49f.png)


Al final de aplicar los elementos necesarios que se necesita para una buena interfaz, los
botones, barras de desplazamiento, imágenes, paleta de colores, un estilo de letra para
toda la interfaz, entre otras muchas cosas para que tener una buena eficacia en la
funcionalidad.

## **CONCLUSIÓN**

Una vez de haber desarrollado la documentación de la arquitectura de
software, podemos concluir con una buena interfaz, con la definición y el
alcance que la arquitectura tendrá, además se presentan los componentes
necesarios para tener una buena interfaz con funcionalidad de sus ventanas,
botones, herramientas y demás opciones, también se relacionado un gestor de
base de datos, con sus componentes, las vista de casos de uso generados en
Enterprise Architec, en el cual se trabajaron el registro del usuario, el perfil del
mismo, diagramas de clases.

Cabe mencionar que el software mencionado anteriormente se desarrollada en
un ambiente de cliente/servidor, la información del software se trabaja por el
momento en una página web, posteriormente de planea llevarlo a una
aplicación móvil. Por ahora nuestra base de datos en este caso trabajamos con
Al final de aplicar los elementos necesarios que se necesita para una buena interfaz, los
botones, barras de desplazamiento, imágenes, paleta de colores, un estilo de letra para
toda la interfaz, entre otras muchas cosas para que tener una buena eficacia en la
funcionalidad.

El gesto MySQL, el cual es un relacional, y creamos un repositorio local con el
programa GitHub en el cual incluye un controlador, un index trabajado con el
lenguaje de programación de alto nivel PHP, un modelo, vista, y a todo esto se
esto se le aplico estilos como CSS y Java Script mismo se encuentra alojado
en un servidor llamado “Heoruko.”

## **BIBLIOGRAFÍA**

González, Y. D., & Romero, Y. F. (2018). Patrón Modelo-Vista-Controlador. Revista
Telemática, 11(1), 47-57.

Basc, E. (2004). El patr´ on de dise˜ no Modelo-Vista-Controlador (MVC) y su implementaci´ on
en Java Swing. Acta Nova, 2(4), 493-507.

Filipuzzi, M., Rodrigo, F., Graffigna, J., Isoardi, R., & Noceti, M. (2018). Diseño e implementación
de una Base de Datos de Esclerosis Múltiple e Interfaz Gráfica de Usuario. In 3º Congreso
Argentino de Informática y Salud, CAIS 2012 (pp. 92-103).

Correa, E. F. V., & Encina, A. S. A. (2017). Flujo de Carga con Interfaz Gráfica. FPUNE
Scientific, (5).

Blochwitz, T. (2014). Interfaz de maqueta funcional para intercambio de modelos y cosimulación. Julio [en línea] Https: // Www. Fmi-Standard. Org / Descargas (Consultado en enero
de 2016) .

https://si.ua.es/es/documentacion/asp-net-mvc-3/1-dia/modelo-vista-controladormvc.html
