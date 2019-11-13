# Salida de texto

Los programas de consola usarán principalmente una función para mostrar información al usuario esa función es ```Console.WriteLine("mi Texto")```.

WriteLine recibe como parámetro una variable de tipo string, esto puede suponer lo siguiente:


```csharp
//Para mostrar una variable de tipo string podemos hacer lo siguiente
string miTexto = "Hola Mundo!!";
Console.WriteLine(miTexto);


//Podemos mostrar texto sin necesidad de guardarlo en una variable.
Console.WriteLine("Hola Mundo!!");

```

Además es posible unir varias variables o cadenas de texto para obtener un mensaje personalizado. Para ello basta con poner un ```+``` entre las diferentes variables.

```csharp
//Para mostrar una variable de tipo string podemos hacer lo siguiente
string miNombre= "Pedro";
Console.WriteLine("Hola " + miTexto + " ¿Cómo estás?");
```

# Entrada de información

Otra característica vital en nuestros programas para consola/terminal será la introducción de información, para ello haremos uso de la función ```Console.ReadLine()```. Esta función devuelve un string por lo que tendremos que capturarlo y utilizarlo en base a lo que necesitemos.


```csharp
//Para mostrar una variable de tipo string podemos hacer lo siguiente
string texto= Console.ReadLine();
Console.WriteLine(texto);
```
A continuación podemos hacer uso de lo visto hasta ahora. Para que el programa espere responda a un usuario en base a su nombre.
```csharp
//Para mostrar una variable de tipo string podemos hacer lo siguiente
Console.WriteLine("¿Cómo te llamas?");
string miNombre =  Console.ReadLine();
Console.WriteLine("Hola " + miTexto + " ¿Cómo estás?");
```

Como al leer ```Console.ReadLine()``` nos devuelve un ```string``` si quisieramos leer números tendremos que convertirlos. Para ello podemos usar ```Convert.ToInt32()```.

```csharp
int a = Convert.ToInt32(Console.ReadLine());
int b = Convert.ToInt32(Console.ReadLine());
int sum = a + b;

Console.WriteLine(a + " + " + b + " = " + sum);

```

