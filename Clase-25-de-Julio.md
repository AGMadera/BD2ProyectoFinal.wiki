Ejemplo de un update para el caso de la tabla Producto, actualizamos por nombre
1) Crear un 

<pre>
<code>
CREATE OR REPLACE PROCEDURE actualizar_producto_nombre(my_nombre in varchar2, my_costo in float)
as
begin 
UPDATE producto SET costo = my_costo WHERE nombre=my_nombre;
end;
/

</pre>
</code>