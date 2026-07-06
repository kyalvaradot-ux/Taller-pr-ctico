# Sistema Restaurante - Programación Orientada a Objetos

## Estudiante
KELLY YOLANDA ALVARADO TANGUILA

## Descripción
Sistema desarrollado en Python para administrar productos de un restaurante utilizando Programación Orientada a Objetos.

## Estructura del proyecto

restaurante_app/
├── modelos/
│ ├── producto.py
│ ├── platillo.py
│ └── bebida.py
├── servicios/
│ └── restaurante.py
└── main.py

## Herencia aplicada

La clase Producto es la clase padre.

Las clases Platillo y Bebida heredan de Producto y reutilizan sus atributos y métodos mediante super().

## Encapsulación

El atributo __precio está protegido mediante encapsulación.

Se utilizan los métodos:

- obtener_precio()
- cambiar_precio()

para acceder y modificar el precio.

## Polimorfismo

Las clases Platillo y Bebida sobrescriben el método:

mostrar_informacion()

permitiendo mostrar información diferente según el tipo de objeto.

## Reflexión

La Programación Orientada a Objetos facilita la organización del código, la reutilización de funcionalidades y el mantenimiento de proyectos modulares mediante principios como herencia, encapsulación y polimorfismo.
