En esta página, explicaremos de forma detallada el funcionamiento del código realizado para el programa.

Para comenzar, introducimos los include necesarios para el mismo, siendo el primero empleado para manipular ficheros, incluir archivos...el segundo para controlar procesos, siendo el último el empleado para añadir tildes y la letra ñ.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/17adf1f5-9bf9-4c6f-b06d-3b070ddcb154)

A continuación, crearemos las estructuras necesarias:

   - La primera de ellas, será la  encargada de recoger los datos del fichero, siendo estos año, mes y barrio a estudiar.
     
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/5318708c-a48a-4475-a9bb-5bcaae8e7550)

   - La segunda, estará ligada a las características químicas y físicas, así como el pH, turbidez...
    
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/655af6e8-fe03-438c-8b4a-8c8cb9f1c077)

En base a las estructuras, comenzaremos a realizar las funciones necesarias.

   - Primero, realizaremos la función del máximo de pH, siendo esta función dependiente de la estructura de fuentes realizada previamente.
    
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/d2f4fb0f-c85f-4749-80d9-3a4ec3b10b97)

   - A continuación, realizaremos la función que imprima el nombre del fichero, siendo dependiente de la otra estructura realizada con anterioridad, de 
     la forma.
     
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/f88c498b-8a09-4cbb-8517-f1ee09422780)


Una vez realizadas, comenzaremos a añadir datos,  para ello tendremos que definir variables (año fichero, mes fichero...) así como asegurándonos de que todos los ficheros tengan el mismo nombre.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/06bb984a-f618-4789-ae9c-5e560ed6076b)

   - Dentro de esta misma función para añadir los datos, representaremos dos sentencias condicionales de tipo do-while.

     La primera de ellas será la encargada de asegurar que no se utilicen números negativos en el programa.
     
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/52bb55eb-d244-40d9-99e6-ddb0d478475d)

     La segunda de ellas nos facilitará el uso del programa requiriendo únicamente números reales de forma que se identifique el mes de forma más 
     sencilla.

     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/7f9fd5df-a233-40fd-98d3-b88eb1f4bd94)

   - A continuación, pediremos un barrio a elegir por el usuario, metiendo los datos en una variable para nombrar al fichero.

     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/f5cc7807-c7a1-42cb-b42e-b72e686cded4)
  
     Una vez guardados dichos datos, procederemos a crear el fichero.
 
     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/80e52d4d-50f2-45de-a65a-ff92126bc761)

     Al haber creado el fichero, pediremos el número de fuentes, así como los parámetros, asegurándonos de que el valor del pH sea válido (entre 0  y 14) 
     e introduciendo los valores pedidos al fichero y guardándolos en el mismo.

     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/09bfd75d-7025-4186-a6de-8b4117b8f79f)

     Para finalizar con esta función, comprobaremos que el fichero se abre correctamente y lo cerraremos.

     ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/231959a6-2354-48f2-bec3-47f92b9059e6)

Una vez hemos añadido los datos, pasaremos a analizar a los mismos.
    
     - Comenzaremos declarando las variables, estructuras implicadas, etc.

      ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/7ec4cb65-6b33-4fbb-992f-7e163c1f7eb1)

     - Como en la anterior función, volveremos a usar dos sentencias condicionales de tipo do-while que nos permitirá que no haya números negativos y que 
       el número del mes tenga un valor real. 

      ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/cf510c9a-fae0-4b2a-bdf0-5db99365e90d)


     
     















