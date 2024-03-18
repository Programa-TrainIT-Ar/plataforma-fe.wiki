# Informacion Basica
El proyecto utiliza el siguiente stack: 

## React:
React es una biblioteca de JavaScript de código abierto utilizada para construir interfaces de usuario (UI) interactivas y componentes reutilizables. React utiliza un enfoque basado en componentes que permite a los desarrolladores dividir la interfaz de usuario en componentes independientes y reutilizables, lo que facilita la gestión y el mantenimiento del código.

## Next.js:
Next.js es un framework de React de código abierto utilizado para crear aplicaciones web modernas con React de manera eficiente. Next.js proporciona muchas características útiles para el desarrollo web, como el enrutamiento basado en páginas, la generación de páginas estáticas y dinámicas, la pre-renderización del lado del servidor (SSR) y la optimización del rendimiento. [Docs](https://nextjs.org/docs)

## TypeScript:
TypeScript es un superconjunto de JavaScript que agrega tipado estático opcional y otros features a JavaScript. Esto proporciona a los desarrolladores herramientas para escribir código más seguro, escalable y legible. TypeScript es especialmente útil en proyectos grandes donde la gestión de tipos y la detección temprana de errores son importantes.

## Características técnicas del proyecto
**Uso de TypeScript con React y Next.js**: TypeScript se integra perfectamente con React y Next.js. Los desarrolladores pueden aprovechar las ventajas del tipado estático para evitar errores comunes y mejorar la mantenibilidad del código.

**Definición de tipos**: TypeScript permite definir tipos de datos para variables, funciones y otros elementos del código, lo que proporciona claridad y documentación automática del código.

**Validación estática**: TypeScript realiza una validación estática del código durante la compilación, lo que ayuda a detectar y corregir errores antes de que el código se ejecute en el navegador.

**IntelliSense**: Los editores de código compatibles con TypeScript, como Visual Studio Code, proporcionan IntelliSense, que ofrece sugerencias de código, completado automático y navegación rápida a través del código, lo que mejora la productividad del desarrollador.

**Tipo de soporte para bibliotecas y frameworks**: TypeScript cuenta con una amplia comunidad y un sólido soporte para bibliotecas y frameworks, lo que facilita la integración con otras herramientas y bibliotecas utilizadas en el proyecto.
 Generación de archivos de definición de tipo (typings): TypeScript genera automáticamente archivos de definición de tipo (.d.ts) que proporcionan información sobre la forma de las API externas, lo que facilita la integración con bibliotecas JavaScript existentes.

# Como ejecutar el proyecto
Para ejecutar el proyecto es necesario tener [Node](https://nodejs.org/en) instalado, se recomienda utilizar NVM (Node version control) [windows](https://github.com/coreybutler/nvm-windows) o [MAC/Linux](https://github.com/nvm-sh/nvm).

Una vez instalado NPM es necesario instalar las dependencias del proyecto `npm i`. 

Para correr el proyecto es necesario ejecutar 2 comandos.
1. `npm run mockServer`: Este comando corre el servidor de mocks el cual se utilizara para trabajar en paralelo con el BE. A medida que el BE este disponible este comando no hara falta
2. `npm start`: Corre el servidor de nextjs en modo dev.

# Metodologia de trabajo
El programa esta organizado en Milestones, Issues y tasks. Milestones son entregables grandes que contiene multiple Issues las cuales a su vez contiene multiple tareas. 
Un vez por sprint se realizara un sprint planning en el cual discutiremos las tareas a trabajar en el sprint, aclarar dudas sobre las mismas, discutir detalles faltantes y asignarlas a las personas responsables. 
El responsable de cada tarea tiene la responsabilidad de crear una rama (branch) para la issue a trabajar. Esto se puede hacer utilizando git cli, github app o desde github directamente.

<img width="797" alt="Screenshot 2024-03-10 114317" src="https://github.com/Programa-TrainIT-Ar/plataforma-fe/assets/140674082/b9d60b7a-be29-4880-b524-3ad4cc952bd0">

## **NOTA IMPORTANTE - METODOLOGIA**
Es obligatorio (a menos que haya una razon justificada) agregar una vez a la semana un comentario en la issue asignada y explicar cual es el progreso de la misma. De esta manera se podra hacer seguimiento del avance y se otorgaran los certificados de participacion.


