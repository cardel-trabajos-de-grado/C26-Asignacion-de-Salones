# Asignacion-de-Salones

Modelos de restricciones para armar horarios y asignar salones de clase, con una interfaz web para subir los datos y pedir la asignación.

| | |
|---|---|
| Trabajo de grado | Herramienta para la asignación de salones en la Universidad del Valle sede Tuluá |
| Autor | Jhojan Alexander Velasquez Erazo |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2022 |
| Repositorios del trabajo | [C26-Asignacion-de-Salones](https://github.com/cardel-trabajos-de-grado/C26-Asignacion-de-Salones) (primeros modelos e interfaz web), [C26-BackEndAsignacionSalones](https://github.com/cardel-trabajos-de-grado/C26-BackEndAsignacionSalones) (servidor y modelos posteriores) |
| Repositorio original | [JAlexanderVelasquez/Asignacion-de-Salones](https://github.com/JAlexanderVelasquez/Asignacion-de-Salones) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C26-salones-web/ |

## De qué trata

Cada semestre la sede programa entre 300 y 350 asignaturas. Según la encuesta del trabajo, asignarles horario y salón a mano tomaba entre tres y cuatro días. La dificultad mayor era la disponibilidad de los docentes.

El objetivo fue desarrollar una herramienta computacional que hiciera la asignación de salones. El autor encuestó a tres coordinadores y al secretario académico para identificar los factores. Luego planteó el problema con restricciones en MiniZinc y lo dividió en dos modelos, uno de horarios y otro de salones, que desarrolló con pruebas previas (TDD).

Aquí están los modelos iniciales, de agosto de 2020, y la interfaz. El cálculo completo, desde los archivos de entrada hasta la asignación, está en el servidor.

## Cómo funciona

El problema se divide en dos modelos que se resuelven en orden.

**Horarios** (`ModeloHorarios/`). La semana tiene 96 franjas: seis días de 16 horas. El modelo decide en cuáles se dicta cada asignatura con estas restricciones:

- cada asignatura recibe las horas que indica su intensidad, en bloques de horas seguidas;
- las asignaturas diurnas y las nocturnas quedan en su jornada;
- el docente está disponible y no dicta dos clases a la vez.

`HorarioSimple.mzn` agrega que dos asignaturas del mismo programa y semestre no se crucen. Además, minimiza las clases del mediodía y de la primera hora de la mañana.

**Salones** (`ModeloSalones/SalonesGC.mzn`). Con el horario resuelto, ubica cada clase en un salón con capacidad suficiente y con el recurso que necesita. El objetivo es dejar libre la mayor cantidad de salones.

**Interfaz** (`asignacion-salones/`). En la rama principal permite registrarse, iniciar sesión y actualizar el perfil con Firebase Authentication.

## Ramas

La interfaz más completa está en [develop](https://github.com/cardel-trabajos-de-grado/C26-Asignacion-de-Salones/tree/develop), con cambios hasta octubre de 2021. La rama principal se quedó en mayo de ese año. `develop` agrega:

- una página para subir los dos CSV, que los guarda en Firebase Storage y los envía al servidor;
- una página de administración que edita, habilita e inhabilita usuarios, con datos en Firestore;
- la página de ayuda, con un ejemplo descargable de cada CSV;
- la carpeta `Scripts/`, que genera CSV de prueba, los convierte al formato de MiniZinc y arma la tabla de resultados.

## Tecnologías

MiniZinc para los modelos. La interfaz usa React 17, React Router 5, Bootstrap 5 y Firebase 8.

## Estructura del repositorio

```
ModeloHorarios/       modelos de horarios (.mzn), datos (.dzn) y proyecto del IDE (.mzp)
ModeloSalones/        modelo de salones y proyecto del IDE
asignacion-salones/   interfaz web creada con Create React App
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

Para los modelos, abrir los archivos `.mzp` con el IDE de MiniZinc y escoger un archivo de datos. Para la interfaz conviene pasar a la rama `develop`. Se necesita un proyecto de Firebase, cuya configuración va en formato JSON en la variable `REACT_APP_FIREBASE_CONFIG` de un archivo `.env`:

```bash
git switch develop
cd asignacion-salones
yarn install
yarn start
```

## Resultados

Las cifras son del documento del trabajo, en su versión de junio de 2022 (capítulo 6). El encargado de la asignación usó la herramienta y respondió una encuesta, con calificaciones de 1 a 5:

| Aspecto | Calificación |
|---|---|
| Manejo sencillo | 4 |
| Uso sin más información que la de la aplicación | 4 |
| Tiempo de espera | 4 |
| Utilidad de la asignación obtenida | 4 |
| Disminución del tiempo de trabajo | 4 |
| Facilita la asignación de horarios y salones | 3 |

Respondió que volvería a usarla y señaló problemas de legibilidad con los colores de la pantalla. Las cifras vienen de una sola persona. En una evaluación heurística aparte, los ocho criterios graficados obtuvieron 5 de 5; el documento no dice cuántos evaluadores participaron. La comparación de solucionadores está en el README del servidor.

## Limitaciones

- En la rama principal la interfaz no llama al servidor, y la página de ayuda solo tiene el título.
- En `develop` la dirección del servidor está escrita en `CargarArchivos.jsx`. La página envía los archivos, pero no muestra la respuesta; el resultado llega por correo.
- El repositorio no trae las pruebas de los modelos que describe el documento.

## Licencia

El repositorio no declara licencia.
