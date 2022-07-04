Al inicio del trabajo no sabíamos muy bien como aplicar los diferentes filtros que queríamos crear, pero con un poco de investigación las cosas se fueron facilitando. En primer lugar realizamos que debíamos de crear una función en C, la cual leyera la imagen y sus diferentes aspectos, como por ejemplo un vector con todos los diferentes que conforman la imagen así como el tamaño de la misma.

***

# 1.Registros AVX
Para manejar el vector de bytes mencionado anteriormente, es necesario utilizar los registros AVX y sus diferentes operaciones aritméticas. Estos registros son de gran utilidad a la hora de crear filtros ya que tienen una capacidad de hasta 256 bytes, que a la hora de manejar miles de bytes como lo pueden llegar a tener una imagen, facilita mucho todo.

    •##  Nota: Esta habilidad fue aprendida a través de la clase del profe en estos registros, así como investigando en el libro del curso del Lenguaje Ensamblador. 


