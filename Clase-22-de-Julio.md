Objetivo: Generar un disparador y un procedimiento almacenado y probarlos en interfaz de usuarios.

Paso 1: Crear la siguiente tabla: <pre><code>CREATE TABLE producto(
id_producto INTEGER,
nombre VARCHAR2(180),
costo float
);
</pre></code>


Paso 2: Generar un procedimiento para guardar un producto.<pre><code>CREATE OR REPLACE PROCEDURE GUARDAR_PRODUCTO(my_id IN INTEGER,
my_nombre IN VARCHAR2, my_costo IN FLOAT)
AS
BEGIN
INSERT INTO PRODUCTO VALUES(my_id, my_nombre, my_costo);
END;
/
</pre></code>