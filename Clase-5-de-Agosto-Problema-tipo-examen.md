Problema: Se tienen los datos de un trabajador y son nombre, paterno y teléfono.
El trabajador tiene un sueldo base de 4000 pesos y se le desea hacer depósitos de 4000 considerando las horas extras, cada hora se paga a 80 pesos:

1- Aplicar la normalizacion

<pre>
<code>

Create table trabajador(
id_trabajador int,
nombre varchar2(150),
paterno varchar2(150),
telefono varchar2(10),
CONSTRAINT PK_id_trabajador primary key (id_trabajador)
);

create table nomina(
id_nomina int,
id_trabajador int,
sueldoBase float,
horasExtras int,
CONSTRAINT PK_id_nomina primary key (id_nomina),
CONSTRAINT FK_id_trabajador  foreign key (id_trabajador) REFERENCES trabajador(id_trabajador)
);

CREATE SEQUENCE SEC_trabajador
START WITH 1
INCREMENT BY 1
NOMAXVALUE;


CREATE SEQUENCE SEC_nomina
START WITH 1
INCREMENT BY 1
NOMAXVALUE;

</pre>
</code>

2- Crear un procedimiento para pagar la nómina, considerando el id del trabajador y las horas extras.
<pre>
<code>
CREATE OR REPLACE PROCEDURE GUARDAR_trabajador(
my_id_trabajador out integer, my_nombre in varchar2, my_paterno in varchar2, my_telefono in varchar2 )
AS
BEGIN
select SEC_trabajador.NEXTVAL INTO my_id_trabajador FROM DUAL;
insert into trabajador VALUES (my_id_trabajador, my_nombre, my_paterno, my_telefono);
END;
/

</pre>
</code>

<pre>
<code>
CREATE OR REPLACE PROCEDURE Generar_nomina(
my_nombre in varchar2, my_paterno in varchar2, my_telefono in varchar2,
my_id_nomina out integer, my_sueldoBase in float, my_horasExtras in integer)
AS
VALOR_id_trabajador integer;
BEGIN
GUARDAR_trabajador(VALOR_id_trabajador, my_nombre, my_paterno, my_telefono);
select SEC_nomina.NEXTVAL INTO my_id_nomina FROM DUAL;
insert into nomina VALUES (my_id_nomina, VALOR_id_trabajador, my_sueldoBase, my_horasExtras);
END;
/

DECLARE 
VALOR integer;
BEGIN
Generar_nomina('Juan', 'Campos','55-22-44',VALOR,4000,0);
END;
/

SELECT * FROM trabajador
select * from nomina

</pre>
</code>

3- Crear un disparador que impida que se realice un deposito que no sea en los días 28