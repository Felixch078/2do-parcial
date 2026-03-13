# 2do-parcial
Segundo parcial de programacion basica

El objetivo es crear un sistema sencillo para gestionar productos de una tienda, aplicando encapsulación, herencia y polimorfismo en C#

La aplicación permite representar dos tipos de productos principales:

Productos electrónicos

Productos alimenticios

Todos los productos comparten atributos comunes (nombre, código, precio, cantidad), pero el cálculo de impuestos varía según el tipo:

Electrónicos ITBIS = precio × 18%

Alimentos Impuesto = precio × 8%

su estructura es la siguiente

# Clase base Producto

Atributos privados: nombre, codigo, precio, cantidad

Propiedades públicas para acceder a los atributos

Constructor para inicializar valores

Método MostrarProducto() para imprimir la información

Método virtual CalcularImpuesto() para aplicar polimorfismo

# Clase ProductoElectrico

Hereda de Producto

Atributo adicional: garantiaameses

Método sobrescrito CalcularImpuesto() precio × 18%

# Clase ProductoAlimenticio

Hereda de Producto

Atributo adicional: fechaVencimiento

Método sobrescrito CalcularImpuesto() precio × 8%


