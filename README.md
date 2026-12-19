# sql_select_fundamentals
Coder House practicas

¿Por qué es mala práctica usar SELECT * en producción? 

Se considera mala practica usar SELECT * en produccion porque por ejemplo:
Rendimiento: supongamos que nuestra tabla tiene 80 columnas, y solo necesito traer 4 para mi analisis, traer esas 80 columnas significaria procesar y transferir informarcion inncesario, haciendo que mi consulta se relentice.
Seguridad: Podria ocurrir de traer informacion delicada que no necesito ni me pidieron, como por ejemplo datos personales o informacion confidencial.

¿Por qué son importantes los alias para un stakeholder no técnico? Explicá con un ejemplo concreto cómo un alias transforma total_amount en algo que cualquier persona del área de finanzas puede interpretar directamente.

Supongamos que trabajo en una empresa y debo enviarle un informe al Gerente de Finanzas, el cual no sabe mucho de SQL. Si le muestro una columna llamada total_amount quizas no sepa de que se trata o a que corresponde, por lo tanto al utilizar el comando AS (alias) cambiamos de total_amount a total_facutrado, lo cual hara que entienda perfectamente que estamos tratando de representar porque utilizo nombres claros y comprensibles.
