# ISO2-2022-BC04-Testing-P2
## Código de Testing
<p align="center">
 <img src="https://i.imgur.com/YXLTybT.png" width="650" height="800">
</p>

Hemos creado 3 test diferentes. En los que en cada uno creamos un tipo de triángulos segun sus lados y según sus ángulos. <br>
Comprobamos los parámetros y comprobamos que el resultado es el tipo de triángulo que queremos obtener mediante el assertEquals(expected, actual) donde el expected es: <br>
"El triangulo es EQUILATERO y ACUTANGULO"(Test1) <br>
"El triangulo es ISOSCELES y RECTANGULO"(Test2) <br>
"El triangulo es ESCALENO y OBTUSANGULO"(Test3) <br>

***

## Análisis JUnit
Comprobamos que todos los test se han ejecutado sin errores y se han completado al 100%.
<p align="center">
 <img src="https://i.imgur.com/1i0fGZq.png" width="350" height="300">
</p>
<br>
Obtenemos un 80% de cobertura en todo el proyecto. Un 100% de cobertura en los 3 test ejecutados ya que no se lanza ningún error, un 83% de cobertura en la clase Main y un 70% de cobertura en la clase Triangulo ya que es donde capturamos las excepciones y no se lanza ninguna.
<p align="center">
 <img src="https://i.imgur.com/znDPRCt.png" width="600" height="700">
</p>

***

## Análisis Surefire Report
Como podemos observar en el análisis Surefire Report hemos obtenido 3 tests, con un tiempo de ejecución de 0.06s y un Success Rate del 100%, lo que significa que se han ejecutado al completo y sin errores.
<p align="center">
 <img src="https://i.imgur.com/kwptNo6.png" width="600" height="250">
</p>
<p align="center">
 <img src="https://i.imgur.com/rbjmMcx.png" width="600" height="600">
</p>

***

## Análisis JaCoCo
Tras el análisis de JaCoCo podemos observar que la cobertura de Missed Instruction es de 74% y el de Missed Branches es de 53% en todo el proyecto.
<p align="center">
 <img src="https://i.imgur.com/kYlc6ab.png" width="600" height="150">
</p>
<p align="center">
 <img src="https://i.imgur.com/gfSVIdw.png" width="600" height="170">
</p>
<p align="center">
 <img src="https://i.imgur.com/bl0LIEy.png" width="600" height="230">
</p>
