Una **restricción** consiste en la definición de una **característica adicional que tiene una columna o una combinación de columnas,** suelen ser características como valores no nulos (campo requerido), definición de índice sin duplicados, definición de clave principal y definición de clave foránea (clave ajena o externa, campo que sirve para relacionar dos tablas entre sí).


# **restricción1:** 

Una restricción de tipo 1 es una restricción que aparece **dentro de la definición de la columna después del tipo de dato y afecta a una columna, la que se está definiendo.**

# **restricción2:**


Una restricción de tipo 2 es una restricción que se define después de definir todas las columnas de la tabla y **afecta a una columna o a una combinación de columnas.**


La cláusula **NOT NULL** indica que la columna **no podrá contener un valor nulo,** es decir que se deberá rellenar obligatoriamente y con un valor válido (equivale a la propiedad requerido Sí de las propiedades del campo).


La cláusula **CONSTRAINT** sirve para definir una **restricción que se podrá eliminar cuando queramos sin tener que borrar la columna.** A cada restricción se le asigna un nombre que se utiliza para identificarla y para poder eliminarla cuando se quiera.

Como restricciones tenemos la de clave primaria (clave principal), la de índice único (sin duplicados), la de valor no nulo, y la de clave foránea.


La cláusula **PRIMARY KEY** se utiliza para definir la columna como clave principal de la tabla. Esto supone que la columna no puede contener valores nulos ni pueden haber valores duplicados en esa columna, es decir que dos filas no pueden tener el mismo valor en esa columna.

Identifica de manera unica cada registro con la tabla

En una tabla no pueden haber varias claves principales, por lo que no podemos incluir la cláusula PRIMARY KEY más de una vez, en caso contrario la sentencia da un error. No hay que confundir la definición de varias claves principales con la definición de una clave principal compuesta por varias columnas, esto último sí está permitido y se define con una restricción de tipo 2.

Una **clave externa-(Foreign Key)** es una columna o grupo de columnas en una tabla de base de datos relacional que proporciona un enlace entre los datos en dos tablas. Actúa como una referencia cruzada entre tablas porque hace referencia a la clave primaria de otra tabla, estableciendo así un enlace entre ellas.

La mayoría de las tablas en un sistema de base de datos relacional se adhieren al concepto de clave externa. En bases de datos complejas y almacenes de datos, los datos en un dominio deben agregarse en varias tablas, manteniendo así una relación entre ellas. El concepto de integridad referencial se deriva de la teoría de claves externas.

Las claves foráneas y su implementación son más complejas que las claves primarias