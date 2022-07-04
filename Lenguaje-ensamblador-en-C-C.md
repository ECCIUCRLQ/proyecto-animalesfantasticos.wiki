# Contenidos


1.Linking
2.Sustittuir funciones
3.Utilidad en el trabajo actual


En las diferentes clases que hemos tenido a lo largo del semestre en el curso de lenguaje ensamblador, hemos tenido que aprender a utilizar lenguaje ensamblador en conjunto con C++. Saber como utilizarlos es fácil, lo complicado es que lenguaje ensamblador al ser un lenguaje de bajo nivel hacer funciones grandes como lo pueden ser ciclos se puede llegar a complicar. 

***

## 1.Linking 

Para que estos dos lenguajes puedan coexistir, se deben compilar al mismo instante a través de lo que se conoce como linking. Esto se puede ver como cuando se compila un archivo.cpp en conjunto con un archivo.s para crear un archivo ejecutable.

***

## 2.Sustituir funciones 

Lenguaje Ensamblador tiene la ventaja de que al ser un lenguaje de bajo nivel existe un manejo mas exacto de los bytes. Por lo cual, en ciertas ocasiones, puede llegar a ser beneficioso su utilización para sustituir ciertas funciones.


***

## 3.Utilidad en el trabajo actual

En el trabajo actual se utiliza lenguaje ensamblador dentro de nuestro código de C++ y Simics por la razón mencionada anteriormente, porque existe un mejor manejo de los bytes. Esto es de utilidad ya que, al manejar vector de bytes con el propósito de modificarlos para crear filtros para las imágenes, se puede manejar con una gran exactitud y recorrer 32 bytes por ciclo, o 18 o inclusive 1 byte por ciclo. Esto, no seria posible en un lenguaje de alto nivel con tanta facilidad, por eso el uso del lenguaje ensamblador.
