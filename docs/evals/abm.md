Tu predicción y el resultado obtenido. Si no completaste los cinco intentos, indica cuántos hiciste.
Creo que va a hacer correctamente 5/5.
1: openapi hecho. routes hecho. tasks controller hecho. schema hecho. No me he fijado en el README.
2: openapi NO hecho. routes hecho. tasks controller hecho. schema hecho. No me he fijado en el README.
3: openapi NO hecho. routes hecho. tasks controller hecho. schema hecho. No me he fijado en el README.
4: openapi NO hecho. routes hecho. tasks controller hecho. schema hecho. README hecho.
5: openapi hecho. routes hecho. tasks controller hecho. schema hecho. README hecho.
Resultado final: 2/5.

Qué harías con ese resultado: eliminar la regla, reescribirla o convertirla en una comprobación automática. Explica por qué tomarías esa decisión.
Por código sólo podría hacer una comprobación parcial de ver si tal o qual archivo ha sido editado, así que la haría con un juez modelo binario, que aseguraría que la novedad insertada en openapi se corresponde al nuevo endpoint de manera "exacta", o lo más exacte posible; aunque pueda no ser determinista, me das más información que simplemente comprobar si se ha editado un archivo, y también es un criterio binario.

Algo que tu medición no está comprobando. Identifica al menos una limitación de los resultados.
No comprueba que la entrada de openapi corresponda realmente con el nuevo endpoint.