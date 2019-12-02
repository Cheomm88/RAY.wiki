Hasta ahora nuestros programas no han controlado los errores, por lo que si al escribir texto introducíamos un texto que no era el esperado sucedían cosas poco agradables (el programa se paraba...)

Lo primero es tener siempre un sistema de comprobación antes de realizar cualquier operación suceptible de que el usuario introduzca una información no esperada, aún así en ocasiones esto es complejo y podemos usar alguna de las características que C# y otros lenguajes de alto nivel nos permiten.

## Try - Catch
La instrucción try-catch permite ejecutar algo en modo "prueba" en el ```try``` (_intentar_) y en caso de que se produzca un error en alguna de las líneas del try se ejecutará el bloque del código ```catch```.

```charp
int numero = 0;
try
{
   string sToRet = Console.ReadLine();
   numero = Convert.ToInt32(sToRet);
}
catch
{
   Console.WriteLine("El texto no era un numero");
}
```

# Bibliografía
[Documentación Microsoft](https://docs.microsoft.com/es-es/dotnet/csharp/language-reference/keywords/try-catch)