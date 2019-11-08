# Datos en C#
La información es almacenada en variables, las variables pueden ser de diferentes tipos, no es lo mismo un número que un texto, o que un aglomerado de datos.

## Textos

Los textos se pueden almacenar de varias maneras pero para simplificar haremos uso de los ```string```

```csharp
string miTexto = "Hola mundo";
Console.WriteLine(miTexto);
Console.WriteLine("Escribe el texto que deseas buscar:")
string buscar = Console.ReadLine();
```

## Números

Los números pueden ser de diferentes tipos nosotros usaremos los siguientes:
* float
* int
* double


## Booleanos

Son un tipo de dato que solo almacenan true o false. Se suelen usar en condiciones (mayorEdad, disponible,...)

```csharp
int edad = 19;
bool mayorEdad = edad >=18 ? true : false;

bool disponible = true;
bool agotado = false;
```
## Structs (Estructuras)

Las estructuras permiten crear nuestros propios tipos de datos con los cuales podremos trabajar, por ejemplo si queremos almacenar información de un libro podemos hacer una estructura que tenga la información relativa a ese libro

```csharp
//Creación de una estructura llamada libro que contiene 
//atributos de titulo, autor e ISBN
struct Libro
{
   public string titulo;
   public string autor;
   public string isbn;
}

//Creo un libro vacío
Libro miLibroEjemplo = new Libro();
//relleno los datos, para acceder a cada atributo basta usar un punto
miLibroEjemplo.titulo = "Título de mi libro";
miLibroEjemplo.autor= "Autor de mi libro";
miLibroEjemplo.titulo = "ES123456FR78";

```

## Arrays

Son colecciones de elementos iguales, con acceso posicional. Estos elementos pueden ser números, textos, o incluso structs.

La primera posición de un array siempre será el 0.

```csharp

//Crea un array llamado arrayInt con 10 elementos.

int[] arrayInt = new int[10];

//En la primera posición (0) almaceno un 15
arrayInt[0] = 15;


```



# Bucles
Es una secuencia que ejecuta repetidas veces un trozo de código, hasta que la condición asignada a dicho bucle deja de cumplirse.

## Bucle for
Utilizado generalmente para recorrer arrays o repetir operaciones tantas veces como se quiera.
```csharp
//Empieza en Cero podría empezar en el número que quieras y acabar en el que tú quieras, en este caso va del 0 al 4 (el cinco no se incluye puesto que es menor estricto)...

for(int i=0;i<5;i++) { 
   Console.WriteLine("Estoy repitiendo esto " + i + " veces");
}


```

## Bucle while

Repite un código hasta que se cumple una condición.
```
mientras condición hacer
       cosa
       cosa
      ….
fin mientras

```

Ejemplo utilizado a diario en clase un menú.


```csharp

bool salir = false;
while(salir == false)
{
   //Mostramos opciones del menú
   if(opcionElegida == "salir")
   {
      salir = true;
   }
}
```

# Condicionales

## IF
En base a una condición ejecuta unas instrucciones u otras, permite cambiar el "rumbo" del programa en base a condiciones.


```csharp
if(condición)
{
//Cosas
}
else if (condición2 && condicón3)
{
//Otras cosas
}
else
{
//Cosas para el resto
}


```


# Archivos en C#

## Introducción
Hasta ahora nuestros programas en C# han utilizado registros  y variables en memoria por lo que al cerrar la ejecución o al apagar el equipo la información almacenada se ha perdido y hemos tenido que volver a introducir los datos.
Existen diversas maneras para que la información no se pierda al cerrar la aplicación en esta ocasión vamos a hacer uso de los ficheros de texto.

### Streams
La lectura y escritura en un fichero son hechas a través del concepto genérico stream, más allá de las definiciones técnicas que podamos encontrar nos interesa saber lo siguiente:

•	Si los datos son transferidos desde una fuente externa al programa, se habla de leer el stream.

•	Si los datos son transferidos desde el programa a una fuente externa, se hablará de escribir el stream.

C# nos permite utilizar las clases Reader y Writer para facilitarnos el trabajo con el manejo de ficheros.

A la hora de trabajar con un Fichero es importante seguir una secuencia:
1.	Abrir el fichero.
2.	Trabajar (mientras haya texto leer/escribir información).
3.	Cerrar el fichero.

Los streams pueden ser de lectura o de escritura, aquí se muestra un ejemplo:

#### Ejemplo de StreamWriter
El StreamWriter es una clase de C#, la cual nos permitirá escribir en ficheros. En caso del fichero existir lo abre y podemos decidir si lo que queremos es sobreeescribir el contenido o simplemente añadir al final del documento una nueva línea.

Al crear el objeto de tipo StreamWriter ```StreamWriter miStreamWriter = new StreamWriter(ficheroParaEscribir, addContenido)``` podemos elegir el nombre del fichero a escribir, así como el modo de escritura que se usará.

Para el modo de escritura se utiliza un dato de tipo ```bool``` el cual puede tener el valor de ```true``` para añadir contenido al final del documento o puede ser ```false``` para así sobreescribir el fichero si ya existe.
```csharp
//Para crear un stream de escritura es necesario hacer uso de StreamWriter
string ficheroParaEscribir = "miFichero.txt";
bool addContenido = true;

//Creamos un stream para crear un fichero (si el fichero no existe lo crea, sino añade o reemplaza el existente)
StreamWriter miStreamWriter = new StreamWriter(ficheroParaEscribir, addContenido); 
// Añade al fichero el texto "Nueva linea de texto"
miStreamWriter.WriteLine("Nueva linea de texto");
//Cerramos el fichero y se guardan los cambios
miStreamWriter.Close();
```
#### Ejemplo de StreamReader

Al igual que StreamWriter, StreamReader es una clase que nos facilitará la vida con el trabajo con ficheros, en este caso es una clase que nos permite leer ficheros y almacenar su contenido en variables.

En este caso el constructor solo necesita el nombre del fichero a leer.

```csharp
//Para iniciar la lectura de un fichero es necesario utilizar una instancia de StreamReader
//para inicializarlo es necesario pasarle un string con el nombre del fichero
string nombreFichero = "miFichero.txt";            
streamReader = new StreamReader(nombreFichero);
//Leemos en un string todo el contenido del fichero
string text = streamReader.ReadToEnd();
Console.WriteLine("\t El texto que contiene el fichero es: \n" + text);
streamReader.Close();
```

### Métodos de Lectura

ReadLine() Al igual que Console.ReadLine(), este método lee una línea completa de un fichero de texto hasta el siguiente Enter.
	string línea = Sr.ReadLine();

ReadToEnd() este método lee la información que hay desde la lectura anterior (que se pudo haber realizado con un ReadLine) hasta el final del archivo, y todo en el mismo string
	string línea = Sr.ReadToEnd();

Read() es capaz de leer un carácter a la vez.

Para leer o escribir un archivo habrá que seguir el proceso descrito más arriba (abrir, trabajar, cerrar).


# Bibliografía
[Datos de tipo Bool](https://docs.microsoft.com/es-es/dotnet/csharp/language-reference/keywords/bool)
[Documentación ficheros](https://studylib.es/doc/7096513/guia%2312--tema--%E2%80%9Carchivos-en-c%23%E2%80%9D)
[Clase Lista](https://docs.microsoft.com/es-es/dotnet/api/system.collections.generic.list-1?view=netframework-4.8)
