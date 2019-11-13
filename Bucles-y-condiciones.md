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


