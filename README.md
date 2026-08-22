# Gestor de Gastos

Gestor de Gastos es una aplicación web interactiva desarrollada como parte del Sprint 7 del programa de Desarrollo Web de TripleTen, cuyo objetivo es permitir al usuario administrar su presupuesto personal, registrar y eliminar gastos por categoría, y visualizar estadísticas financieras en tiempo real mediante una interfaz clara, funcional y fácil de usar.

## Descripción

Este proyecto fue concebido como un ejercicio práctico para consolidar el manejo de arrays, funciones y manipulación del DOM en JavaScript, partiendo de un diseño y una estructura HTML/CSS ya definidos por el equipo. La aplicación permite establecer un presupuesto, registrar gastos en cinco categorías (Comida, Comer fuera, Transporte, Hogar y Suscripciones), y consultar de forma inmediata el total gastado, el gasto promedio, el saldo disponible y la categoría con mayor gasto acumulado.

Toda la información se conserva en el navegador mediante `localStorage`, de modo que los datos del usuario persisten incluso después de actualizar la página, simulando el comportamiento de una base de datos de forma simplificada.

## Características

- Registro y eliminación de gastos individuales por categoría.
- Asignación y actualización dinámica del presupuesto disponible.
- Cálculo automático de gastos totales, gasto promedio y saldo restante.
- Indicador visual del estado del saldo (verde, naranja o rojo) según el nivel de riesgo financiero.
- Identificación automática de la categoría con mayor gasto acumulado.
- Desglose detallado de gastos por categoría.
- Persistencia de datos en el navegador mediante `localStorage`.
- Función de reinicio para restaurar el proyecto a sus valores por defecto.
- Interfaz responsiva adaptada a distintos tamaños de pantalla.

## Tecnologías utilizadas

**Frontend**
- HTML5
- CSS3
- JavaScript (ES6+)

**Herramientas de desarrollo**
- Git
- GitHub
- Visual Studio Code

## Estructura del proyecto

```
web_project_expenses_es/
├── index.html
├── blocks/          # Estilos por bloque (metodología BEM)
├── pages/           # Hoja de estilos principal
├── vendor/          # Fuentes tipográficas y reset CSS
├── images/          # Recursos gráficos
└── scripts/
    ├── calculations.js   # Lógica de cálculo de gastos y estadísticas
    ├── handle-html.js    # Manipulación del DOM e interacción con la interfaz
    └── index.js          # Inicialización de la aplicación y persistencia de datos
```

## Objetivos del proyecto

El desarrollo de este proyecto tiene como propósito reforzar el manejo de estructuras de datos (arrays anidados), la creación de funciones puras para cálculos financieros, y la integración de JavaScript con una interfaz HTML previamente construida, replicando el flujo de trabajo de un equipo de desarrollo real en el que distintas personas colaboran sobre un mismo proyecto.

## Mejoras futuras

Entre las mejoras contempladas para futuras versiones de este proyecto se encuentran:

- Incorporar validaciones adicionales en los formularios de entrada.
- Permitir la edición de gastos ya registrados, no solo su eliminación.
- Añadir filtros y ordenamiento en la lista de gastos.
- Incorporar gráficas para una visualización más completa de las estadísticas.
- Migrar el almacenamiento de datos a una base de datos real.

## Conclusión

Este proyecto representa una etapa dentro de mi proceso de formación como desarrollador, en la que apliqué conocimientos de lógica de programación y manipulación del DOM sobre una base de código existente. Su desarrollo refleja mi compromiso por escribir código funcional, ordenado y alineado con buenas prácticas de programación.
