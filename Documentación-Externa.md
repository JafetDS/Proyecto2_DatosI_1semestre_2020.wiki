# Instituto Tecnológico de Costa Rica
# Proyecto 2 de algoritmos y estructuras de datos I

### Profesor:

* Diego Noguera Mena

### Especificaciones del proyecto: 

* [Proyecto 2](https://tecdigital.tec.ac.cr/dotlrn/classes/IDC/CE1103/S-1-2020.CA.CE1103.1/file-storage/view/Proyectos%2FCE1103_-_Proyecto_%232_-_CookTime.pdf)

### Estudiantes:

* Jafet Dixon Solano
* Kenneth Fuentes Martínez

### WORKING PROGRESS

* [Lucid Chart-Diagrama de clases](https://app.lucidchart.com/invitations/accept/2abd4f11-448c-4714-88a5-3e310cbdbd56)
* [Jira-Planeamiento del proyecto](https://dixon.atlassian.net/secure/RapidBoard.jspa?rapidView=4&projectKey=PD2&view=planning&issueLimit=100)
* [GitHub-Controlador de versiones](https://github.com/JafetDS/Proyecto2_DatosI_1semestre_2020)

# Documentación Externa
## Breve Descripción del problema
Se nos pide crear una aplicación móvil ya sea para Android o IOS, llamada CockTime, de tipo Red Social, que funcione para unir a toda la comunidad de chefs del mundo y a empresas(restaurantes, hoteles), en ella se compartirán recetas y tips gastronómicos. Esta se creara mediante la arquitectura cliente-servidor con la implementación de un REST API. La aplicación tendrá un feed donde se verán las recetas o tips de personas o empresas que sigues llamado "NewsFeed", este será la primera pagina que se verá al entrar a la aplicación, también contara con un apartado de "Búsqueda", en el se podrá realizar búsquedas de personas, chefs y empresas, debe contar con un apartado de "Crear receta", para que los usuarios puedan crear y compartir sus propias recetas, también se debe incluir un apartado de "Notificaciones", para que el usuario reciba notificaciones cuando una persona interactua con alguna de sus recetas, y por ultimo la aplicación debe contar con un apartado de "Mi Perfil", donde se podrá editar el perfil y también se podrá revisar o ver sus propias recetas.

## Descripción de las estructuras de datos utilizados
### Arbol Binario
Creamos un Árbol binario para almacenar los perfiles de los usuarios y chefs inscritos en la aplicación, ya su método de búsqueda es muy eficiente. El Árbol  binario cuenta con un puntero conocido como "Nodo", también cuenta con sus métodos básicos, como Contains, Insert y delete.

### Árbol AVL
Este lo utilizamos para el manejo de las recetas creadas y publicadas dentro de la aplicación, al igual que el árbol binario, su algoritmo de búsqueda es realmente eficiente, ya que para este tipo de árbol se tiene que tener el árbol perfectamente balanceado. Este al igual que el arbol binario cuenta con las funciones básicas, como Insert, Delete, pero ademas de eso también cuenta con otros métodos, como Balance.

### Árbol Splay
Este se utiliza para guardar la información de las empresas, se utiliza este con la finalidad de su eficiencia a la hora de frecuentar los nodos, o sea, entre mas frecuente sea el uso del nodo, mas rápido de acceder se vuelve y así al contrario con los menos usados. Este al igual cuenta con los métodos básicos, como Insertar y delete, pero ademas de esos cuenta con sus métodos para su rotación, Zig, Zig-Zag y Zig-Zig.

## Descripción de los algoritmos desarrollados
### --------

## Problemas encontrados en forma de bugs en Jira
### --------