# Ejercicio 1:

Dada la siguiente matriz donde cada fila representa un producto, y cada columna las ventas en diferentes días.

```
$ventas = [
    [10, 5, 8],   // Producto 1
    [7, 12, 3],   // Producto 2
    [4, 6, 9]     // Producto 3
];
```

## Se debe realizar lo siguiente:

    1. Calcular el total vendido por cada producto.
    2. Encontrar qué producto vendió más.
    3. Calcular el total general de ventas.
    4. Mostrar el día (columna) con más ventas totales.


# Ejercicio 2:

Dado el siguiente array de productos

```
$productos = [
    ["nombre" => "Laptop", "precio" => 1500, "stock" => 5],
    ["nombre" => "Mouse", "precio" => 20, "stock" => 0],
    ["nombre" => "Teclado", "precio" => 50, "stock" => 10],
    ["nombre" => "Monitor", "precio" => 300, "stock" => 3],
    ["nombre" => "USB", "precio" => 15, "stock" => 20]
];
```

## Se debe realizar lo siguiente:

    1. Filtrar productos con stock disponible.
    2. Filtrar productos “vendibles” (Precio mayor a 30 y Stock mayor a 0).
    3. Calcular el valor total del inventario.
    4. Encontrar el producto más caro (Que tenga stock).
    5. Ordenar los productos por precio de mayor a menor (Realizar array con solo nombres).

# Ejercicio 3:

Según el siguiente enunciado

```
$a=5;
$b=6;
$x=8;
$c=20;
$print="";

if ($a <= $b and $b >= $c){
    if ($x <= $c and $c >= 10){
        $print="Feliz Navidad";
    }
}else{
    if ($c > $x or $x <= $b){
        $print="Feliz Año";
    }
}

echo $print;
```

## Responder lo siguiente:

    1. ¿Que evalúa la primera condición?
    2. ¿Entra al if o al else?
    3. ¿Qué valor toma $print?
    4. ¿Qué pasa si $c = 5? ¿Cual sería el resultado?
