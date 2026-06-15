# Sistema de Facturación UNIR S.A.

## Descripción

Sistema desarrollado para la gestión y facturación de servicios públicos domiciliarios (energía eléctrica, agua y gas), aplicando los principios de Programación Orientada a Objetos (POO) y modelado UML.

El sistema permite registrar consumos, calcular automáticamente el valor de cada servicio según las tarifas establecidas, aplicar impuestos y cargos adicionales, generar el total a pagar y mostrar los resultados mediante una interfaz gráfica desarrollada en Java Swing.

## Objetivo

Aplicar conceptos de análisis, diseño e implementación de software mediante:

* Programación Orientada a Objetos.
* Diagramas UML.
* Desarrollo de interfaces gráficas.
* Validación de datos de entrada.
* Cálculo de facturación de servicios públicos.

## Funcionalidades

El sistema permite:

* Ingresar el consumo de energía eléctrica (Kwh).
* Ingresar el consumo de agua (m³).
* Ingresar el consumo de gas (m³).
* Validar que los datos ingresados sean numéricos.
* Calcular automáticamente el valor de cada servicio según la tarifa correspondiente.
* Calcular el IVA de cada servicio.
* Aplicar el cargo fijo de aseo y su respectivo IVA.
* Calcular el valor total de cada servicio.
* Calcular el total general de la factura.
* Mostrar los resultados en una interfaz gráfica.
* Limpiar los campos para realizar un nuevo cálculo.

## Programación Orientada a Objetos Aplicada

Durante el desarrollo se implementaron los siguientes conceptos:

### Abstracción

Mediante la clase abstracta `Servicio`, utilizada como base para los diferentes servicios públicos.

### Herencia

Las clases `Luz`, `Agua` y `Gas` heredan de la clase `Servicio`.

### Encapsulamiento

Los atributos de las clases se encuentran protegidos mediante modificadores de acceso y métodos de acceso controlado.

### Polimorfismo

Cada servicio implementa su propia versión del método `tipoServicio()`.

## Diagramas UML Incluidos

El proyecto contiene los siguientes diagramas desarrollados en PlantUML:

* `CasosDeUso.puml` — Representa las funcionalidades ofrecidas al usuario.
* `Clases.puml` — Describe las clases, atributos, métodos y relaciones del sistema.
* `Objetos.puml` — Muestra instancias concretas del sistema y sus valores.
* `Secuencia.puml` — Representa el flujo de interacción entre usuario, interfaz y componentes del sistema.
* `Componentes.puml` — Describe la arquitectura general del sistema y sus módulos principales.

## Tecnologías Utilizadas

* Java
* Java Swing
* Programación Orientada a Objetos (POO)
* UML
* PlantUML
* Visual Studio Code
* Apache NetBeans
* Graphviz

## Autor

**Adriano Figueroa Albarracín**

Universidad Minuto de Dios – UNIMINUTO
