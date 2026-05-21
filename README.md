# Resumen
Este proyecto representa la estructura mínima y fundamental de una aplicación de escritorio desarrollada en Java utilizando el framework JavaFX. El ejercicio se enfoca en comprender el ciclo de vida de una ventana gráfica, la inicialización de la escena y el manejo de acciones básicas por consola mediante expresiones Lambda.

## Características
Estructura JavaFX Pura: Hereda de la clase abstracta Application e implementa el método de entrada obligatorio start(Stage).

Punto de Entrada Gráfico (launch): Utiliza el método estático en el main para delegar el control al hilo de ejecución de JavaFX encargado de renderizar la interfaz.

Manejo de Eventos Directo: Implementa un escuchador de acciones (setOnAction) que escribe trazas de texto de forma inmediata en la consola de comandos al interactuar con el botón.
