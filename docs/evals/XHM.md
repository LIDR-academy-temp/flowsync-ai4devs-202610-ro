# Ejercicio FlowSync: mide una regla que creías cumplida

## Parte A: medir la regla del README de la capability

He seguido los pasos del ejercicio, ejecutando el prompt solicitado 5 veces en un entorno cada vez nuevo.

El objetivo era:

- Comprobar que se ha actualizado el fichero `route.ts` con el nuevo endpoint solicitado en el prompt.

- Comprobar que se ha actualizado el fichero `README.md` dntro de `docs/capabilities/tasks`

## Parte B: las tres líneas

1. **Tu predicción y el resultado obtenido**. Si no completaste los cinco intentos, indica cuántos hiciste.

    He realizado los 5 intentos. En cada intento he comprobado que partía del entorno inicial tal como se requeria en el enunciado.

    Predicción: 5 / Resultado obtenido: 5

2. **Qué harías con ese resultado**: eliminar la regla, reescribirla o convertirla en una comprobación automática. **Explica por qué tomarías esa decisión**.

    La convertiría en una comprobación automática. Ya que es una regla clara, definida, que no da lugar a ambiguedades y que por lo tanto, se puede verificar mediante código. De este modo nos aseguramos que siempre se ejecutará, se validará y no lo dejamos en manos del modelo, que no garantiza que la ejecute siempre, ya que puede depender de muchos factores, como el contexto y que no obliga a cumplirla.

3. **Algo que tu medición no está comprobando**. Identifica al menos una limitación de los resultados.

    Sólo se han realizado validaciones de la especificación del readme de la capability y del ficheros de rutas, no hemos comprobado otros casos, como cambios de validadores, transformers o controladores. Son demasiados casos para una validación manual.

    Los resultados dieron un 100% de acierto, pero no tengo la certeza de que la regla se esté cumpliendo siempre. Una muestra de 5 validaciones, es un caso puntual y no la norma. no puedo saber si hubiese fallado en la 6, en la 7.. tal vez una ejecución automatizada de este mismo proceso con *n* interaciones y que compruebe de forma automatizada los 2 casos, nos hubiese podido dar un ratio de error más acertado y descartar dudas.
