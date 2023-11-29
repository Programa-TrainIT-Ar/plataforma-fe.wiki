# Trabajar Issues 
Es importante comprender que existen una seria de buenas practicas al momento de tomar un requerimientos y comenzar a trabajarlo a nivel codigo y particularmente para gestionarlo con el control de versiones como GIT. 
A continuacion detallamos el proceso que deberia de seguirse para un correcto trackeo de cambios y facilitar la comprension de que ocurrio a futuro. 

## Creacion de branch 
Al momento de tomar una tarea lo que debe realizarse es un brach para trabajar sobre esta feature. 
El nombre del branch debe tener como convencion las siguientes reglas 

### Nombre
- El branch debe estar 100% expresado en minuscula
- El caracter de espacio sera reemplazado por - (guion medio)
- El branch debe comenzar por el numero del issue correspondiente 
- El branch debe contener el titulo del issue 

**Example: {number}-{title}**
- 1-create-login-section 
- 2-create-dashboard
- 3-fix-footer-columns


### Create from MAIN
Los branch de caracterisiticas nuevas siempre deben partir desde el branch estable (master/main), esto se conoce como gitflow


```sh
// Ingresar al directorio root del proyecto
cd ${project}

// Confirmar que se encuentra sobre el branch MAIN (verde)
git branch

// Mover al banch MAIN
git switch master

// full update master
git pull origin master 

// Crear nuevo branch
git checkout -b 1-create-login-section 

// Confirmar que estas sobre el branch 1-create-login-section (verde)
git branch

```

## Convencion de commits 
Existe una convencion para realizar los commits, lo que en dinamica de proyectos con varios participantes facilita el seguimiento y revision de codigo a futuro en caso que ocurrir un inconveniente. 

Se recomienda usar la siguiente [ConventionalCommits-v1.0.0-beta.2](https://www.conventionalcommits.org/es/v1.0.0-beta.2/), esta convencion es la que se aplica en condiciones reales de trabajo.

**No es estrictamente necesario seguirla a pie de la letra** cada compañia puede tener sus variantes, pero en la mayoria d elos casos siguen estos patrones para luego relacionar los cambios con un issue particular y lograr acceder a todo los cambios de los participantes involucrados en esta feature. 

Basicamente al momento de realizar un commit debe tenerse presente 

#### Reglas 
- Deben estar siempre en minuscula
- Debe contener los elementos identificatorios como type, scope, issue, description
- Puede amplicarse el detalle en caso de requerir 


<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Scope</th>
    </tr>
  </thead>
  </thead>
  <tbody>
    <tr>
      <td>
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>feat</td>
      <td>Cuando se agrega una característica nueva</td>
    </tr>
    <tr>
      <td>fix</td>
      <td>Cuando se arregla una característica existente</td>
    </tr>
  </tbody>
</table>
      </td>
      <td>
<table>
  <thead>
    <tr>
      <th scope="col">Scope</th>
      <th scope="col">Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>(doc)</td>
      <td>Referencia a documentación</td>
    </tr>
    <tr>
      <td>(login)</td>
      <td>Referencia a la sección de login</td>
    </tr>
    <tr>
      <td>(dashboard)</td>
      <td>Referencia a la sección de dashboard</td>
    </tr>
    <tr>
      <td>(users)</td>
      <td>users</td>
    </tr>
  </tbody>
</table>
      </td>
    </tr>
  </tbody>
</table>

#### Estructura de commits
La estructura basica de un commit deberia de verse de la siguiente manera 

```
<type> (<scope>): #<number-issue> <description>
```

**Commit con simple**
```
feat (docs): #10 add readme
```

**Commit con detalles**
```
feat (login): #11 add login section

- Creation of login route
- Creation of login form
- Model creation
- Add javascript validations
- Add error handling

```


#### Ejemplo
Para este caso de un challenge, no se utilizo numero de issue, pero el resultado seria similar a este de forma visual. 
Pudieron aprovechar los filtros de commits en funcion el scope, description o issue en caso de requerir.

![image](https://github.com/Programa-TrainIT-Ar/plataforma/assets/12983255/ed4be487-7fed-42ae-9fcd-b16149f1dd9a)
















