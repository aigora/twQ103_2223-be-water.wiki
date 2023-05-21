En esta página, explicaremos de forma detallada el funcionamiento del código realizado para el programa, explicando con ayuda de las imágenes cada parte del mismo.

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
    
 -Comenzaremos declarando las variables, estructuras implicadas, etc.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/7ec4cb65-6b33-4fbb-992f-7e163c1f7eb1)

 -Como en la anterior función, volveremos a usar dos sentencias condicionales de tipo do-while que nos permitirá que no haya números negativos y que 
  el número del mes tenga un valor real. 

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/cf510c9a-fae0-4b2a-bdf0-5db99365e90d)

 -A continuación pedimos de nuevo el nombre del barrio, buscamos el fichero y en caso de no existir lo mandamos al menú para que añada los datos.
  
  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/4626c277-c702-4403-8163-865d4b8efd07)

 -Acto seguido, ignoramos la primera línea, pues el encabezado ya no nos sirve.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/92dbbaf8-8ba8-450e-86ee-1cbcc7dc7808)

 -Al realizar esto, desplegamos un menú de 5 opciones a emplear, acompañado  de un bucle do-while que asegure que el número escogido esté entre ese 
  número de opciones.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/7f6bcdeb-6a04-4942-96e3-a4ba84c73bd0)
 
 -Para estudiar las opciones dadas en el menú, representaremos un switch-case donde cada 'caso' representará el código de cada opción.

  En el caso 1, daremos a elegir entre máximo y mínimo y calculándolo mediante un bucle for que guarde la posición de dicho máximo, así como cual es el 
  mayor valor de pH.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/8e9c8a56-48ab-4836-be0c-ff1f7f7c860e)

  Después de esto, haremos unos bucles que nos permitan calcular los valores máximos.  

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/070f3267-4c6f-43c9-b6ea-f626aebbbd40)

  Para finalizar este caso, imprimiremos en pantalla los resultados.
  
  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/cf3d03d4-675f-496d-a9d1-2ec1e6e057c6)

  Por otro lado, para calcular el mínimo será empleando bucles de la siguiente manera.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/ac8b6b82-8941-4b5d-b086-daee2d4d9d20)

  Teniendo que imprimirlos por pantalla.
  
  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/9bc35fae-0465-4d0d-a83a-66beb8faffec)

  En el caso 2, se calculará la media del parámetro a escoger.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/23536884-6eb1-489d-85e1-3bb033a590a3)

  A partir de ello, imprimimos resultados.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/c292169a-b6f5-487e-9b6e-e11242360c25)

  En el caso 3, escogeremos parámetro para ordenarlo de menor a mayor.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/cc2799a0-31fa-4f71-9993-d83b2709d6ff)

  En el caso 4, elegiremos parámetro para ordenarlo de mayor a menor.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/d445804c-ce08-4724-ad0d-f311089a0d2d)

  Siendo el caso resultante, el regreso al menú.

  ![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/2c67cf9f-ed7f-4e83-9d4e-56d195eb6cf3)

En base a esto, realizaremos una función que nos  permita ordenar parámetros de mayor a menor.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/8170a767-1990-4307-83c1-eaec4c262add)

Continuando con otra que nos permita ordenar parámetros.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/fc038827-880a-40f6-980e-2493a7be460a)

Estableceremos una guía mediante una función, con su menú y con su bucle que permita que la opción escogida esté presente dentro del mismo.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/0ba723c1-b038-4cbd-9825-b8e2fd7b431f)

Relacionaremos la opción escogida de dicho parámetro con su fichero a archivar.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/60b9753b-122e-4583-b9e7-1f9f4d7ccdba)

En base a esto, realizaremos una función que me permita 

En relación a dicho switch-case, realizaremos una función que nos permita relacionar el carácter con el pH.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/9ee64404-f67e-48f6-b11d-f92f01c3e2e3)

Al igual que hemos hecho con el pH, ahora ligaremos el parámetro de conductimetría a su fichero determinado.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/bb7bb4e5-6dd1-4927-9635-59636e664d8d)

De la misma forma, realizaremos el mismo proceso con la turbidez.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/847d5eda-c81d-47da-8a9e-79989f994dc8)

Para finalizar todos los parámetros, realizaremos la misma relación parámetro-fichero con los coloides.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/90d872a5-2c42-4532-b3e8-d960836763d2)

Ahora nos disponemos a calcular mediante una función el pH máximo,  guardando la posición del mismo.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/26ec29f2-6fd2-4b97-936b-45543993b5bd)

Para finalizar con el código, aquí está el cuerpo del programa.

Por un lado tendremos la definición de variables, así como el menú de opciones generales del programa, incluyendo como siempre el menú que certifique que la opción escogida está dentro de las opciones a emplear.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/3de881d3-f555-4e3b-b799-ae29a31fe4d6)

Por otro lado, tendremos el switch-case con las opciones generales del programa.

![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/85b5f321-6fc1-4d96-a585-ab1d58a3a87d)
![image](https://github.com/aigora/twQ103_2223-be-water/assets/60856311/b175c332-d9de-4b59-8d05-9dc2f3d3e3dc)





















     
     















