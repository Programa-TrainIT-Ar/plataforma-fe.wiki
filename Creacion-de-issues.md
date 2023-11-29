# Creacion de issues
El objetivo de esta wiki es transferir las forma correcta para la creacion de issue en el presente proyecto. 

## Por que crear un issue? 
Crear un issue en el repositorio de cada proyecto brinda la visilidad del contexto general de los requerimientos a nivel explicito e implicito, tambien el intercambio de opiniones entre los participantes y permite un trackeo de los cambios a nivel codigo realizados para cada requerimiento

## Como crear un issue?
Un issue debe tener ciertas caracteristica para considerarlo que cubre el alcance completo para que pueda ser tomado por un developer y lograr el objetivo sin mayores inconvenientes.

### Elementos basicos 
Debe considerar que los elementos mencionados a continuacion no es explicitamente necesario que siempre esten en el issue, aunque su uso podra ayudar a ganar velocidad y comprension a los participantes. 

|Elements| Details |
|---|---|
| Scope | Descripcion a grandes rasgos los requerimientos, objetivos y resultados a obtener |
| Details | Descripcion con mas contexto, donde se menciona **como** se debe hacer  |
| Explicits | Requerimientos EXPLICITOS que debe considerar el desarrollador para cumplir el objetivo  |
| Implicitos | Requerimientos IMPLICITOS que en ocasiones se asume que deben ser considerados, pero puede que el developer no los tenga prensente al momento de desarrollar la solucion  |
| Media | Es importante si puede apoyarse con elementos visuales, graficos u otros | 


### Ejemplo Real

```
# Creacion de seccion de login

## Scope 
Se requiere implementar una seccion de login para que los usuarios puedan 
registrarse y acceder al servicio de la platafor. 

### Details
### Explicitos
La seccion de login debe poseer la siguiente caracterisiticas 
- Debe estar sobre el path {url}/login
- Debe tener tener los campos de usuario, password, viewpassword
- Al ingresar se redireccionara al usuario a {url}/dashboard

### Implicitos
- Debe estar alineado con el diseño general 
- Debe tener control de errores 
  - Usuario no existe
    - Password incorrecto 
- Validar contrase la tabla {database}{users}
- Debe estar correctamente modulado el codigo

### Media 
**Maketacion**
{url}/img_demo.jpg

**Ubicacion de errores**
{url}/img_demo_errors.jpg

```
