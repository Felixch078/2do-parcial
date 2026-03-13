# 2do-parcial
Segundo parcial de programacion basica

En este codigo creamos un sistema sencillo para gestionar productos de una tienda, aplicando encapsulación, herencia y polimorfismo en C#
el codigo permite representar dos tipos de productos:

1.Productos electrónicos

2. Productos alimenticios

Todos los productos comparten atributos comunes (nombre, código, precio, cantidad), pero el cálculo de impuestos varía según el tipo de producto que se este representando los calculos del producto serian los siguientes:

Electrónicos ITBIS = precio × 18%

Alimentos Impuesto = precio × 8%

# Clase base Producto

El codigo tienen un clase padre o base la cual tiene los atributos que deben tener los 2 productos y el metodo mostrar con el cual podremos mostrar en patalla toda la informacion de los productos como el nombre, codigo, precio y cantidad ademas de tener un constructor para inciar los valores con y tambien tiene el metodo calcular impuesto con virtual para poder usar polimorfismo.

# Clase ProductoElectrico

Esta es una clase heredada de la clase producto tiene un atributo mas el cual seria la garantia por mese ademas de reescribir el calculo del impuesto

# Clase ProductoAlimenticio

esta es otra clase heredad de la clase producto, esta tiene el atributo fecha de vencimiento y tambien reescribe el calculo de impuesto

# MAIN

en el metodo main se usa un condicional para que el usuario pueda seleccionar el producto que quiere representar ya sea alimenticio o electronico segun el que eliga el codigo va a crear un nuevo producto usando una de las clases heredadas para que el usuario pueda ingresar los datos del producto y en pantalla se le muestren los datos, el impuesto y la garantia o fecha de vencimiento segun el producto que haya seleccionado


