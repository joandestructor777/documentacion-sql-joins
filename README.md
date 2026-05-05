## Documentación trabajo JOINS Y POSTGRESQL 

### LEFT JOIN

- El **LEFT JOIN** nos sirve para hacer un cruzado o complementación de información entre tablas, como nos explicaste en la reunión, Ram, los **JOINS** genera una especie de intersección entre tablas, aqui veremos algunos ejemplo compuestos por imágenes y algo de teoria para entenderlos mejor. 

Como decia, el **left join**, ahora sí, es un join que nos permite unir dos tablas por medio de un campo unico, o sea, un **ID**.  

La diferencia con el **INNER JOIN**, que fue el que vimos en clase, es que el **INNER JOIN** o **JOIN**, nos trae las tablas que cumplen la condición en ambos lados.  

Pero, en el **LEFT JOIN**, lo que pasa es que nos trae toda la informacion completa de la tabla izquierda.  

Por otro lado, de la tabla derecha, nos traerá tambien toda la información, y si no cumple la condición, igual la muestra, pero la mostrará como **NULL**.  

A continuación crearemos un registro en la tabla pacientes para que este no tenga ninguna cita, ya que todos cuentan con una y no veremos el comportamiento para este **JOIN**

### EJEMPLO VISUAL: 

![imagen del nuevo registro](./images/imagen1.png)

Una vez agregamos el nuevo registro Ram, podemos hacer la consulta y veremos que ocurre, aqui el ejemplo primero de la consulta: 

![imagen del nuevo registro](./images/imagen2.png)

Este es el resultado que veremos de la consulta: 

![imagen del nuevo registro](./images/imagen3.png)

Como vimos, el **LEFT JOIN** nos permite hacer uniones entre 2 o más tablas sin que su lado derecho tenga que cumplir la condición, devolviendonos un **NULL** como respuesta.

### RIGHT JOIN

Esta union nos permite realizar la misma acción que el **LEFT JOIN** a diferencia que esta nos mostrara el null del  lado izquierdo, o sea, mostrara todo lo de la tabla derecha, pero si en nuestra tabla izquierda hay algun null, no dudara en mostrarlo, asi la condición no se cumpla.

**CUIDADO** en esta parte, mostraremos como puede llegar a verse, pero esto realmente no podemos aplicarlo en nuestra database actual, ya que las FK no nos permiten crear una cita con un paciente que no existe o un medico, por lo tanto, simularemos como puede verse.

Aquí mostraré la restricción que nos da al intentarlo, esto es algo bueno porque no nos permite ingresar campos inválidos: 

![imagen de paciente inválido en la tabla](/images/imagen7.png)

### RESTRICCIÓN QUE NOS DA PGADMIN
![imagen de paciente inválido en la tabla](/images/imagen8.png)


### EJEMPLO VISUAL: 

![imagen del nuevo registro](./images/imagen4.png)

### RESULTADO RIGHT JOIN

![imagen del nuevo registro](./images/imagen5.png)



# GROUP BY

**GROUP BY** nos sirve para agrupar filas que tengan los mismos valores, o relacionados, normalmente se usan en métodos como **COUNT**, **SUM** y demás, estos agrupan filas por x condición, pero esta condición sera dicha mas adelante en el **GROUP BY**, a continuación un ejemplo:

### CONSULTA 1

![imagen del query group by](./images/imagen9.png)

### RESULTADO 1

![imagen del nuevo registro resultado](./images/imagen10.png)


### INTERPRETACIÓN 1

Aqui resumido nos quiere decir, el paciente con id 3 tiene 2 citas en total, el 4 solamente 1 y asi consecutivamente.

### CONSULTA 2

![imagen del query group by](./images/imagen11.png)

### RESULTADO 2

![imagen del nuevo registro resultado](./images/imagen12.png)


### INTERPRETACIÓN 2

Aqui resumido nos quiere decir, el medico con id 3 tiene 2 citas en total en su dia, el 2 igual cuenta con 2 citas y asi consecutivamente.


# LIMIT

Este atributo nos permitira seleccionar la cantidad de registros que queremos ver, si ponemos 3, solo nos mostrará 3 de la consulta que hagamos, asi esta nos arroje 100.

### EJEMPLO VISUAL 

### CONSULTA 1

![imagen del nuevo registro resultado](./images/imagen13.png)

### RESULTADO 1

![imagen del nuevo registro resultado](./images/imagen14.png)

### CONSULTA 2

![imagen del nuevo registro resultado](./images/imagen15.png)

### RESULTADO 2

![imagen del nuevo registro resultado](./images/imagen16.png)


# OFFSET

**OFFSET** lo que nos permite es saltarnos los campos que le pasemos, es como un **SKIP** en **LINQ**, le decimos cuantos se salte y mostrará todo menos esos primeros, aqui los ejemplos de **OFFSET**, ah y podemos usarlo con **LIMIT** ques es como lo mas visto.

### EJEMPLOS VISUALES

### CONSULTA SIN LIMIT

![imagen del nuevo registro resultado](./images/imagen17.png)

### RESULTADO SIN LIMIT

![imagen del nuevo registro resultado](./images/imagen18.png)


### CONSULTA CON LIMIT

![imagen del nuevo registro resultado](./images/imagen19.png)

### RESULTADO CON LIMIT

![imagen del nuevo registro resultado](./images/imagen20.png)



