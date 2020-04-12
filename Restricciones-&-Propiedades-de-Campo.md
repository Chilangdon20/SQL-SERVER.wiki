Una **restricción** consiste en la definición de una **característica adicional que tiene una columna o una combinación de columnas,** suelen ser características como valores no nulos (campo requerido), definición de índice sin duplicados, definición de clave principal y definición de clave foránea (clave ajena o externa, campo que sirve para relacionar dos tablas entre sí).


# **restricción1:** 

Una restricción de tipo 1 es una restricción que aparece **dentro de la definición de la columna después del tipo de dato y afecta a una columna, la que se está definiendo.**

# **restricción2:**


Una restricción de tipo 2 es una restricción que se define después de definir todas las columnas de la tabla y **afecta a una columna o a una combinación de columnas.**


La cláusula **NOT NULL** indica que la columna **no podrá contener un valor nulo,** es decir que se deberá rellenar obligatoriamente y con un valor válido (equivale a la propiedad requerido Sí de las propiedades del campo).


La cláusula **CONSTRAINT** sirve para definir una **restricción que se podrá eliminar cuando queramos sin tener que borrar la columna.** A cada restricción se le asigna un nombre que se utiliza para identificarla y para poder eliminarla cuando se quiera.

Como restricciones tenemos la de clave primaria (clave principal), la de índice único (sin duplicados), la de valor no nulo, y la de clave foránea.