# MCP - Chrome DevTools


## Descripción

MCP - Chrome DevTools es una herramienta que permite a los desarrolladores interactuar con las DevTools de Google Chrome a través de una interfaz de línea de comandos (CLI). Esta herramienta facilita la automatización de tareas relacionadas con la depuración, inspección y manipulación del navegador, mejorando la eficiencia en el desarrollo web.

Visita el [repositorio de GitHub](https://github.com/tu_usuario/mcp-chrome-devtools) para obtener más información y contribuir al proyecto.


## Características principales

- **Interfaz de línea de comandos**: Permite a los desarrolladores ejecutar comandos directamente desde la terminal para interactuar con las DevTools.
- **Automatización de tareas**: Facilita la automatización de tareas comunes como la inspección de elementos, la captura de capturas de pantalla y la ejecución de scripts.
- **Integración con flujos de trabajo existentes**: Se integra fácilmente con otros flujos de trabajo y herramientas de desarrollo.
- **Documentación y ejemplos**: Proporciona documentación detallada y ejemplos para ayudar a los desarrolladores a comenzar rápidamente.


## Instalación

1. Para agregar MCP - Chrome DevTools a tu entorno Claude, usa el siguiente comando:
    ```bash
    claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
    ```

2. Para instalar MCP - Chrome DevTools a nivel global en tu sistema, sigue estos pasos:

- Asegúrate de tener Node.js instalado en tu sistema.

- Abre una terminal y ejecuta el siguiente comando:
   ```bash
   npm install -g mcp-chrome-devtools
   ```

- Verifica la instalación ejecutando:
   ```bash
   mcp-chrome-devtools --version
   ```


## Uso básico

Una vez instalado, puedes comenzar a usar MCP - Chrome DevTools con los siguientes comandos básicos:
- `mcp-chrome-devtools open`: Abre las DevTools de Chrome.
- `mcp-chrome-devtools inspect <element>`: Inspecciona un elemento específico en la página.
- `mcp-chrome-devtools screenshot`: Captura una captura de pantalla de la página actual.
- `mcp-chrome-devtools execute <script>`: Ejecuta un script en el contexto de la página.
- `mcp-chrome-devtools help`: Muestra la ayuda y los comandos disponibles.