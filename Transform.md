# Transform
El componente del Transform es el elmento que permite almacenar la información de un GameObject en el espacio (2D o 3D) esto supone que podremos desde código modificar la posición de un objecto, la rotación o incluso su tamaño.

Aquí veremos algunos ejemplos de como mover, rotar o escalar un objeto.

## Posición
La posición de un objeto en Unity se encuentra en el transform, se puede acceder al transform del GameObject que contiene el Script directamente, de la siguiente manera.

``transform.position = new Vector3(1.0f,2.5f, 3.0f);``

De esta manera estamos modificando la posición al punto en el espacio (1.0f, 2.5f, 3.0f).

Para lograr el efecto de mover algo podemos modificar el script de la siguiente manera `transform.position += new Vector3(1.0f,2.5f, 3.0f);` de modo que a la posición actual se le suma un desplazamiento de (1.0f, 2.5f, 3.0f) unidades. Si se realiza esto en el `Update` el GameObject se movera en una dirección hasta desaparecer.

## Rotación
La rotación en el espacio 3D suele trabajarse con los Quaterions, pero por suerte para nosotros Unity permite trabajar con ángulos y rotaciones por cada eje.

Para modificar la rotación se utiliza la función `Quaternion.Euler` que transforma los grados a un Quaterion y de ese modo podemos asignarlo a nuestro transform.rotation
`        transform.rotation = Quaternion.Euler(3f, 2f, 0f);
`
Si ponemos lo siguiente en el Update nuestro GameObject rotará

`        transform.rotation += Quaternion.Euler(3f, 2f, 0f);
`
## Escala

La escala funciona de manera parecida a los otros dos apartados anteriores.

Asignarle un tamaño fijo
        `transform.localScale = new Vector3(3f, 2f, 0f);`
Igualmente en el Update podríamos hacer que crezca indefinidamente.
