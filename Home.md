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




# Bibliografía
[Datos de tipo Bool](https://docs.microsoft.com/es-es/dotnet/csharp/language-reference/keywords/bool)
[Documentación ficheros](https://studylib.es/doc/7096513/guia%2312--tema--%E2%80%9Carchivos-en-c%23%E2%80%9D)
[Clase Lista](https://docs.microsoft.com/es-es/dotnet/api/system.collections.generic.list-1?view=netframework-4.8)
