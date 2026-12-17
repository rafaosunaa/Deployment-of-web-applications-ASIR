# Consultas web con PHP y MySQL

![PHP · MySQLi · HTML · WordPress](docs/images/tecnologias.svg)

Cinco prácticas muestran cómo convertir un conjunto de filas en una interfaz web. La misma consulta de existencias aparece al principio y al final, lo que permite aislar las decisiones de presentación.

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Inventario](ejercicio1-RafaelOsunaVentura/consulta.php) | La condición `unitsinstock < 100` filtra los productos en el servidor. Cada fila aporta identificador, nombre y existencias. |
| [Selección](ejercicio2-RafaelOsunaVentura/lista.php) | El nombre de cada producto pasa a ser una opción de un control `select` dentro del formulario. |
| [Empleados](ejercicio3-RafaelOsunaVentura/employees.php) | Las prácticas 3 y 4 consultan apellidos en `employees`. Permiten comparar dos salidas sobre un mismo campo. |
| [Presentación](ejercicio5/consulta.php) | El último ejercicio añade color al encabezado y a las filas. Los PDF de WordPress documentan por separado la parte de despliegue. |

**Material complementario** · [WordPress1y2-RafaelOsunaVentura.pdf](WordPress1y2-RafaelOsunaVentura.pdf) · [WordPress3-RafaelOsunaVentura.pdf](WordPress3-RafaelOsunaVentura.pdf)

## Funcionamiento

```mermaid
flowchart LR
    A["Petición HTTP"] --> B["PHP y MySQLi"]
    B --> C["Filas de la consulta"]
    C --> D["Tabla o selector HTML"]
```

## Preparación y ejecución

Usa PHP con MySQLi y una base de laboratorio vacía. Revisa antes cada `conexion.php` en una copia privada. Algunos scripts eliminan y recrean tablas. Usa credenciales desechables y limita el servidor a localhost. Para comprobar solo la sintaxis basta `php -l ejercicio5/consulta.php`.

### Preparación del laboratorio

En la primera ejecución del ejercicio 1, PHP lanzó `Unknown table 'empresa.productos'`. Los ejemplos hacen `DROP TABLE` antes de crear sus tablas. En una instancia desechable y sin datos previos, crea las tablas auxiliares antes de abrir las páginas.

```sql
CREATE DATABASE empresa;
USE empresa;
CREATE TABLE productos (id INT);
CREATE TABLE employees (id INT);
```

Para la prueba, cada copia de la página usó una conexión independiente de la configuración original, limitada a la base `empresa` y a la interfaz local. Las consultas y las vistas se ejecutaron sin cambios. Con el servidor en marcha, abre cada fichero de entrada por HTTP.

| Ejercicio | Vista comprobada | Resultado |
|---|---|---|
| 1 | Tabla de existencias | Dos filas de datos y una cabecera |
| 2 | Selector de productos | Dos opciones. Se seleccionó `raton` |
| 3 | Selección de apellidos | Tres controles de tipo radio |
| 4 | Áreas de texto | Tres campos |
| 5 | Tabla con bandas de color | Dos filas de datos y una cabecera |

### Capturas de la ejecución local

<p align="center">
<img src="docs/images/stock.png" width="48%" alt="Tabla inicial con dos productos"> <img src="docs/images/selector.png" width="48%" alt="Selector con raton seleccionado">
</p>
<p align="center"><img src="docs/images/filas.png" width="85%" alt="Tabla con cabecera verde y dos filas de distinto color"></p>

_Los dos primeros ejemplos se capturaron en Chrome a 390 píxeles de ancho y el último a 800. Los datos de los scripts dejan pasar monitor con 23 unidades y raton con 30. Las existencias de 134 y 777 quedan fuera del resultado._

## Verificación y límites

Los diez archivos pasaron la comprobación de sintaxis en PHP 8.4.28. Las cinco vistas respondieron con HTTP 200 en Chrome sobre MariaDB 11.4.8 con tablas iniciales de prueba y configuración local.

**Próximo paso.** Resolver el arranque en una base vacía, separar la preparación de datos y sustituir utf8_encode, que generó avisos de obsolescencia.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
