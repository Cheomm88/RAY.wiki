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


## Listas

Las listas podemos considerarlas como la evolución de los arrays, en ellas podemos modificar el tamaño de las mismas añadiendo un elemento.

Otra función muy útil es la de Sort (ordenar) veamos un ejemplo.

```csharp
//Supongamos que tenemos un struct con las puntuaciones de un juego con nombre, puntación y la fecha....
struct Highscore
{
    public string Name;
    public int Score;
    public string Date;

}

//Podemos crear una lista de la siguiente manera

List<Highscore> records = new List<Highscore>();

//Podemos añadir siempre que queramos nuevos elementos
for(int i = 0; i < 10; i++)
{
   Highscore newRecord = new Highscore ();
   newRecord.Name = "Skrillex";
   newRecord.Score = 128;
   newRecord.Date = "16/01/1988";
   //Añade record
   records.Add(newRecord);
}

//Usamos la función sort para ordenar. Lo que hace es comparar dos elementos de la lista en este caso s1 y s2.

records.Sort((s1, s2) => s1.Score.CompareTo(s2.Score));


```


# Bibliografía
[Datos de tipo Bool](https://docs.microsoft.com/es-es/dotnet/csharp/language-reference/keywords/bool)
[Documentación ficheros](https://studylib.es/doc/7096513/guia%2312--tema--%E2%80%9Carchivos-en-c%23%E2%80%9D)
[Clase Lista](https://docs.microsoft.com/es-es/dotnet/api/system.collections.generic.list-1?view=netframework-4.8)
[Ordenar Listas](https://stackoverflow.com/questions/6424420/how-to-sort-a-list-by-a-integer-stored-in-the-struct-my-list-holds/6424553)
