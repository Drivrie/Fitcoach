# Changelog — FitCoach IA

Historial de cambios versión a versión, **de la más reciente a la más antigua**. Cada entrada explica
qué se cambió, por qué y cómo se comprobó; muchas incluyen un apartado «Pendiente en el iPhone» con lo
que no se pudo verificar fuera del dispositivo.

Hasta la v94 este historial vivía dentro de `README.md`; se trasladó aquí sin cambios en el texto.
No tienen entrada propia v1-v5, v8, v10, v12-v14, v20 y v33: sus cambios no se documentaron por
separado.

## v111 · Todo lo que se pide a Claude, con un toque; tiempos con segundos

**Por qué.** Solo la semana se generaba con un botón: revisar la semana, modificar o generar una sesión, la revisión de antes
de entrenar y las correcciones seguían con copiar y pegar. La vista previa avisaba de una silla que el plan decía
no usar («sin necesitar silla»). Y las duraciones se redondeaban al minuto.

- **Un toque en todas.** La app envía la petición a Atalaya, se puede cerrar, Atalaya avisa y en Hoy y Plan aparece «Revisar
  y aplicar». Nada se aplica solo. Copiar y pegar queda en «Hacerlo a mano», y es la única vía si Atalaya no lo admite.
- `S.peticionIA` (aditivo): la petición en curso, con sus opciones, y la respuesta. Va aparte de la semana. La respuesta solo
  se acepta si su `id` coincide; caduca si el entreno ya está hecho o ha pasado.
- Las correcciones reenvían la petición original con la respuesta anterior y sus fallos.
- **Mobiliario.** Una mención negada ya no avisa; «sin levantarte de la silla» o «no apoyes los pies en el banco» sí.
- **Segundos.** El entreno del reloj (`entrenos[].seg`), la sesión guiada y lo importado guardan «37:35». Si el Atajo no manda
  los segundos, el registro lo dice. El ritmo ya no puede dar «5:60».

**Comprobado.** 1060 OK en las cinco zonas; contra la v110 falla solo en lo nuevo. Recorrido completo de las cuatro peticiones
contra el servidor de Atalaya, con la respuesta de Claude simulada, en dos tamaños y tres tamaños de letra.

**Pendiente en el iPhone**
- Una petición real de cada tipo, con la app cerrada, y que el aviso de Atalaya llegue.
- Que el Atajo de entrenos mande los segundos tras cambiar el formato de fecha.

## v110 · Medias y tendencias de referencia con los datos del reloj

**Por qué.** El Atajo manda lo necesario, pero la app lo aprovechaba mal: los pasos y la energía del domingo llegan el lunes
y su semana ya no se recalculaba; el historial admitía 24 registros y cada semana borraba el más antiguo; Claude no recibía
la comparación con la línea de base; y un solo día contaba como media semanal en las tendencias.

- `S.relojSem` (aditivo): medias semanales del reloj por lunes, con los días medidos. Dos años. Se rehacen todas las semanas
  que aún tienen sus días guardados (90 días).
- `S.healthLog` queda para lo apuntado a mano y pasa de 24 a 104 registros. Los puntos del reloj de la v101 a la v109 pasan a
  `relojSem`; lo escrito a mano en ellos se conserva.
- Una semana con menos de 3 días medidos se enseña, pero no entra en flechas, gráficas ni en la trayectoria del mensaje.
  Mientras la semana en curso no llega a 3 días, el valor vigente es el de la última que sí los tiene.
- El mensaje a Claude lleva «MI REFERENCIA PERSONAL»: últimos 7 días frente a los 28 anteriores, con los días medidos.
- Un dato antiguo del reloj no pisa uno escrito a mano más nuevo.
- Los 3 días y los 7 de base son convenciones de la app, no cifras de un estudio.

**Comprobado.** 1014 OK en las cinco zonas; contra la v109 falla solo en lo nuevo.

**Pendiente en el iPhone**
- Un lunes o martes, Marcadores de estado debe enseñar la semana anterior completa: «media de 7 días (sem. …)».

## v109 · Los marcadores dicen de dónde salen

**Por qué.** «Apple Health» seguía mostrando la última importación a mano (20/12) y pidiendo medias mensuales, aunque el
Atajo ya mandaba los datos. Además se comparaban las medias **mensuales** de antes con las **semanales** del reloj:
14.433 pasos frente a unos 7.000 parecían una caída, en las flechas, en las gráficas y en el mensaje a Claude.

- Cada marcador lleva su origen (⌚ reloj, con los días que promedia; ✏️ a mano, con su fecha), también en el mensaje.
- Las medias del mes y las de la semana van en series separadas; las flechas solo comparan datos del mismo tipo.
- Con el Atajo activo no se pide importar nada; la vía manual queda plegada y vuelve sola si pasan 7 días sin datos.
- `S.health.org` (aditivo): qué marcadores puso el reloj.

**Comprobado.** 1003 OK en las cinco zonas; contra la v108 falla solo en lo nuevo.

**Pendiente en el iPhone**
- Más → Ajustes: «Marcadores de estado» con ⌚ en los del reloj.

## v108 · Los km de la cinta y «Traer del reloj»

**Por qué.** En cinta el reloj estima la distancia por la zancada: 8,51 y 8,09 km frente a 7,21 y 6,63 apuntados por el
usuario desde la cinta (15 y 17/12). Y al acabar la fuerza en el reproductor no quedaba claro si copiar los datos a mano.

- Al registrar una carrera en cinta llegan tiempo, kcal y pulso; los km quedan vacíos, con la estimación a la vista, y
  se pregunta antes de guardar sin ellos. Al aire libre se usan los del reloj.
- El registro abierto tiene «⌚ Traer del reloj»: sincroniza al momento y rellena, sin borrar notas ni sensaciones.

**Comprobado.** 989 OK en las cinco zonas; contra la v107 falla solo en lo nuevo.

**Pendiente en el iPhone**
- Terminar una sesión, ejecutar el Atajo, volver a la app y tocar «Traer del reloj».

## v107 · El % de grasa a mano no se pierde

**Por qué.** La báscula del usuario no está conectada a Salud. Si apuntaba la grasa el mismo día que llegaba algo del
reloj, la siguiente sincronización rehacía el punto de la semana y la borraba de la evolución (el último valor se conservaba).

- Lo apuntado a mano se queda, con su fecha, y sigue habiendo un solo punto del reloj por semana.
- Peso, grasa y cintura se apuntan juntos en Nutrición.
- Ajustes → Atalaya separa lo que falta en el Atajo de lo que va a mano.

**Corrección sobre la v106.** «Agrupar por: día» no evita contar dos veces: suma iPhone y reloj (entre 1,3 y 1,9 veces
el total de Salud, comparado en el iPhone). El Atajo debe filtrar además por origen, solo el Apple Watch.

**Comprobado.** 979 OK en las cinco zonas.

**Pendiente en el iPhone**
- Apuntar las tres medidas y sincronizar.

## v106 · Los datos de Salud llegan solos

**Por qué.** Cada semana se apuntaban a mano en «Apple Health» las medias de Salud. Con Atalaya ya llegaban casi todas;
faltaban pasos y energía activa.

- El Atajo diario puede mandar pasos y energía activa de los últimos 7 días, agrupados por día. Solo cuentan los días
  completos. Van en el mensaje a Claude y su media semanal sustituye a la que se escribía a mano.
- Ajustes → Atalaya dice qué datos llegan solos y cuáles faltan. La cintura se sigue midiendo a mano.
- La importación y el formulario manual siguen como alternativa.

**Comprobado.** 974 OK en las cinco zonas.

**Pendiente en el iPhone**
- Que «Agrupar por: día» sume iPhone y reloj sin contar dos veces: comparar un día con la app Salud.

## v105 · Guiar mejor, auditar cada bloque y entrenos del reloj

**Por qué.** La auditoría de la v100 decía que la app planifica bien pero vigila y audita poco: 40 de 84 técnicas
marcadas «dudosa» sin saber por qué, molestias sin seguimiento, bloques que acababan sin balance y carreras copiadas
a mano (de ahí los 40,01 km).

- **Entrenos del reloj.** Atalaya recibe los entrenos de un segundo Atajo y Hoy ofrece registrarlos: rellena duración,
  distancia, kcal y pulso, y el usuario guarda. No se registra nada solo. Lo ya apuntado a mano ese día y del mismo tipo
  no se ofrece. En la sesión de fuerza, tiempo, kcal y pulso también salen del reloj.
- **Técnica dudosa.** Pregunta qué ha fallado, da una consigna, la recuerda la próxima vez y se lo cuenta a Claude.
- **Series de aproximación** calculadas (50 % × 8 y 75 % × 4) con las mancuernas disponibles, solo en el primer
  ejercicio pesado de cada mitad del cuerpo. Claude deja de escribirlas en el calentamiento.
- **Molestias del 0 al 10.** Tras una articular, Hoy pregunta cada día. Con dos respuestas seguidas a 0 se da por pasada
  y los ejercicios vuelven; con 7 o más, o si sube 3, propone revisar la semana y consultar a un profesional.
- **Informe del bloque** en Progreso: qué funciona, qué no y qué cambiaría. Va en el mensaje, y al empezar bloque Claude
  añade su balance (`mesociclo.balance_bloque`).
- **Pruebas repetibles**: máximas repeticiones de un ejercicio, y 20 min a la misma velocidad comparando el pulso.
- **Hoy** abre siempre por hoy; los avisos van plegados debajo del día. **Perfil** plegado, con un resumen en cada tarjeta.

Los umbrales (50/75 %, 0-10, 2,5 %, 30 %…) y el protocolo de la carrera son convenciones de práctica, no límites validados.

**Comprobado.** 968 OK en las cinco zonas; seis combinaciones de pantalla y letra sin errores ni desbordamiento;
recorrido Atajo → Atalaya → FitCoach con datos simulados.

**Pendiente en el iPhone**
- El segundo Atajo (app Actions) y el sueño: nombres de las acciones, formato de fechas y permisos.
- Registrar una carrera en cinta del reloj desde Hoy.
- El reproductor con las series de aproximación y las opciones de técnica.

## v104 · Saber si el Atajo del reloj se ejecuta, y la barra de Más fija

- Ajustes → Atalaya dice cuándo llegó el último envío del reloj («Recibido el 25/12, 23:00»). Necesita Atalaya con
  `healthAt`; con una versión anterior no se muestra.
- Si pasan 3 días sin datos, sale un aviso en Hoy.
- En Más, la barra inferior se movía al tirar de la página: era la única pantalla más corta que el móvil y iOS
  la arrastraba entera. Ahora la página siempre llena la pantalla.

**Comprobado.** 923 OK en las cinco zonas.

**Pendiente en el iPhone**
- Que la barra de Más ya no se mueva (el rebote de iOS no se puede reproducir en el ordenador).
- Que el Atajo de las 23:00 funcione con el móvil bloqueado.

## v103 · «Sincronizar ahora» responde

**Por qué.** En el iPhone el botón parecía no funcionar. Sincronizaba, pero no cambiaba nada a la vista.

- Al tocarlo pone «Sincronizando…» y después «✓ Sincronizado a las…» o el motivo del fallo. «Comprobar» también contesta.
- La tarjeta enseña los valores del último día del reloj, no solo la fecha.
- Una petición colgada se corta a los 20 s; antes podía dejar el botón sin respuesta hasta reabrir la app.

**Comprobado.** 917 OK en las cinco zonas.

**Pendiente en el iPhone**
- Tocar el botón y ver la confirmación.

## v102 · Un solo botón para generar la semana

**Por qué.** Con la v101 aún había que copiar una frase, abrir Claude y pegarla.

- En Plan, «✨ Generar mi semana» envía la semana elegida, los cambios por día y las instrucciones a Atalaya, que
  arranca la tarea programada de Claude del usuario. Usa su suscripción, no la API de pago; la app no llama a
  ningún dominio de Anthropic.
- Una tarjeta avisa de que Claude está en ello, con enlace para verlo. Al llegar el plan: «Revisar y aplicar».
- Al aplicarlo, Atalaya recibe sola la semana nueva (ahora se envían la semana en curso y la siguiente).
- Si Claude no arranca (límite de uso, token, pausa) se dice el motivo, y si pasan 15 min también. Copiar y pegar
  sigue debajo. Sin la tarea configurada, el botón hace lo mismo que en la v101.

**Comprobado.** 911 OK en las cinco zonas; contra la v101 falla solo en lo nuevo.

**Pendiente en el iPhone**
- El arranque real de la tarea de Claude y cuánto tarda en dejar el plan.

## v101 · Vigilar y conectar: ¿voy bien?, avisos con acción, Atalaya y Apple Watch

**Por qué.** La auditoría de la v100 vio que la app detectaba problemas pero los dejaba dentro de textos largos,
que parte de los datos con los que vigila no servían y que pedir la semana seguía siendo copiar y pegar.

**Vigilar**
- Progreso empieza por «¿Voy bien?»: constancia, fuerza, cintura, peso, cardio, recuperación y molestias, con
  color y texto. Son reglas de la app, no un diagnóstico. Sin datos suficientes sale gris.
- Hoy muestra «Requiere tu atención»: hasta tres avisos (uno a la vista), cada uno con su botón y «Ahora no»
  (7 días). Se cierran al resolver la causa.
- Un ritmo imposible se pregunta al guardar, y los ya guardados se corrigen en historial y agenda a la vez.

**Conectar** (opcional, Más → Ajustes → Atalaya)
- «Pedir la semana a Claude» deja el mensaje en el servidor Atalaya del usuario; Claude lo lee con su conector y
  deja el plan; la app lo recoge y ofrece «Revisar y aplicar». Copiar y pegar sigue funcionando.
- Recibe HRV, pulso en reposo y sueño del Apple Watch por un Atajo. Entran en el panel y en el mensaje.
- La clave no viaja en las copias. Sin conectar no sale ninguna petición. No se llama a ninguna API de IA.

**Más sencilla**
- Cinco pestañas: Hoy, Plan, Progreso, Nutrición y Más. La planificación pasa de Progreso a Plan.
- El detalle de Progreso va plegado, el análisis largo se resume, «Completado» es verde y no rojo, y los
  botones miden al menos 44 px.

**Comprobado.** Arnés: 902 OK en las cinco zonas; contra la v100 falla solo en lo cambiado. Con navegador, las
dos aplicaciones reales hablando entre ellas: Atajo simulado, petición íntegra, plan guardado, revisado y aplicado.
Sin desbordes a 375 y 390 px con letra al 100, 130 y 145 %.

**Pendiente en el iPhone**
- El Atajo de Salud: nombres exactos de las acciones, unidades y si la automatización corre sola.
- Que «Copiar la frase y abrir Claude» abra la app de Claude con la frase copiada.
- Que la app instalada recoja el plan al volver a ella.

## v100: el entrenador propone las metas

### De dónde sale
Petición del usuario tras la v99: no es entrenador y no sabe qué cifras ni fechas son razonables. Que
las proponga Claude con los datos que ya le llegan: perfil, historial de peso y cintura, % de grasa y
otros marcadores importados de Apple Salud, y fuerza estimada.

### Qué cambia
- **Sin metas**, el mensaje semanal pide a Claude que proponga en `metas_propuestas` una meta de
  composición (peso, cintura o % de grasa) y una de rendimiento medible con el material, con fecha y
  con la explicación del cálculo y de la incertidumbre. Se le pide no presentar como evidencia cifras
  sin una fuente real.
- **Vista previa:** las metas propuestas salen con la casilla «Aceptar estas metas al aplicar»
  (marcada si no tienes metas; desmarcada si son tuyas).
- **Perfil:** la propuesta queda guardada (`S.metasPropuestas`) con «Aceptar» y «Descartar», y se
  indica el origen de las metas vigentes.
- **Tus metas mandan:** si cambias una cifra, la meta pasa a ser tuya (`origen:'usuario'`). Claude ya
  no la sustituye; solo propone otra si no la ve realista, y nunca se aplica sin aceptarla.
- **Metas del entrenador:** cada semana el mensaje le recuerda que las propuso él y le pide un ajuste
  si se desvían.
- Nueva meta de **% de grasa**, con el valor actual de Apple Salud en el mensaje.
- Las cifras propuestas se sanean (peso 30-250 kg, cintura 40-200 cm, grasa 3-60 %, fecha entre
  mañana y dos años) y hay aviso si no son válidas.
- El texto sobre las preguntas del entrenador ya dice que se contestan con un toque (v99).

### Qué no hace
- No añade citas nuevas sobre ritmos de pérdida de grasa o ganancia de músculo: no se han verificado.
  Las cifras de Claude son estimaciones y así se presentan.

### Validación
- **851 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v100.js`), sin la copia
  real (834 de la v99 + 17 nuevas, sección 40). Con la copia real, 877.
- Contra la v99: falla en la versión y en las comprobaciones de metas nuevas.
- Playwright a 375×812 y 390×844, letra al 100/130/145 %: Perfil con la propuesta y vista previa con
  la casilla, sin desbordes ni errores; regresión de la v95 sin cambios.

### Pendiente en el iPhone
- Generar la próxima semana sin metas y comprobar que llegan propuestas, que se aceptan en la vista
  previa y que aparecen en Perfil.

## v99: el entrenador pregunta y tú contestas con un toque

### De dónde sale
Revisión de la app como entrenador profesional tras la v98, y de las instrucciones del proyecto de
claude.ai del usuario. Esas instrucciones llevaban un perfil escrito a mano (peso, material
«mancuernas, bandas, barra de dominadas» y «carreras martes/jueves, paseos sábado/domingo») que ya no
coincidía con la app. Es una causa probable más de la carrera en días de descanso de la v98: el
proyecto la pedía (inferencia; no hay forma de comprobar qué pesó más en la respuesta).

### Qué cambia
- **Fuente de verdad:** el mensaje semanal empieza diciendo que sus datos son los de hoy y mandan sobre
  las instrucciones del proyecto, la memoria de Claude y las semanas anteriores.
- **Instrucciones recomendadas para el proyecto** (Puente → «⚙︎ Mi proyecto de Claude»): texto sin
  datos personales que remite al mensaje de la app. El usuario lo pega en su proyecto y añade debajo
  sus instrucciones propias.
- **Copiar y abrir mi proyecto:** se guarda el enlace del proyecto (solo `https://claude.ai/…`) y un
  botón copia el mensaje y lo abre en el mismo toque. Lanzar la generación sin pegar no es posible:
  claude.ai no ofrece una forma oficial de abrir un chat con un mensaje desde otra app, y la API está
  prohibida (regla del proyecto).
- **Respuestas de un toque:** en Planificar la semana salen las preguntas del último plan con «Sí»,
  «No» y «Ahora no», y un detalle opcional. Van al mensaje, pregunta a pregunta, en
  `S.coachPreguntas.respuestas`. Lo no contestado se manda como «sin respuesta» y no se da por hecho.
- **Material que podría conseguir** (Perfil): chips con el material que no tienes y una nota. Va al
  mensaje con la orden de no usarlo y de sugerirlo solo si mejora claramente los resultados.
- **Metas con cifra y fecha** (Perfil → Objetivo): peso, cintura y otra meta libre. El mensaje las
  manda con el valor actual y las semanas que quedan, y pide en el análisis si vas al ritmo y qué
  ajusta, o una cifra alternativa si no es realista.

### Qué no hace
- No genera la semana sin copiar y pegar (ver arriba). La alternativa estudiada, una tarea programada
  de Claude Code que lea y escriba los datos en un repositorio privado, queda pendiente de decisión del
  usuario: necesita su repositorio, un token y gasta uso de su suscripción.
- No revisa con Claude cada sesión: de una sesión a la siguiente ajusta el motor de progresión.

### Validación
- **834 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v99.js`), sin la copia
  real (815 de la v98 + 19 nuevas, sección 39). Con la copia real, 860.
- Contra la v98: falla en la versión y en las comprobaciones nuevas.
- Playwright a 375×812 y 390×844, letra al 100/130/145 %: Perfil, Planificar la semana con preguntas
  y el puente con el proyecto, sin desbordes ni errores; regresión de la v95 sin cambios.

### Pendiente en el iPhone
- Guardar el enlace del proyecto y comprobar que «Copiar y abrir mi proyecto» abre la app de Claude
  (o Safari) en el proyecto y que el mensaje se pega.
- Pegar las instrucciones recomendadas en el proyecto.
- Contestar las preguntas con un toque y escribir un detalle con el teclado abierto.

## v98: el entrenador no da por hecho material ni cardio

### De dónde sale
Auditoría de la generación del 21/12/2026 con la copia de datos del usuario. Perfil de esa semana:
solo kettlebell de 8 kg y peso corporal, fuerza lunes a jueves, sin días de cardio, y una nota que lo
repetía. El plan de Claude:
- usaba una **silla** en casi todos los días (subida a silla, puente con talón en silla, remo apoyado,
  flexiones con pies elevados) y un **sofá** en otro, y el resumen decía «tienes … y una silla»;
- llamaba «con mancuerna» a ejercicios hechos con la kettlebell, para no cambiar el nombre;
- pautaba **carrera el viernes, el sábado y el domingo**, que eran días de descanso;
- además, el mismo plan se aplicó a dos semanas (21/12 y 28/12): la del 28 dice «Es Nochebuena» el día 31.

### Por qué pasaba (causas en el mensaje, no en Claude)
- El mensaje nunca decía que el mobiliario cuenta como material, y el historial tenía ejercicios con
  silla y sofá de semanas anteriores.
- La regla de cardio decía «para los días libres **y el fin de semana**», y el plan de carrera se
  mandaba siempre. Los días de descanso no se listaban.
- La regla de nombres estables («el mismo nombre letra por letra») empujaba a conservar «mancuerna».
- La pista de remo citaba «mancuernas/kettlebell/bandas» aunque no hubiera mancuernas.
- Nada comprobaba para qué semana se había hecho el plan pegado.

### Qué cambia
- **Material «Silla, banco o escalón»** en Perfil (y en los cambios de un día). Sin marcarlo, el mensaje
  prohíbe dar por hecho silla, sofá, banco, cama, mesa, escalón u otro objeto, y el motor sin conexión
  no propone ejercicios que lo necesitan (sentadilla búlgara, hip thrust, subida al cajón, flexiones
  declinadas, fondos en banco, sentadilla a caja).
- **Material estricto y nombres verdaderos**: solo el material marcado; si un ejercicio cambia de
  material, cambia el nombre. Si otro material ayudaría al objetivo, Claude **lo pregunta**.
- **Días de descanso explícitos**: el mensaje los lista («no me pongas nada, ni fuerza ni cardio»). El
  cardio solo va a los días de cardio; sin ellos no se manda el plan de carrera y cualquier cardio sale
  como «Opcional:».
- **Material ligero** (sin mancuernas, barra ni gimnasio y kettlebell de 16 kg o menos): regla para
  sacar estímulo de poca carga (variantes más difíciles, rangos hasta 25/30, RIR 0-2) con la cita
  verificada de Schoenfeld et al. 2017 (J Strength Cond Res 31(12):3508-3523, DOI
  10.1519/JSC.0000000000002200). El tope de repeticiones de la progresión sube a 25/30 solo en
  ejercicios sin mancuernas, barra ni máquinas.
- **Preguntas y sugerencias**: el JSON trae `preguntas` y `sugerencias`. Se ven en la vista previa y en
  el resumen de la semana, se guardan en `S.coachPreguntas` y la semana siguiente Claude las recibe
  («si no las contesté, no des por hecho que sí»). Se contestan en las instrucciones de la semana.
- **`semana_lunes`**: el JSON dice para qué semana es. Si no coincide con la elegida, aviso antes de
  aplicar.
- **Avisos nuevos al revisar el plan**: mobiliario sin marcar (también en calentamiento y vuelta a la
  calma), nombre con mancuerna o banda que no tienes, y cardio pautado sin días de cardio.
- Sin conexión, en el resumen el cardio se rotula «opcional» si la semana no tiene días de cardio.

### Qué no resuelve
- Claude puede seguir equivocándose; ahora la app lo avisa antes de aplicar, pero aplicar con avisos
  sigue siendo posible.
- La semana del 28/12 ya aplicada sigue siendo la copia de la del 21: hay que regenerarla.
- El aviso de carga «ambigua» con kettlebell (anterior a esta versión) sigue saliendo si el peso no
  dice «una kettlebell».

### Validación
- **815 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v98.js`), sin la copia
  real (789 de la v97 + 26 nuevas, sección 38). Con la copia real, 841 en verde.
- Contra la v97: falla en la versión, la caché y las comprobaciones nuevas.
- El plan real del 21/12, pasado por la validación nueva: avisa de cada silla y sofá, de los nombres
  con mancuerna y del calentamiento con silla.
- Playwright a 375×812 y 390×844, letra al 100/130/145 %: vista previa con preguntas y avisos, y el
  material nuevo en Perfil, sin desbordes ni errores.

### Pendiente en el iPhone
- Marcar o no «Silla, banco o escalón» en Perfil y generar una semana: comprobar que no aparecen
  muebles sin marcarlo.
- Ver las preguntas del entrenador en la vista previa y en el resumen de la semana.

## v97: la duración dice cómo se ha entendido

### De dónde sale
Pregunta del usuario tras la v96: desde la v95 la duración abre el teclado numérico, que no tiene
«:», y no estaba claro cómo se lee «40,30». Se lee como 40:30, pero la coma **no es decimal**: «40,3»
se guardaba en silencio como 40 min 3 s y «40,5» como 40 min 5 s.

### Qué cambia
- Debajo de la duración aparece, mientras se escribe, cómo se ha entendido: «= 40 min 30 s»,
  «= 1 h 5 min 30 s».
- Si los segundos llevan una sola cifra, se avisa en ámbar: «= 40 min 3 s · ¿querías 40 min 30 s?
  Escribe 40,30».
- Si no se entiende, lo dice antes de guardar.
- La etiqueta y el ejemplo del campo usan la coma («min o min,seg», «40 ó 40,30»).
- De paso: con letra al 130 % y 145 % el chip «Muñeca/codo» no se partía y ensanchaba el panel de
  registro 25 px (ya pasaba en la v96). Ahora puede partirse tras la barra.

La forma de guardar no cambia: misma función `normDuracion` de la v95.

### Validación
- **789 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v97.js`), sin la copia
  real (778 de la v96 + 11 nuevas, sección 37).
- Contra la v96: 3 fallos (versión, caché y la función nueva; las demás de la sección dependen de
  ella).
- Playwright a 375×812 y 390×844, letra al 100/130/145 %: el aviso cabe en su columna, sin
  desbordes laterales (antes 21-25 px con letra grande) y sin errores; regresión de la v95 sin cambios.

### Pendiente en el iPhone
- Escribir «40,3» y «40,30» en la duración y comprobar el texto de debajo.

## v96: el cuadro de notas ya no se esconde bajo el teclado mientras se escribe

### De dónde sale
Prueba de la v95 en el iPhone, con capturas: al registrar la sesión, el cuadro de notas se podía
ver desplazando el panel a mano, pero **en cuanto se escribía el panel se iba solo hacia abajo** (se
volvía a ver el resumen de las series) y el cuadro quedaba bajo el teclado; al dejar de escribir se
podía volver a desplazar.

### La causa (la introdujo la propia v95)
La v95 recolocaba el campo en cada tecla y medía la parte visible desde `visualViewport.offsetTop`,
suponiendo que `getBoundingClientRect` va referido a la ventana de diseño. En el iPhone, con el
teclado abierto y la ventana visible desplazada, no es así: el cálculo daba el campo por «encima»
de lo visible y desplazaba el panel hacia arriba en cada pulsación. Reproducido en Chromium con una
ventana visible desplazada 330 px y el panel pintado donde se ve (como en iOS): con la v95 publicada
el cuadro quedaba tapado al tocarlo y tras escribir; con la v96, visible en los dos casos.

### Qué cambia
- El campo se mide **respecto a su panel** (resta de dos rectángulos, que no depende de a qué
  ventana vayan referidos). El panel ya ocupa justo la ventana visible (`--vvt`/`--vvh` y modo
  teclado), así que su alto es lo que se ve. Se descuenta la cabecera fija.
- Si el campo ya se ve, no se toca nada; si es más alto que lo visible, se enseña su final (donde
  se escribe).
- En las pantallas sin panel se vuelve al criterio de la v94 y en un panel que no se desplaza no se
  hace nada.

### Validación
- **778 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v96.js`), sin la copia
  real (777 de la v95 + 1; se cambia la comprobación que exigía medir desde `offsetTop`).
- Contra la v95: 4 fallos (versión, caché y las dos del recolocado).
- Playwright: la reproducción de arriba (letra al 100% y 145%) y la regresión de la v95 (375×812 y
  390×844, letra al 100/130/145 %, seis pestañas, hoja de revisión) sin errores ni desbordes.
- `node --check` correcto, 0 llamadas a `api.anthropic.com`.

### Pendiente en el iPhone
- Registrar una sesión: tocar las notas **sin desplazar antes** y escribir varias líneas seguidas; el
  cuadro debe seguir a la vista todo el rato.
- Lo mismo en la nota de «Revisar lo que queda de semana» y en los campos del reproductor.

## v95: revisar lo que queda de semana, y escribir al registrar sin pelearse con el teclado

### De dónde sale
Petición del usuario: poder pedir una revisión de las sesiones pendientes de la semana en curso por
algo sobrevenido (molestias tras una sesión, falta de material, menos tiempo u otro motivo, con texto
libre para Claude), sin tocar lo ya hecho o registrado esa semana. Decisiones acordadas: respetar el
tiempo de cada día y reconsiderar la semana como un todo para que la progresión prevista se resienta
lo menos posible; Claude como vía principal y motor sin conexión como alternativa; solo la semana en
curso (la siguiente se planifica el domingo con lo realizado).

### Qué cambia
- Nueva hoja **«🩹 Revisar lo que queda de semana»**. Se abre desde Progreso → «📈 Esta semana» (solo
  si quedan sesiones revisables) y desde el detalle de un día pendiente de la semana en curso.
- Motivo por chips (molestia articular o muscular por zona y desde cuándo, material, tiempo, otro) y
  nota libre. Los cambios de minutos, material o «no podré entrenar» de cada día se guardan como
  ajustes de ese día (`dayOverrides`, v89).
- **Con Claude**: un mensaje compacto (~7.000 caracteres) con lo ocurrido, el perfil, la semana entera
  (pendientes a revisar, pendientes sin revisar y hechas con sus series registradas), el volumen por
  grupo y ocho reglas: progresión prevista, minutos de cada día como tope, material del día, molestia
  articular frente a muscular, cargas prudentes en los sustitutos. Responde con `mantener`, `ajustar`
  o `sin_sesion` por día.
- **Sin conexión**: sustituye por material (`adaptExerciseToEquip`), recorta al tiempo del día
  (`ajustarATiempo`) y quita la sesión de los días marcados sin entrenamiento. Con molestia articular
  **no sustituye**: baja una serie (mínimo 2) y un escalón de carga en lo que carga la zona, y avisa.
- Vista previa por día con cambios, errores y avisos (tiempo estimado frente al disponible, material
  no disponible ese día, ejercicios que cargan la zona con molestia) y volumen semanal antes → después.
  Cada día se aplica o no por separado.
- «↩ Deshacer revisión» en el día mientras no tenga series registradas.
- La revisión queda en `S.revisiones` (últimas 20) y en la sesión (`revision`); el registro de esa
  sesión la conserva. El mensaje semanal del domingo incluye las revisiones de los últimos 21 días y
  marca en el historial las sesiones revisadas.
- La molestia declarada se guarda en `S.molestias` (últimas 30) y cuenta como molestia reciente al
  menos 7 días, también para la revisión previa («¿Cómo llegas hoy?»).

### Garantías (en el código, no confiadas a Claude)
- Solo se tocan días **revisables**: de la semana en curso, de hoy en adelante, con sesión IA, sin
  hacer, sin series registradas ni entrada en el historial. Lo que Claude devuelva para otro día se
  ignora y se muestra como ignorado.
- Antes de cambiar un día se guarda su sesión original (`_preRevision`) para poder deshacer.
- No se tocan mesociclo, nutrición, análisis semanal, historial ni el registro de decisiones del
  entrenador.

### Lo que NO resuelve
- **Sin conexión no se sustituye por molestia.** En la revisión visual, la sustitución por zona
  cambiaba el press con mancuernas por press con banda y el press militar por elevaciones laterales:
  ambos siguen cargando el hombro. La lista de riesgo (`RISK_EXCLUDE`) es por nombre e incompleta. Para
  sustituir con criterio, Claude.
- «Planificar la semana» sobre la semana en curso sigue pudiendo sobrescribir días hechos (tras
  confirmar) y reescribe mesociclo, nutrición y análisis. Para cambios a mitad de semana, usar esta
  revisión.

### Registro de la sesión: teclado y errores al escribir
Uso real en el iPhone antes de publicar: al guardar la sesión, escribir daba errores y a menudo el
teclado tapaba el cuadro de texto. Causas encontradas en el código (la geometría exacta de iOS no se
puede reproducir aquí):
1. **Las notas se rellenaban y enfocaban solas al abrir el registro** (desde la v59): saltaba el
   teclado sobre el último campo del panel en plena animación de apertura, y había que escribir
   detrás de una copia larga de las series dentro de una caja de tres líneas (en Chromium, 70 px de
   alto con 690 px de texto dentro). Ahora las notas empiezan vacías: la copia ya se ve en «Esto es
   lo que se guardará» (v83) y el botón «＋ Cargas reales» la sigue volcando si se quiere, con el
   cursor al final.
2. **Las notas crecen con lo escrito** hasta el 40 % de la ventana visible, en vez de una caja fija.
3. **El recolocado solo atendía a cambios de ALTO de la ventana visible.** Con el teclado ya abierto,
   iOS solo desplaza la ventana visible al pasar de un campo a otro; el panel se movía con ella y
   nadie recolocaba el campo. Ahora también al desplazarse y al escribir.
4. **La parte visible se medía desde 0** y no desde `visualViewport.offsetTop`; con la ventana
   desplazada el cálculo fallaba.
5. **El modo teclado (panel a pantalla completa, v78) dependía solo de la geometría**, que con la
   ventana desplazada daba un hueco menor de 90 px y lo desactivaba. Ahora un campo de texto
   enfocado dentro de un panel ya cuenta como teclado abierto.
6. **Duración y distancia rechazaban lo normal**: «45 min», «1:05:30» del reloj, «7,34 km». Ahora se
   aceptan (horas incluidas) y la duración abre el teclado numérico (la coma hace de «:»).
7. La revisión del día («¿Cómo llegas hoy?») recortaba las notas a 300 caracteres **contando la
   copia de las series**: lo escrito detrás se perdía. Ahora usa solo lo escrito a mano
   (`notasLibres`, v88), como el mensaje semanal.

### Validación
- **777 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v95.js`), sin la copia
  real (715 de la v94 + 62 nuevas). Secciones 34 (semana de prueba 7-13 dic. 2026 con lunes y martes
  hechos: vía sin conexión, deshacer, vía Claude con respuesta que intenta tocar el lunes, sesión vacía
  no aplicable, mensaje semanal) y 35 (botones en el detalle del día y en Progreso). Se comprueba que
  lunes y martes quedan idénticos byte a byte.
- Sección 36 (registro): formatos de duración y distancia, notas vacías y sin foco al abrir, teclado
  numérico, modo teclado al enfocar, recolocado por desplazamiento y notas en la revisión del día.
- Contra la v94: 14 fallos (versión, caché, función nueva, los dos botones y los nueve del registro).
- Teclado simulado en Chromium (ventana visible falsa de 476 px y desplazada 300 px, como iOS): en la
  v94 el registro abría con el foco en las notas y una caja de 70 px con todo el texto dentro; en la
  v95 abre sin foco y la caja crece a 188 px. En ambas el campo quedaba visible: la simulación no
  reproduce el tapado de iOS, así que la prueba de verdad es en el iPhone.
- Playwright a 375×812 y 390×844, letra al 100%, 130% y 145%: seis pestañas, la hoja y la vista previa
  sin errores de JavaScript ni desbordes laterales; aplicar cambia el miércoles como se espera.
- `node --check` correcto, 0 llamadas a `api.anthropic.com`.

### Pendiente en el iPhone
- **Registro de la sesión**: tocar las notas, escribir varias líneas y pasar de duración a notas con el
  teclado abierto; el cuadro no debe quedar tapado ni dar saltos. Escribir «45 min» y «1,05,30».
- La hoja es larga (chips, nota, días, vista previa): comprobar el desplazamiento y que el teclado no
  tapa la nota ni el cuadro para pegar la respuesta.
- Copiar y compartir el mensaje, pegar la respuesta de Claude con comillas tipográficas.
- Que el botón aparezca en Progreso y en el día pendiente, y no en los días hechos.

## v94: el almacenamiento lleno ya no hace perder datos

### De dónde sale
Revisión de riesgos al pasar el desarrollo a Claude Code. Los datos ocupaban ~1 MB en noviembre de
2026 y crecen 170-240 KB al mes. El límite de localStorage es de unos 5 MiB por origen (MDN); según
un informe de WebKit, Safari guarda el texto a 2 bytes por carácter, lo que dejaría ~2,5 millones de
caracteres. Apple no publica la cifra exacta para iOS: es una estimación prudente, no un dato medido.
Con ese límite se llegaría hacia mediados de 2027. El origen `drivrie.github.io` es compartido con
cualquier otra app publicada en esa cuenta.

### El fallo (reproducido en la v93)
1. Con la cuota llena, `save()` fallaba, pero el espejo de IndexedDB sí recogía los cambios.
2. Salía un aviso **por cada guardado** (uno por serie en pleno entrenamiento).
3. Al reabrir, la app cargaba lo viejo de localStorage y **no ofrecía el espejo**: solo lo hacía con
   localStorage vacío o dañado.
4. El primer guardado **sobrescribía el espejo con lo viejo**. Los cambios hechos con la cuota llena
   se perdían sin aviso.

### Qué cambia
- Cada guardado lleva una revisión creciente (`_rev`) y la hora (`_guardadoEn`).
- Al arrancar, si el espejo tiene una revisión mayor que la que traía localStorage, manda el espejo.
- El espejo nunca se escribe con una revisión menor que la que ya tiene, y no se escribe hasta haberlo
  comparado al arrancar.
- Con la cuota llena: un solo aviso por sesión y, en Ajustes → Mis datos, un estado en rojo mientras
  dure («se guardan solo en la copia interna»).
- Ajustes → Mis datos muestra el tamaño de los datos frente al límite prudente (2,5 millones de
  caracteres) y avisa en ámbar a partir del 70%.
- «Eliminar todos mis datos» vacía también la copia interna; si no, con las revisiones se volvería a
  imponer al reabrir.
- Restaurar una copia (archivo o nube) toma una revisión mayor que todo lo conocido, así que no se
  deshace al reabrir.
- Datos de la v93 (sin revisión): se comportan como antes; no se adopta nada.

### Lo que NO resuelve
Con la cuota llena la app sigue funcionando sobre la copia interna, pero localStorage no recupera
espacio. Quitar el límite de raíz (IndexedDB como almacenamiento principal o archivar los textos de
planes antiguos) queda para otra versión.

### Validación
- **715 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v94.js`), sin la copia
  real (701 de la v93 + 14 nuevas). Secciones 32 y 33 nuevas; la 33 usa `fake-indexeddb` (nueva
  devDependency) porque el arnés desactivaba IndexedDB y no podía ver este fallo.
- Contra la v93: 9 fallos (versión, caché, revisión, medidor y los cinco comportamientos corregidos:
  avisos repetidos, estado en Ajustes, adopción del espejo, espejo pisado y borrado completo).
- Playwright a 375×812 y 390×844, letra al 100%, 130% y 145%: seis pestañas sin errores de
  JavaScript ni desbordes laterales. El reproductor no se ha revisado: esta versión no lo toca.
- `node --check` correcto, 0 llamadas a `api.anthropic.com`.

### Pendiente en el iPhone
- Ajustes → Mis datos: comprobar que aparece el tamaño de tus datos y qué porcentaje marca con la
  copia real.
- La cuota llena no se puede provocar a mano en el iPhone; está cubierta solo por el arnés.

## v93: revisión de la evidencia 2024-2026 — volumen por grupo, series mínimas, déficit, proteína, recorrido y fallo

### De dónde sale
Búsqueda de documentación de referencia publicada o actualizada en 2024-2026 sobre las variables que
usa la app, contrastada con las 21 referencias que ya llevaba el mensaje al entrenador y con la copia
real de noviembre.

### Lo que cambia la evidencia y la app no recogía
| Fuente | Qué dice | Qué hacía la app | Cambio |
|---|---|---|---|
| ACSM 2026 (ya citado), cifras concretas | ≥2 series por ejercicio; ≥10 series semanales por grupo para hipertrofia; rendimientos decrecientes a partir de ~18-20; fuerza con ≥2 sesiones y básicos al principio; con el mismo esfuerzo, 30-100% del 1RM igual de útil; a igual volumen la frecuencia no cambia la hipertrofia; velocidad de repetición sin efecto consistente; fallo innecesario, 2-3 RIR, desaconsejable en mayores | «~10+ series por grupo» sin techo, sin mínimo de series, sin comprobar el reparto | Cifras al mensaje; avisos de volumen y de series mínimas |
| Refalo et al. 2024, J Sports Sci, DOI 10.1080/02640414.2024.2321021 | 1-2 RIR = misma hipertrofia que el fallo en entrenados, con más repeticiones totales | Coherente (RIR 1-3) | Cita añadida |
| Wolf et al. 2025, PeerJ, DOI 10.7717/peerj.18904 | Parciales en posición alargada ≈ recorrido completo en entrenados | «Ventaja pequeña e incierta» | Recorrido completo por defecto; alargada solo para desempatar |
| Murphy y Koehler 2022, Scand J Med Sci Sports, DOI 10.1111/sms.14075 | El déficit frena la masa magra; ~500 kcal/día la anula de media | Sin límite de déficit | Regla en el mensaje y aviso del validador |
| Trommelen et al. 2023, Cell Rep Med, DOI 10.1016/j.xcrm.2023.101324 | Sin tope demostrado de proteína por toma | Exigía 0,40-0,55 g/kg en cada toma | Manda el total diario; repartir es práctico, no obligatorio |

### Lo que dicen tus datos al aplicarlo
- Semana planificada del 23/11: pecho 9 series en bruto (por debajo de 10), cuádriceps 10 (7,5-8,5
  fraccionadas), glúteos 25 en bruto (16,5 fraccionadas). El reparto, no el total, es lo que se
  aparta: mucha cadera, poco cuádriceps y pecho. Con la v93, el validador lo habría avisado (pecho).
- Duración de las sesiones: 40-49 min frente a 50 disponibles. No hace falta recortar.
- Calorías actuales (2.450) frente a un gasto estimado de ~2.340: no hay déficit (ligero superávit); el aviso nuevo no salta.

### Qué se ha implementado
- `volumenPlan()` y `_checkVolumenSemana()`: el validador del plan avisa de los grupos principales
  (cuádriceps, isquios, glúteos, pecho, espalda, hombro) por debajo de 10 series en bruto —mismo
  criterio que la tarjeta de Progreso— y de cualquier grupo por encima de 20 fraccionadas. No avisa de
  lo bajo en una semana de volumen reducido ni con una sola sesión.
- Tarjeta de volumen: además del ámbar por debajo de 10, marca «por encima de lo eficiente» por encima
  de 20 fraccionadas.
- `validateExercise()`: aviso de ejercicio con una sola serie (salvo movilidad/calentamiento/cardio).
- `tdeePerfil()` y `_checkDeficit()`: con objetivo de músculo, aviso si las calorías del plan quedan
  más de 500 kcal por debajo del gasto estimado (Mifflin-St Jeor × 1,55, el mismo cálculo de la tarjeta
  de datos; estimación con margen amplio).
- Mensaje: cifras del ACSM 2026, 10+ series en CADA grupo principal y corregir el reparto antes que el
  total, recorrido completo por defecto, proteína por total diario, déficit máximo con objetivo de músculo.
- Ficha «Base científica»: las cuatro fuentes nuevas y las cifras del ACSM 2026.

### Revisado y NO implementado (y por qué)
- **Superseries** (Zhang et al. 2025, Sports Med, DOI 10.1007/s40279-025-02176-8: misma fuerza e
  hipertrofia en menos tiempo). El reproductor no sabe alternar dos ejercicios serie a serie; pedirlas
  al entrenador sin poder guiarlas rompería la regla 17. Candidata a una versión propia.
- **Volumen por sesión** (~11 series fraccionadas por grupo antes de rendimientos decrecientes,
  Remmert et al. 2025): es un **preprint sin revisión por pares**. Con tus datos ningún grupo pasa de
  ~6 por sesión, así que tampoco cambiaría nada hoy.
- **Descargas** (Bell et al. 2023, Delphi, Sports Med Open, DOI 10.1186/s40798-023-00633-0): consenso
  de entrenadores, no ensayos. La app ya trata la descarga como semana de volumen reducido condicionada.
- **Distribución de la intensidad en carrera**: sigue siendo válido Silva Oliveira 2024; un ensayo de
  2025 en maratonianos recreativos favorece polarizado en experimentados y piramidal en noveles, sin
  metaanálisis nuevo que cambie la regla.
- **Potencia en mayores** y **creatina en mayores** (revisión narrativa de Candow et al. 2025, JISSN):
  la app ya activa el bloque de potencia a partir de 55 años y ya menciona la creatina; nada que cambiar
  a los 49.
- **Guías de actividad física**: la OMS 2020 (150-300 min moderados o 75-150 vigorosos y fuerza 2 días)
  sigue vigente; es lo que ya usa la app.

### Validación
- **727 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v93.js`), con la copia
  real (701 sin ella). Secciones 30 y 31 nuevas.
- Contra la v92: 4 fallos (versión, caché, función nueva y el comportamiento de la sección 31: un plan
  con pecho y cuádriceps a 6 series semanales no recibía aviso).
- Persistencia: veterano y copia real intactos; `initState` no cambia.
- Playwright con la copia real a 375×812 y 390×844, letra al 100%, 130% y 145%: sin errores ni
  desbordes en las seis pestañas y el reproductor.
- `node --check` correcto, etiquetas balanceadas, 0 llamadas a `api.anthropic.com`.
- Las cinco fuentes nuevas se comprobaron contra su ficha (PubMed, editorial o repositorio).
  Murphy y Koehler 2022: volumen y páginas no comprobados; se cita con DOI.

## v92: auditoría de las progresiones — medir sin ancla, confirmar antes de subir, técnica, topes de rango y subida escalonada

### De dónde sale
Pregunta del usuario: ¿la progresión que propone la app es adecuada o elevada, si casi siempre se llega
al máximo del rango y no se tiene en cuenta la técnica? Se auditó con la copia real de 24 semanas
(111 sesiones de fuerza; 408 ejercicios con series registradas desde julio) y contra criterios
publicados.

### Lo que dicen los datos (hechos, medidos sobre la copia)
- Series cerradas EXACTAMENTE en el tope del rango: julio 65%, agosto 70%, septiembre 93%, octubre
  86%, noviembre 75%. Desde el 12/10, de las series en el tope: RIR 0 en 26, RIR 1 en 72, RIR 2 en
  117 y RIR 3+ en 23.
- **Causa raíz encontrada en el código**: la casilla de repeticiones venía PRELLENADA con el tope del
  rango (`targetReps()` devolvía el número alto) y las series 2+ con lo escrito en la serie anterior.
  La v88 solo lo quitó en la serie a fallo técnico. «Tope del rango» significaba muchas veces «paré
  donde decía la casilla».
- 52 subidas de carga entre julio y noviembre. En 49 la sesión siguiente salió MEJOR de lo que
  predecía Epley (media +3,8 repeticiones). Conclusión (inferencia): las subidas **no fueron
  excesivas para la capacidad**; el dato de partida estaba truncado y la app infravaloraba el margen.
  La excepción clara: press de pecho en suelo, 20 kg × 16, 16, 14 → 22 kg × 7, 7, 6.
- 28 de las 52 subidas fueron de más del 10% (el escalón de 2 kg sobre 12-20 kg). El ACSM 2009
  habla de subir un 2-10%.
- Ritmo: sumo 24 → 34 kg en 6 semanas, hip thrust 16 → 26 kg, elevación de talones 12 → 20 kg, con
  RIR 2 constante. Absorbido según el RIR declarado, pero sin ningún dato de técnica: si el recorrido
  o el tempo se recortan, el registro no lo ve.
- Rangos que crecían sin tope (8-12 → 10-14 → 10-16; 10-14 → 16-20) y luego el entrenador bajaba el
  rango a 6-10 al subir carga: dos variables a la vez.
- RIR idéntico en todas las series en 21 de 66 ejercicios de 3+ series desde el 6/10. Con la misma
  carga y las mismas repeticiones, la fatiga debería bajarlo serie a serie (inferencia).
- Calibración con las 12 series a fallo: el RIR declarado no es optimista (elevación de talones: dijo
  2 y salieron 2-3 más).
- Material no modelado: «de 28 y 32 kg solo hay una mancuerna» estaba solo en la nota semanal, que
  las reglas locales no leen.

### Qué cambia
**1. Medir sin ancla (reproductor).** Las repeticiones no se prellenan en ninguna serie. Se enseña
«🎯 Objetivo de hoy: N» (lo de la última vez con esa carga +1, sin pasar del tope; tras subir carga, la
parte baja +1; sin historial, el centro del rango), con un botón «= N» para escribirlo de un toque y
± que parten del objetivo. Sin repeticiones la serie no se guarda y se dice por qué.

**2. Última serie con tope abierto.** En todo ejercicio por repeticiones (salvo los de fallo técnico,
los que cargan una zona con molestia y el día que se llega cansado), la última serie se puede llevar
por encima del tope hasta RIR 1. Es la forma de ver las «1-2 repeticiones de más» que pide el ACSM.
Se guarda `abierta:true`.

**3. Técnica.** La última serie pregunta «¿Técnica como la pautada en todas las series?»: ✓ Limpia /
⚠ Dudosa, sin premarcar. Se guarda `tec` en el ejercicio. Dudosa → no se sube carga. En las dos
primeras sesiones de un ejercicio la carga solo sube con técnica marcada como limpia.

**4. Regla de progresión (`decisionProgresion`, sigue siendo la única).**
- Margen de 2 o más por encima del tope (medido en la serie abierta o a fallo, o RIR ≥2 declarado en
  todas) → sube.
- Margen de 1 → sube solo si la sesión anterior con esa carga también cerró el rango («2 por 2»); si
  no, «misma carga una sesión más para confirmarlo».
- El salto tiene que caber (Epley, como antes). Si no cabe, rango ampliado, pero con tope: 15 en
  multiarticulares, 20 en monoarticulares (`topeRepsRango`).
- Con el rango en su tope: **subida escalonada** (`escalon:{kg,series}`): la carga nueva en la 1.ª
  serie y la anterior en el resto; al cerrar el rango pasa la 2.ª, y así hasta todas. Series con dos
  cargas se evalúan aparte (`_decEscalonada`): seguir, pasar otra serie, completar o volver atrás.
- «Con margen» ya solo aparece en el texto si lo hay.

**5. Revisión del día y validador con la misma regla.** La revisión devuelve a la carga anterior un
salto pautado sin confirmar o con técnica dudosa, y propone la escalonada. El validador avisa si el
plan sube una carga que la regla no da, si cambia rango y carga a la vez, y si un rango pasa del tope.

**6. Mancuernas sueltas.** Nuevo campo en Perfil → Mancuernas: «Pesos de los que solo tienes UNA».
Con esos pesos no se proponen ejercicios con una en cada mano (escalones, validador, mensaje).
**No se rellena solo a partir de la nota**: hay que escribir «28, 32».

**7. Mensaje al entrenador.** Regla de progresión reescrita (criterio ACSM 2009, «2 por 2», técnica,
topes, escalonada, mismo rango al subir), aviso de cómo leer los registros anteriores a la v92
(prellenados) y campo `escalon` en el esquema.

**8. De paso.** La vista previa del plan comparaba la duración con los minutos generales y no con los
del día (rompía la regla 35). Corregido.

### Evidencia añadida (comprobada contra la fuente en noviembre de 2026)
- ACSM 2009 Position Stand, Med Sci Sports Exerc 41(3):687-708, DOI 10.1249/MSS.0b013e3181915670:
  subir un 2-10% cuando se hacen 1-2 repeticiones más de las pedidas.
- Nuzzo et al. 2024, Sports Med 54(2):303-321, DOI 10.1007/s40279-023-01937-7: las repeticiones a un
  mismo % del 1RM varían mucho entre personas y ejercicios.
- Regla «2 por 2» del manual de la NSCA: **consultada en fuentes secundarias, sin comprobar en el
  texto original**, y así se dice en la app.

**No sale de ningún estudio**: los topes 15/20, «dos primeras sesiones», la subida escalonada, el
objetivo «última vez +1» y la serie abierta hasta RIR 1.

### Contrafactual sobre la copia real (6/10 - 22/11)
De 30 «sube» de la v91, 24 siguen siendo «sube» y 6 pasan a «confirmar una sesión más». De 53 «rango
ampliado», 13 pasan a «subida escalonada» porque el rango ya estaba en 15 o más.

### Validación
- **706 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v92.js`), con la copia
  real (680 sin ella). Secciones 28 y 29 nuevas.
- Cambios en pruebas anteriores, a propósito: la sección 9 y la 24-D marcan la técnica como limpia
  (un ejercicio en sus dos primeras sesiones ya no sube sin ella) y la 24-K acepta el texto nuevo de
  la regla.
- Contra la v91: 4 fallos (versión, función nueva, y los dos comportamientos de la sección 29: la
  casilla traía «12» y una sesión con 1 de margen subía).
- Persistencia: veterano y copia real intactos; `initState` solo añade `v92Desde` y `dbSueltas`.
- Playwright con la copia real a 375×812 y 390×844, letra al 100%, 130% y 145%: seis pestañas y
  reproductor (serie 1 y última) sin errores de JavaScript ni desbordes laterales.
- `node --check` correcto, etiquetas balanceadas, 0 llamadas a `api.anthropic.com`.

### Pendiente en el iPhone
- El reproductor tiene ahora una fila más (técnica) y el botón «= N»: comprobar con el pulgar.
- La serie sin repeticiones no se guarda: si resulta pesado, decirlo antes de relajarlo.
- El primer plan con la v92 traerá «confirmar» en varios ejercicios que antes subían: es lo esperado.

## v91: textos enteros, figuras fieles, semana del bloque en Perfil y desayuno sin explicaciones

### 1. «No se ve todo el texto»: se cortaba AL GUARDAR, no en pantalla
Auditoría con Playwright de todas las pestañas, cada día del calendario, la pantalla de 8 sesiones
con todas las fichas abiertas, el reproductor (cada ejercicio en preparación, trabajo y descanso), la
revisión previa y las hojas: **ningún texto recortado por la maquetación**. Todo lo que termina en «…»
venía cortado de origen por los límites de guardado. Medido sobre la copia real:

| Dónde | Límite anterior | Casos en la copia | Límite v91 |
|---|---|---|---|
| Análisis del entrenador: bloque de cardio | 1.200 | se cortó | 3.000 |
| Análisis del entrenador: análisis / justificación | 2.000 / 1.200 | — | 6.000 / 3.000 |
| Recomendación de cardio en los días libres | 500 | 1 | 3.000 |
| Carga del ejercicio («peso») | 120 | 15 | 300 |
| Explicación del día («meta») | 500 | 8 | 2.000 |
| Descripción / nota de progresión / errores | 1.000 / 500 / 220 | — | 2.000 / 1.500 / 400 |
| Plato del menú | 200 | 1 | 600 |
| Registro de decisiones del entrenador | 700 / 900 | 12 | 1.500 / 2.500 |

Lo ya cortado no se puede recuperar: la app ahora lo dice («el final se perdió al guardarse en una
versión anterior»), en el análisis, en la nota de nutrición y en el calendario. Llega entero con el
próximo plan.

### 2. Figuras de los ejercicios
Revisados los 110 nombres de ejercicio del historial real contra su figura:
- **El press de pecho (el ejercicio más repetido, 16 veces) se dibujaba como un press por encima de
  la cabeza de pie.** Ahora es tumbado, de brazos flexionados a extendidos.
- Mal asignados y corregidos: fondos en silla y puente de isquios (salían como sentadilla isométrica
  por la palabra «silla»), zancada en posición goblet (salía como goblet), press de pecho con banda
  (salía como press militar), curl femoral (salía como peso muerto rumano), paseo lateral con banda
  (salía como elevación lateral), elevación de piernas colgado (salía tumbado).
- Sin figura propia y ahora con ella: press de hombros sentado, press de pecho con banda, fondos,
  tríceps tumbado, patada de tríceps, remo invertido, remo renegado, pájaros, pull-apart, face pull,
  paseo del granjero/maleta, bicho muerto / posición hueca, curl femoral, abducción de cadera,
  patada de glúteo, paseo lateral, leñador, elevación de piernas colgado (18 figuras nuevas o
  rehechas). Solo quedan sin figura propia los circuitos, que usan la genérica.
- Son siluetas de dos posiciones: orientan el gesto, no sustituyen al vídeo ni a la descripción.

### 3. Semana del bloque en Perfil
La tarjeta Mesociclo enseña ahora las dos cuentas y por qué difieren:
- **Calendario automático**: semanas fijas desde el primer registro.
- **Según tu entrenador**: la que fijó en su último plan (`semana_en_bloque`, desde la v88). En planes
  anteriores, que solo lo decían en el texto («es la semana 3 del bloque»), se lee del texto y se
  compara con lo que contaba el calendario **para esa misma semana**.
- Si no coinciden: «No coinciden, y manda la de tu entrenador», con la explicación y su justificación.
- **Fallo de numeración corregido**: la semana del programa se contaba de 7 en 7 días desde el primer
  registro. Como el primer registro fue en domingo, cada domingo «pasaba» a la semana siguiente: la
  cabecera (que mira el lunes) decía «semana 18» y Perfil (que mira hoy) «semana 19» el mismo día. Ahora
  se cuenta por semanas de calendario, como el resto de la app. Con tus datos la semana del 5/10 pasa
  a ser la 19 y, sin ancla del entrenador, la semana 3 del bloque: la misma que decía tu entrenador
  («la app marca la 2»).

### 4. Desayuno
El mensaje pedía presentar el menú como «propuesta orientativa» y el entrenador lo escribió dentro
del plato del desayuno, con su razonamiento calórico, y se cortó a 200 caracteres. Ahora:
- El esquema tiene `nutricion.nota` y el mensaje dice que la explicación va ahí y que cada plato
  lleva solo el plato.
- Al aplicar un plan, si un plato es en realidad una explicación, se mueve a la nota.
- En los datos ya guardados se corrige al pintar, sin tocarlos: la explicación aparece en «Nota de tu
  entrenador» y el desayuno dice que ese plan no concretó plato.

### Validación
- **622 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v91.js`): 69 nuevas
  (598 sin la copia real).
- Contra la v90: falla la versión y la existencia de la función nueva; la sección nueva se salta.
- Persistencia: veterano y copia real intactos. No hay campos nuevos en `initState`; `mesoNota` se
  crea al aplicar un plan.
- Galería de figuras revisada visualmente; capturas de Nutrición y Mesociclo con la copia real.

## v90: una sola puerta para planificar la semana, en Progreso

### Qué había
- **Tres botones de Claude** (Progreso, Perfil y el atajo del resumen del Calendario) que llamaban a
  la misma función y generaban exactamente el mismo mensaje. No había diferencia funcional; la única
  diferencia era de contexto: en Perfil el botón estaba debajo de lo que alimenta el plan, en
  Progreso se pulsaba sin ver nada de eso.
- **El botón sin conexión solo estaba en Perfil** y generaba sobre la semana que hubiera a la vista,
  aunque fuera la que ya estaba en curso, sin avisar. El de Claude sí ofrecía pasar a la semana
  próxima.

### Qué cambia
- **Perfil = lo estable**: semana tipo, minutos, material, objetivos, limitaciones, alimentación y
  mesociclo. Los botones de generar se sustituyen por un enlace «Ir a planificar la semana →».
- **Progreso → tarjeta «🗓️ Planificar la semana»**, con el ritual del domingo en orden:
  1. ¿Qué semana planificas? (próxima por defecto; se puede elegir la semana en curso).
  2. Cambios en días concretos (la tarjeta de la v89, que sale de Perfil).
  3. Instrucciones para tu entrenador (la nota libre, que sale de Perfil).
  4. Generar: **con Claude** (recomendado) o **sin conexión**. Los dos planifican la semana elegida
     en el paso 1.
- Sin conexión sobre la semana en curso **pide confirmación** («las sesiones pendientes se
  sustituyen; lo ya registrado se conserva»), como ya hacía el de Claude.
- **El atajo del Calendario** («✨ Planificar semana próxima») ya no abre el mensaje directo: lleva a
  la tarjeta, para que se revisen los cambios de la semana antes de generar.
- Textos que mandaban a «Adaptar con Claude» o a «Generar semana en Perfil» actualizados.
- La nota se guarda también al pulsar generar, por si el teclado de iOS no llegó a soltar el evento.

### Lo que NO cambia
- Ningún dato guardado ni ningún identificador de campo (`week-note`, `exc-body`…): solo cambian de
  pantalla. El mensaje a Claude es idéntico al de la v89.

### Validación
- **553 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v90.js`): 25 nuevas
  (529 sin la copia real).
- Contra la v89: falla la versión y la existencia de la función nueva; la sección nueva se salta.
- Playwright con la copia real a 375×812 y 390×844, letra al 100%, 130% y 145%: sin errores ni
  desbordes en las seis pestañas, y «Generar con Claude» abre el puente en la semana próxima.

### Pendiente en el iPhone
- La tarjeta de Progreso es larga (semana, siete días, nota y botones). Comprobar que el teclado no
  tapa la nota y que los botones del final se alcanzan bien.

## v89: cambios en días concretos — tiempo, material o sin sesión, solo para esa fecha

### El hueco que cubre
Hasta la v88 el tiempo y el material eran los mismos para todos los días de la semana. Si un
miércoles solo había 30 minutos o un viernes no había mancuernas, había que escribirlo en la nota
libre: el entrenador podía leerlo o no, el validador no lo comprobaba y el generador sin conexión no
lo usaba.

### Cómo funciona
- **Perfil → 📌 Cambios en días concretos**, debajo de la estructura semanal. Por defecto muestra la
  semana próxima (se puede elegir la semana en curso). Lista solo los días con entrenamiento previsto.
- En cada día: **tiempo** (15-90 min o «como siempre»), **material** («como siempre», sin equipo o
  cualquier combinación), **sin sesión este día** y una **nota** corta.
- Se guarda por **fecha** (`S.dayOverrides`), no por día de la semana: no se cuela en las semanas
  siguientes y la semana tipo no cambia.

### A dónde llega
- **Mensaje semanal**: cada día lleva sus condiciones junto a la fecha («L (Lunes 12/10; ESTE DÍA:
  30 min · solo bandas elásticas)»), los días sin sesión salen de la planificación, y un bloque
  explica cómo tratarlos: caber en sus minutos, solo su material, la variante más parecida si un
  principal no se puede hacer (ese día no cuenta para su progresión de carga), no compensar en
  otros días por encima de su tiempo y, en días sin carga, progresar por repeticiones o tempo. Si
  ese día hay material que no está en la lista general, se describe con sus pesos.
- **Validador**: el tiempo se compara con los minutos de ese día; avisa si un ejercicio pide
  material que ese día no hay, o si el plan trae sesión en un día marcado sin sesión.
- **Aplicar el plan**: la sesión guarda sus condiciones (`cond`) y el cumplimiento se lo recuerda al
  entrenador la semana siguiente («[día con cambios: 30 min · solo bandas elásticas]»).
- **Generador sin conexión**: usa los minutos y el material de cada día y salta los días sin sesión.
- **Modificar / Generar un día** arrancan con las condiciones de ese día.
- **Calendario**: el día muestra «📌 Este día: …»; un día sin sesión ya no aparece como «Sesión IA
  planificada».

### Dos fallos anteriores corregidos de paso
- **El generador sin conexión no respetaba los minutos**: con 18 min pedidos salían ~55 min según el
  mismo cálculo que usa el validador. Ahora recorta hasta caber con un 10% de margen: descansos de
  accesorios, series de accesorios, descansos y series de básicos, y por último quita accesorios.
- El validador avisaba de «no tienes kettlebells» aunque las tuvieras (buscaba la clave
  `kettlebells` y la del material es `kettlebell`).

### Validación
- **528 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v89.js`): 48 nuevas
  (504 sin la copia real, que no va en el repositorio).
- Contra la v88: falla la versión y la comprobación de que existe la función nueva; la sección
  nueva entera se salta.
- Una prueba de la v88 dependía del día de la semana en que se ejecutaba (el bloque de «ejercicios
  estables» solo sale si hay ejercicios ANTES del lunes de la semana planificada). Corregida.
- Persistencia: el veterano y la copia real de 134 sesiones intactos; `initState` solo añade
  `dayOverrides`.
- Playwright con la copia real a 375×812 y 390×844, letra al 100%, 130% y 145%: la tarjeta, el editor
  abierto y la nota del calendario, sin errores ni desbordes.

### Pendiente en el iPhone
- La tarjeta con el editor abierto es larga (unos 10 chips de tiempo y 7 de material): comprobar que
  se maneja bien con el pulgar.
- La nota de cada día es un campo de texto dentro de la tarjeta: comprobar que el teclado no la tapa.

## v88: reauditoría con 18 semanas de datos reales — la app medía mal lo que decidía

### De dónde sale esta versión
Dos auditorías. La primera, de contenido y diseño, sobre el mensaje que la app le manda al
entrenador. La segunda, sobre la copia de seguridad real: 134 sesiones entre el 7 de junio y el
6 de octubre de 2026. La segunda corrigió a la primera en tres puntos, que se dejan por escrito:

- **«Marcar "al límite" bloquea la progresión»: era falso.** Las cargas subieron 20 veces desde
  septiembre. El problema era el contrario: subían a saltos.
- **«La FC máxima real es más alta que la estimada»: era falso.** Los pulsos registrados no son
  coherentes entre sí (cinta 129-145 lpm, exterior 160-175, al mismo ritmo).
- **«La goblet se quedó en 28 kg»: era falso.** Subió a 30 kg el 21/9.

### Lo que dicen los datos (hechos, medidos sobre la copia)
- Adherencia: 81 de 83 sesiones de fuerza pautadas, y el 100% de las series de las que se hicieron.
- **243 de 260 series (93%) de septiembre-octubre se cerraron exactamente en el tope del rango.**
  El tope funcionaba como señal de parada, no como medida de lo que se podía hacer.
- 80 de 115 prescripciones tenían rangos de 2 repeticiones (8-10) y 24 un número fijo.
- 20 saltos de carga, de un **+12,7% de media** (entre el 7% y el 25%): el escalón de mancuernas es
  de 2 kg por mano. Por la fórmula de Epley un rango de 2 repeticiones absorbe un salto de ~6-7%.
- Tras los saltos, las series «al límite» pasaron del 10% al 47%. Hay un factor de confusión: 9 de
  esas sesiones venían después de la semana de volumen reducido.
- De los 3 episodios de molestia, 2 cayeron en la 1.ª o 2.ª sesión tras un salto (rodilla el 21/9,
  goblet 28→30; hombro el 6/10, press 14→16, al colocar las mancuernas). Con 3 casos no se puede
  afirmar causalidad; es una asociación a vigilar (inferencia, no hecho).
- De 40 series marcadas «al límite», 38 iban seguidas de otra «al límite»: el botón venía
  premarcado con el de la serie anterior.
- HRV = 44 ms en los 15 registros y sueño = 7 h en todos: valores arrastrados del formulario manual.
  El entrenador llegó a citar «HRV estable» como señal de que no había fatiga.
- La semana reducida del 14/9 se justificó en parte con «29 km de carrera»: eran 14,5 km corriendo y
  14,6 km andando.
- 110 nombres de ejercicio distintos en 18 semanas. La app pedía rotar («VARIEDAD (anti-monotonía)»).
- 1RM estimado frente a julio: tren superior al alza (remo +8%, press en suelo +6%, press de hombros
  +15%); tren inferior plano o a la baja (RDL 0%, zancada −6%, búlgara −12%). Cautela: al parar en el
  tope, el 1RM estimado es un mínimo, y varios ejercicios cambiaron de variante por el camino.
- Carrera: ~7,2 km al mismo ritmo durante 18 semanas. Ninguna progresión.
- Peso: 64 kg redondo en 11 pesajes seguidos. Sin decimales no se ve un cambio de 0,1-0,2 kg/semana.

### Qué cambia

**1. Una sola regla de progresión** (`decisionProgresion`), la misma en el mensaje semanal y en la
revisión del día.
- Primero se progresa en repeticiones; la carga sube solo si el salto **cabe** en el rango (con la
  carga nueva se puede volver a la parte baja con ~1 repetición de margen). Si no cabe, misma carga
  y rango ampliado por arriba. Tras un salto, parte baja del rango, no el tope.
- El margen se toma, por orden: de la serie a fallo técnico (dato), del RIR declarado (estimación),
  o se supone 1 repetición si no hay nada.
- Desaparecen «sube carga ~2-5%», «tope del rango = subir» y «puedes subir al siguiente escalón».
- La etiqueta entre corchetes de CUMPLIMIENTO REAL ya trae la decisión calculada con los escalones
  reales: «sube a 30 kg (+7%) y vuelve a la parte baja del rango (8-10 rep.)» o «misma carga y rango
  ampliado a 8-13».
- La revisión del día puede ahora ampliar el rango de repeticiones, y revierte un salto pautado que
  no cabe aunque no se hubiera cerrado el rango.

**2. Esfuerzo: de tres etiquetas a RIR, y una serie que mide.**
- Botones `0 · 1 · 2 · 3 o más` con la pregunta «¿Cuántas repeticiones más podrías haber hecho con
  buena técnica?». **Ya no viene premarcado.**
- **Última serie a fallo técnico** en ejercicios seguros (monoarticulares y peso corporal; nunca
  sentadillas, peso muerto, remos, zancadas ni nada que cargue una zona con molestia). El
  entrenador puede fijarlo por ejercicio con `"fallo_tecnico": true|false`. Las repeticiones no se
  prellenan y sin ellas no se guarda.
- **Calibración**: tras la serie a fallo, la app dice cuántas quedaban de verdad frente a lo
  estimado en la serie anterior, y el mensaje semanal lleva el sesgo de las últimas 6 semanas.
- Los registros antiguos (`facil/justo/limite`) se siguen leyendo, traducidos a RIR aproximado y
  marcados como menos fiables.

**3. Datos que engañaban.**
- **Identidad de ejercicio** (`mismoEjercicio`): «Sentadilla búlgara» y «Sentadilla bulgara con
  mancuernas» comparten historial; con material distinto no se fusionan.
- **1RM estimado**: solo las últimas 6 semanas, y declarado como mínimo cuando se para en el tope.
- **Cardio**: carrera y caminata separadas en Progreso y en el mensaje; la regla del 10% solo sobre
  km de carrera; «38:28» se lee como 38,47 minutos.
- **Pulsos incoherentes**: si a ritmos casi iguales la FC media difiere 25 lpm o más, o supera la
  FC máxima estimada, se avisa y se pide prescribir por ritmo y sensación.
- **Marcadores a mano**: solo se guarda el campo que se edita. Una serie idéntica en 4 o más
  registros se marca como dato arrastrado en la gráfica y en el mensaje. Los datos antiguos no se
  borran.
- **Peso**: tendencia por fechas (recta de regresión sobre 5 semanas, en kg y en % por semana) en
  vez de «últimos 7 registros»; aviso si los pesajes van sin decimales.
- **Peso y cintura** se registran desde Nutrición (nuevo `waistLog`). Viajan en el mensaje aunque no
  haya datos de Apple Salud; antes el peso solo viajaba si los había.
- **Contador de bloque**: el entrenador devuelve `mesociclo.semana_en_bloque` y la app se ajusta
  (`blockStart`, `blockNum`).
- **Volumen fraccionado**: 1 para el grupo principal, 0,5 para los que ayudan; el recuento en bruto
  se muestra al lado.
- **Las series ya no viajan tres veces**: el historial remite a CUMPLIMIENTO REAL y las notas pierden
  la copia automática (solo si coincide con lo guardado; una línea corregida a mano se conserva).

**4. Mensaje al entrenador.**
- Ejercicios principales estables todo el bloque, con el mismo nombre. Sustituye a la regla de rotar.
- Rangos de 4-5 repeticiones de ancho.
- Fuerza y carrera: separar 3 h o más (antes 6 h), como preferencia.
- Plan de carrera con estructura y una sola variable en progresión.
- Coherencia de objetivos: con «perder grasa» e IMC por debajo de 23 se le pide al entrenador que
  valore mantenimiento o superávit pequeño y lo diga. La nutrición sin conexión ya no aplica déficit
  en ese caso. Con el perfil actual (64,7 kg, 176 cm, IMC 20,9) el aviso salta.
- Descansos de 60-90 s en accesorios; posición alargada como criterio de desempate; cómo colocar
  las mancuernas pesadas; proteína por toma; creatina como opción única y no obligatoria.

**5. Validadores** (`coachingChecks`): rangos de menos de 4 repeticiones en ejercicios con carga,
menos del 50% de ejercicios repetidos sin cambio de bloque, fallo técnico marcado en un ejercicio de
riesgo, más de 3 series a fallo por sesión.

**6. Seguridad.** La copia exportada y la del gist ya no incluyen el token de GitHub. Al restaurar se
conserva el del dispositivo.

**7. Visual.**
- Texto negro sobre el botón verde: el blanco daba 1,92:1 de contraste; ahora 10,96:1.
- Texto terciario `#6e6e73 → #98989f`: de 2,75:1 a 4,86:1 sobre las tarjetas internas.
- 74 tamaños de letra fijos pasan a escalar con el ajuste de tamaño (el perfil usa 130%).
- Iconos de la barra inferior en SVG: el 📅 de iOS lleva escrito «17 JUL» sea el día que sea.
- Áreas de texto sin tema (fondo blanco) corregidas. «Punto de partida» plegado al final de Progreso.

### Evidencia añadida (comprobada contra la fuente en octubre de 2026)
Refalo 2023 (DOI 10.1007/s40279-022-01784-y) · Morán-Navarro 2017 (10.1007/s00421-017-3725-7) ·
Halperin 2022 (10.1007/s40279-021-01559-x) · Wiedenmann 2026 (10.1186/s13102-026-01997-y) ·
Plotkin 2022 (10.7717/peerj.14142) · Kassiano 2022 (10.1519/JSC.0000000000004258) · Singer 2024
(10.3389/fspor.2024.1429789) · Wolf 2023 (10.47206/ijsc.v3i1.182) · Schumann 2022
(10.1007/s40279-021-01587-7) · Silva Oliveira 2024 (10.1007/s40279-024-02034-z) · Coleman 2024
(10.7717/peerj.16777) · Kreider 2017 (10.1186/s12970-017-0173-z) · Iraki 2019, Sports 7(7):154
(**DOI sin comprobar**: la ficha de PubMed no fue accesible).

**No sale de ningún estudio** y así se dice en la app y en el mensaje: «la mitad o más de las series
a RIR 0 = consolidar», «el salto cabe si queda ~1 repetición de margen en la parte baja», el umbral
de IMC 23, el máximo de 3 series a fallo por sesión, y la lista de ejercicios seguros para el fallo.
Epley es una estimación y pierde precisión por encima de ~12 repeticiones.

### Lo que NO se ha incluido, por contradictorio
- «Quitar el bloqueo por series al límite» (primera auditoría): los datos mostraron que no bloqueaba.
- «Recalcular la FC máxima al alza» (primera auditoría): el dato de origen no es fiable.
- Rotar accesorios cada semana (regla anterior) frente a estabilizar ejercicios: gana estabilizar.

### Validación
- **480 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v88.js`): 162 nuevas. Sin la copia real, que no va en el repositorio, son 456.
- Contra la v87 el mismo arnés da 23 fallos y se detiene en la primera función que no existe.
- **Persistencia**: estado de usuario veterano campo a campo, y además la copia real de 134
  sesiones: historial, agenda, peso, marcadores, perfil y plan idénticos tras arrancar, guardar y
  releer. `initState` solo añade `waistLog`, `blockStart` y `blockNum`.
- Playwright (Chromium) con la copia real, a 375×812 y 390×844, tamaños de letra 100%, 130% y 145%:
  sin errores de JavaScript ni desbordes laterales en las seis pestañas, la revisión previa y el
  reproductor.
- Tres fallos encontrados con los datos reales y corregidos antes de entregar: las series por tiempo
  (isométricos de 40 s) recibían una decisión de Epley absurda; la serie a fallo seguía diciendo
  «deja 1-2 en reserva»; y el rango ampliado perdía el «por pierna».
- 0 llamadas a `api.anthropic.com`. Etiquetas balanceadas. `node --check` correcto.

### Pendiente en el iPhone
- Los iconos SVG de la barra inferior y los nuevos contrastes no se han visto en un iPhone real.
- El registro de peso y cintura abre el teclado decimal dentro de Nutrición: probar que no tapa el
  botón de guardar.
- La serie a fallo técnico cambia la rutina del reproductor: si resulta pesada en algún ejercicio,
  el entrenador puede quitarla con `"fallo_tecnico": false`.
- **El primer mensaje semanal con la v88 es el que hay que mirar con lupa**: los rangos pasarán de
  8-10 a 8-13 o similares en varios ejercicios. Es lo esperado, no un error.

## v87: revisión previa del día — el entrenador te mira al llegar

### El hueco que cubre
El plan se genera una vez por semana, **antes** de las sesiones que lo componen. Cuando el miércoles
repites un patrón que hiciste el lunes, la carga del miércoles se fijó sin conocer el resultado del
lunes. Es un hueco estructural, no un fallo puntual, y es lo que un entrenador presencial corrige al
verte llegar: «hoy lo dejamos así» o «hoy puedes con más».

### Cómo funciona
Al pulsar **▶ Empezar** (en Hoy o en la pantalla Sesión) aparece antes una pantalla previa:
1. **¿Cómo llegas hoy?** Bien / Normal / Cansado, y si notas alguna molestia ahora (zona y si es
   articular o agujetas). Antes esto solo se preguntaba *después* de entrenar, cuando ya no servía
   para decidir nada.
2. **Revisión con reglas locales** (`ajustesDelDia`), ejercicio por ejercicio, contra lo último
   registrado de ese mismo ejercicio:
   - **Subir un escalón**: tope del rango en todas las series, menos de la mitad al límite, y hoy
     pautada esa carga o menos. Solo si hay esfuerzo marcado: sin ese dato no se arriesga.
   - **Consolidar**: la mitad o más al límite, o repeticiones claramente por debajo, y hoy pautada
     MÁS carga → se mantiene la que se hizo.
   - **Bajar un escalón**: misma carga y lejos del rango.
   - **Molestia articular** hoy o registrada en las últimas 72 h en una zona que el ejercicio carga →
     una serie menos y un escalón menos. Agujetas → aviso, no se retira el patrón.
   - **Cansado** → una serie menos (nunca por debajo de 2), RIR +1, y **no se sube carga** aunque
     los datos den margen.
   - **Mismo grupo trabajado ayer** → aviso.
3. **Tú decides**: cada propuesta con su motivo en una frase, marcada por defecto, y la desmarcas si
   no la quieres. «Aplicar lo marcado y empezar» o «Empezar sin cambios».

### Revisión con Claude, por copiar y pegar (sin API)
Para lo que las reglas no cubren bien —una molestia que se repite, un día raro—:
**📋 Copiar revisión para Claude** genera un mensaje con cómo llegas, la sesión prevista, lo último
de cada ejercicio con esfuerzo por serie y referencia de unidades, los últimos 7 días, la propuesta
de las reglas para que la valore, y los límites del ajuste. Pides respuesta en JSON y la pegas en
**📥 Leer respuesta de Claude**. Pasa por los mismos límites: las series se recortan a ±1, los
ejercicios que no están en la sesión se ignoran, y se avisa si propone un peso que no tienes.
Tolera las comillas tipográficas de iOS (`looseJSON`).

### Límites, a propósito
- **Ajustes acotados**: ±1 escalón de carga, ±1 serie, RIR +1. Corrigen el día, no replanifican la
  semana; si hace falta replanificar, se le pide a Claude que lo diga.
- **Los marcadores de Apple Salud no intervienen**: son medias mensuales, demasiado lentas para
  decidir una sesión concreta.
- **Los umbrales son convenciones de práctica, no puntos de corte validados.** «La mitad o más al
  límite» es coherente con la regla de la v85, pero ningún estudio fija ese número.
- **Una revisión por día**: si ya se revisó hoy, Empezar va directo a la sesión.
- **Cero llamadas a la API.** La convención se mantiene.

### Trazabilidad
- Cada ejercicio ajustado guarda el original en `_preAjuste` (reversible).
- La sesión guarda `ajusteDia`: cómo llegabas, molestia, fuente (reglas o Claude), análisis,
  **lo aplicado y lo rechazado**. Viaja al historial al registrar.
- El mensaje semanal lo recibe en cada línea del historial, con una regla: si los ajustes se repiten
  en el mismo sentido, la planificación semanal va desajustada y debe corregirla; si rechazaste uno y
  la sesión fue bien, que pese tu criterio.
- En CUMPLIMIENTO REAL, un ejercicio ajustado muestra también el plan semanal original.

### Validación
- **318 comprobaciones en verde, 0 fallos**, en cinco zonas horarias (`test-v87.js`): 64 nuevas.
- Playwright a 375×812: la pantalla se pinta sin errores JS ni desbordamiento lateral, el indicador
  de scroll aparece, y «Aplicar lo marcado y empezar» arranca la sesión con los cambios.
- Un fallo de lógica encontrado en esa prueba visual y corregido antes de entregar: con «cansado» y
  margen de subida, las reglas proponían a la vez **subir la carga y quitar una serie**. Contradictorio;
  ahora el día cansado nunca sube.
- El indicador de scroll decía «queda técnica y avisos por leer» también en esta pantalla, donde no
  hay técnica. Ahora dice «hay más abajo».
- **Pendiente en el iPhone**: pantalla nueva con casillas, botones de selección y un área de texto
  donde se abre el teclado. Es exactamente el tipo de elemento que ya dio problemas en la v76.
- El botón «Aplicar» queda bajo la lista: con tres propuestas hay que desplazar (el indicador lo
  señala). Aceptable para un uso diario; si molesta, se sube arriba.

## v86: lo que arregló la v85 no se veía en ninguna pantalla

Reportado tras entrenar con la v85: el registro de la sesión se ve exactamente igual que antes.
**Es correcto, y el fallo es de la v85.** Aquella versión arregló lo que VIAJA al entrenador —el
esfuerzo serie a serie y la referencia de unidades— y no tocó ni una línea de lo que se ve en
pantalla. El dato estaba bien guardado y bien enviado, y seguía sin aparecer donde se mira.

En concreto, tres sitios seguían mostrando lo de siempre:
- El resumen **«🏋 Esto es lo que se guardará en tu historial»** al cerrar la sesión, que seguía
  colapsando el ejercicio entero en una etiqueta (`esfResumen`), que es exactamente lo que se había
  señalado como problema.
- La **plantilla de notas**, con el mismo resumen agregado y sin unidades.
- La **lista del historial** en Progreso.

Ninguno mostraba nunca a qué se refieren los kilos ni las repeticiones.

### Cambios
- Nueva `fmtSerieUna()` / `fmtSetsDetalladas()`: cada serie con su carga, sus repeticiones y **su**
  esfuerzo — `16 kg × 10 (fácil) · 16 kg × 10 (justo) · 16 kg × 10 (al límite)`.
- El resumen al registrar muestra, por ejercicio, la línea de **pautado** (`18 kg por mancuerna (una
  en cada mano) · reps pautadas 10-12 por pierna`) encima de las series.
- Nueva `refSetsCon()`: si la sesión se registró antes de la v85 y no tiene `pesoRef`, la referencia
  se toma del ejercicio de la sesión. Así también funciona con lo ya guardado.
- Misma información en la plantilla de notas y en la lista del historial.
- El «Última vez» del reproductor muestra también el esfuerzo de cada serie.

### Validación
- **254 comprobaciones en verde, 0 fallos**, en cinco zonas horarias.
- **Contraste con la v85: 14 fallos**, todos de visibilidad.
- Comprobado con un registro SIN `pesoRef` (anterior a la v85): la referencia se recupera igualmente.

## v85: el esfuerzo llegaba resumido y los kilos llegaban sin unidad

Dos dudas planteadas desde el uso, ambas confirmadas leyendo el código. Las dos eran pérdida de
información entre lo que se registra y lo que lee el entrenador.

### 1 · El esfuerzo se marcaba serie a serie y llegaba como una etiqueta por ejercicio
Lo que se guarda en localStorage **sí es serie a serie**: cada objeto de serie lleva su `esf`. Eso
nunca se perdió. Lo que se perdía era en el camino al mensaje: tanto `complianceFor()` como la línea
del historial pasaban por `esfResumen()`, que colapsa todo el ejercicio en una sola palabra con esta
regla: si alguna serie fue al límite, el ejercicio entero es «al límite».

Consecuencia: **«fácil, fácil, fácil, al límite» y «al límite × 4» llegaban idénticos.** Son
situaciones opuestas. La primera es una progresión sana —que cueste la última serie es lo esperable
en una serie bien puesta—; la segunda dice que la carga está pasada. Con la regla de la v80, la
primera bloqueaba la subida igual que la segunda, y eso explica que tantos ejercicios aparezcan
semana tras semana como «consolidar, no subir».

- Nueva `esfDetalle()`: el mensaje recibe `esfuerzo por serie: s1 fácil, s2 fácil, s3 justo, s4 al
  límite`. Las series sin marcar se declaran como tal en vez de desaparecer.
- La decisión de progresión ya no la vuelca una sola serie: se cuenta cuántas fueron al límite. La
  mitad o más → consolidar. Menos de la mitad → subir al siguiente escalón, diciendo cuántas fueron.
- El mensaje le explica que lo lea como una curva, no como una etiqueta.
- `esfResumen()` se queda para la interfaz, donde una línea por ejercicio sí tiene sentido.
- Sin esfuerzo marcado, el comportamiento es el de siempre (probado).

### 2 · Los kilos y las repeticiones viajaban sin decir a qué se refieren
La app guarda **números pelados**: `{kg:16, reps:'10'}`. No modela «por mancuerna» frente a «en
total», ni «por pierna» frente a «entre las dos». Ese significado vive solo en el texto pautado
(`peso` y `reps`), que el mensaje obliga a escribir sin ambigüedad.
- En el bloque CUMPLIMIENTO REAL no había problema: lo pautado y lo realizado van juntos en la misma
  línea, así que «16 kg × 10» se interpreta con su «@ 16 kg por mancuerna … 4×8-10 por pierna».
- En el bloque HISTORIAL **sí lo había**: «CARGAS REALES serie a serie: Sentadilla búlgara 16 kg ×
  10, 10, 10, 10» aparecía sin ninguna referencia. El historial cubre ~4 semanas y el cumplimiento
  solo 3, así que en la parte más antigua el entrenador tenía que adivinar. Con una zancada inversa,
  10 repeticiones significan cosas distintas y la diferencia es del 100% del volumen.

- Al registrar una serie se guarda ahora `pesoRef` y `repsRef` con el texto pautado del ejercicio.
- La línea del historial lo lleva delante: `Zancada inversa [pautado: 18 kg por mancuerna (una en
  cada mano) · reps pautadas 10-12 por pierna] 18 kg × 12, 12, 12`.
- Nuevo aviso en el mensaje: los números no tienen unidad implícita, se interpretan con el campo
  «pautado», y si en algún ejercicio falta, que lo pregunte en «meta» en vez de suponer.

Las observaciones escritas a mano **sí llegaban y siguen llegando**, en el campo de notas, palabra
por palabra. Lo que no había era una referencia estructurada que no dependiera de escribirla cada
semana.

### Validación
- **241 comprobaciones en verde, 0 fallos**, en cinco zonas horarias.
- **Contraste con la v84: 4 fallos**, incluidos los dos comportamientos concretos: el esfuerzo de
  cada serie no llegaba, y una sola serie al límite bloqueaba la subida.
- **Solo aplica a lo que se registre a partir de ahora**: las sesiones ya guardadas no tienen
  `pesoRef` ni `repsRef`. El aviso del mensaje cubre ese caso pidiéndole que no suponga.

## v84: el texto no se cortaba en pantalla, se cortaba AL GUARDAR

Reportado: en Progreso y en la explicación de cada día del calendario el texto sale cortado o con
puntos suspensivos. Medido con Playwright a 375×812: **no era un problema de que no cupiera.** El
texto llegaba entero de Claude y la app lo recortaba antes de escribirlo en localStorage. Lo que
sobraba no estaba oculto: había dejado de existir.

### Medición sobre la v83
Con una explicación de día de 451 caracteres y una recomendación de cardio de 364:
- `meta` del día guardado: **140 de 451 caracteres**, terminado en «…».
- `meta` del día libre (la recomendación de cardio): **141 de 364**.
- El análisis de Progreso contenía un recorte.
- La descripción de un ejercicio de 850 caracteres se guardaba en 601.

### Por qué apareció ahora
Los límites eran razonables cuando se fijaron. La v80 amplió mucho lo que se le pide al entrenador:
la recomendación de cardio ahora lleva zonas, rangos de pulsaciones, minutos aeróbicos semanales y la
comparación con el mínimo de salud; `mesociclo.justificacion` es donde argumenta por qué contradice
una preferencia y por qué toca bajar volumen. Se ampliaron las peticiones y no los límites de
guardado, así que **cuanto mejor respondía el entrenador, más se le cortaba**.

### Límites nuevos
| Campo | Antes | Ahora |
|---|---|---|
| `meta` (explicación del día en el calendario) | 140 | 500 |
| `meta` del día libre (recomendación de cardio) | 140 | 500 |
| `recomendacion_cardio` en Progreso | 300 | 1200 |
| `mesociclo.justificacion` en Progreso | 600 | 1200 |
| `justificacion` en la memoria del entrenador | 300 | 700 |
| `analisis_progreso` en la memoria del entrenador | 400 | 900 |
| `descripcion` de cada ejercicio | 600 | 1000 |
| `calentamiento` (ahora lleva aproximaciones) | 600 | 900 |
| `vuelta_calma` | 600 | 700 |
| `nota` de nutrición | 600 | 900 |

`meta` pasa además de `cleanStr` a `cleanMulti`: conserva los saltos de línea, porque ya no es una
frase suelta.

### Dos huecos de saneado
`errores` y `nota_progresion` **no pasaban por ningún saneador**: entraban en el estado tal cual
llegaban del JSON. No era explotable —el escapado se aplica al pintar, con `esc()`— pero rompía la
regla de la casa de sanear todo lo que entra. Ahora los errores se limitan a 6 por ejercicio y 220
caracteres cada uno, y `nota_progresion` a 500.

### Historial: los recortes ahora se abren
En la lista de sesiones, las notas se cortaban a 70 caracteres y las cargas a 90, con «…» y sin forma
de ver el resto: el dato estaba guardado entero pero era inalcanzable. Nueva `recorteExpandible()`
con **ver más / ver menos**. Las cargas del historial muestran además el esfuerzo.

### Validación
- **220 comprobaciones en verde, 0 fallos**, en cinco zonas horarias.
- **Contraste con la v83: 12 fallos.**
- Medición con Playwright repetida tras el cambio: los 451 caracteres se guardan y se pintan
  enteros, sin «…» y sin recorte de CSS en el calendario.
- Regresión de la v82 comprobada: siguen los 3 errores en el reproductor y el indicador de scroll.
- **Ojo con lo ya guardado**: los planes aplicados antes de la v84 conservan el texto recortado. Es
  irrecuperable, se perdió al guardarse. Se corrige solo al generar la semana siguiente.

## v83: los dos huecos que dejó la v80 en el bucle de datos

Reportado desde el uso: dos de las mejoras de la v80 estaban escritas en el mensaje a Claude pero no
tenían la contraparte en la app, así que no se podían usar.

### 1 · El orden fuerza / carrera se recomendaba y no se podía registrar
Desde la v80 el entrenador dice, en los días que llevan fuerza breve y carrera, si la fuerza va
ANTES o DESPUÉS y con cuánta separación. **No había ningún sitio donde anotar lo que se hizo de
verdad**, así que la recomendación se emitía al vacío: no había forma de comprobar si funcionó ni de
corregirla. Un consejo que nunca se contrasta no es coaching, es una frase.
- Nuevo selector en la hoja de registro: **Solo esto / Esto fue ANTES / Esto fue DESPUÉS**, más un
  campo opcional de horas de separación. Se guarda en `log.orden` y `log.sepH`.
- Aparece **solo en los días que pueden llevar las dos cosas** (días de fuerza breve, o días donde ya
  hay registrada otra actividad). En un día normal no estorba.
- «Solo esto» viene marcado por defecto y no ensucia el registro: si no hay dos actividades, no se
  guarda nada.
- Viaja al mensaje dentro de cada línea del historial, con una regla nueva: contrastar lo hecho con
  lo recomendado la semana anterior, mantener lo que funcionó, corregir lo que no, y **pedirlo
  expresamente si falta el dato en vez de suponerlo**.

### 2 · El esfuerzo por serie se anotaba y luego desaparecía de la vista
El esfuerzo (fácil / justo / al límite) se guarda con cada serie desde la v80 y sí llega al
historial y al mensaje —eso funcionaba—, pero **en ningún momento del registro de la sesión se
mostraba**. La plantilla de «＋ Cargas reales» volcaba en las notas `16 kg × 12, 11` sin el esfuerzo.
Resultado práctico: no había forma de saber si se había guardado.

Y había un problema de fondo peor: **dos versiones de las cargas conviviendo sin decir cuál manda.**
Las series del reproductor (`sess.sets`) y el texto libre de las notas. La app invitaba a «corregir
si hiciste algo distinto» en un texto que **no se lee para nada**: `complianceFor()` solo mira
`sess.sets`. Corregir ahí no cambiaba ninguna decisión de progresión.
- Bloque nuevo y no editable al abrir el registro: **«🏋 Esto es lo que se guardará en tu
  historial»**, con las series y el esfuerzo de cada ejercicio, y «sin esfuerzo marcado» cuando falta.
- Dice explícitamente qué prevalece: son las series de la sesión guiada las que usa el entrenador; las
  notas son contexto y no las sustituyen.
- La plantilla de notas incluye ahora el esfuerzo y su cabecera avisa de que es una **copia**, no la
  fuente.

### Validación
- **205 comprobaciones en verde, 0 fallos**, en cinco zonas horarias.
- **Contraste con la v82: 16 fallos**, todos en los dos bloques nuevos.
- Comprobado el recorrido completo: marcar el orden → guardar → persistir en localStorage → aparecer
  en el mensaje; y anotar esfuerzo → verlo en el resumen → guardarlo → que llegue al mensaje.
- **Pendiente en dispositivo**: el selector de orden son tres botones nuevos en la hoja de registro,
  que es donde se abre el teclado. Requiere prueba en el iPhone.

## v82: la técnica y los avisos ya se leen enteros en la sesión guiada

Reportado desde el uso: en las pantallas donde se explican los ejercicios no se lee todo el texto.
Medido con Playwright (Chromium, iPhone 12 mini, 375×812, Europe/Madrid) sobre un ejercicio con la
descripción y los tres errores que devuelve Claude de verdad.

### Lo que dio la medición
- **Pantalla Sesión: correcta.** Cero elementos con contenido recortado por CSS, las cinco viñetas de
  «errores a evitar» visibles. El problema no estaba ahí.
- **Reproductor: se pintaba UN SOLO error.** `renderPlayer()` hacía `errs[0].toLowerCase()` tanto en
  la pantalla de trabajo como en la vista previa del descanso. Al entrenador se le piden 2-3 errores
  por ejercicio: **dos de cada tres avisos no llegaban nunca a la pantalla.** No era un recorte
  visual, era que no se pintaban.
- **`musculos` y `nota_progresion` no se mostraban en ningún momento** de la sesión guiada, aunque
  vienen en el plan y sí se ven en la pantalla Sesión.
- **319 px de contenido por debajo del corte** con la fuente normal (`scrollHeight` 854 frente a
  `clientHeight` 535) y ninguna señal de que hubiera más: el reproductor parece una tarjeta centrada
  y nada invita a deslizar.
- **Con la fuente ampliada, el botón principal se salía de la pantalla**: «✓ Serie completada» a
  824 px en un alto de 812 con escala 1,35.

### Lo que se ha cambiado
- Nueva `fichaTecnica()`, usada por la pantalla de trabajo y por la vista previa del descanso:
  **cómo se hace** (descripción completa), **músculos**, **progresión** y **todos los errores** en
  lista, con el número entre paréntesis para que se vea si falta alguno.
- Indicador `▼ Desliza: queda técnica y avisos por leer` al pie del reproductor. Aparece solo cuando
  de verdad queda contenido debajo (más de 24 px), se recalcula al desplazar y al girar el móvil, y
  al tocarlo baja un 80% de pantalla.
- Todos los pintados del cuerpo del reproductor pasan ahora por `plPaint()`, que además devuelve el
  scroll arriba en cada cambio de pantalla y recalcula el indicador. Eran cinco sitios distintos
  escribiendo `innerHTML` por su cuenta.
- La figura del ejercicio se encoge al ampliar la fuente (170→142→118 px), para que el botón de
  serie completada no se vaya fuera.

### Validación
- **184 comprobaciones en verde, 0 fallos**, en cinco zonas horarias.
- **Contraste con la v81: 14 fallos**, todos en el bloque nuevo.
- Medición con Playwright repetida tras el cambio: 3 de 3 errores en pantalla, músculos y progresión
  presentes, indicador visible con el texto correcto.
- Comprobado que la pantalla de fin de sesión, que también pasa por `plPaint()`, se sigue pintando.
- **Pendiente en dispositivo**: el indicador y el encogido de la figura no se han visto en un iPhone
  real. Chromium a 375×812 no es Safari en iOS.

## v81: las alternativas de ejercicio dejan de ser incongruentes

Tres defectos en el sustituto de ejercicios de la pantalla Sesión, reportados desde el uso real:
proponía ejercicios con material que no se tiene, proponía otro grupo muscular sin decirlo, y
arrastraba la carga en kilos del ejercicio anterior.

### 1 · Las alternativas curadas no miraban el material
La tabla `ALT` no tenía campo de equipo: **ninguna** de sus once entradas declaraba con qué material
se hace. Así que a quien solo tiene peso corporal se le ofrecía «Press con mancuernas» como
alternativa al press de banca, y «Jalón con banda» a quien no tiene banda ni anclaje.
- Cada alternativa declara ahora su `eq` y, cuando procede, `anc:true` (necesita punto de anclaje).
- `altsFor()` filtra por `equipSet()` y por `S.bandAnchor`; si no queda ninguna viable, el bloque de
  alternativas no se pinta en vez de ofrecer cosas imposibles.
- De paso se han añadido las que faltaban para cubrir los huecos que dejaba el filtro: «Puente de
  glúteo» sin material para el peso muerto, «Sentadilla a caja» sin material para la zancada, y
  «Remo sentado con banda» (sin anclaje) para las dominadas.

### 2 · El buscador mezclaba grupos musculares
`compatibleExercises()` filtraba solo por PATRÓN, y el patrón es grueso: dentro de `pierna` caben
cuádriceps, isquios, glúteos y gemelos. Como alternativa a una sentadilla goblet aparecían, en orden
alfabético, «Curl femoral con banda» o «Elevación de talones» — otro grupo muscular por completo. Y
como no miraba el resto de la sesión, proponía justo lo que ya se entrenaba en otro ejercicio del
mismo día.
- Nuevo clasificador `muscleGroup()`: deduce el grupo PRINCIPAL del texto de músculos recorriéndolo
  por partes en orden, de modo que «Cuádriceps, glúteos» es cuádriceps y no glúteo. Funciona igual
  con lo que escribe Claude en `musculos` que con la base `EXDB`.
- El desplegable va en dos `optgroup`: **«Mismo grupo muscular (X)»** primero y **«Otro grupo
  muscular · cambia lo que entrenas»** después, con el grupo escrito en cada opción. No se ocultan:
  se etiquetan, que es distinto.
- Los ejercicios ya presentes en la sesión se excluyen; los que trabajan un grupo que YA se entrena
  ese día se marcan «(ya lo trabajas hoy)» y bajan en el orden.
- El contador del botón pasa a mostrar los del mismo grupo, no el total.

### 3 · La carga en kilos se arrastraba al ejercicio nuevo
Al cambiar «Press de banca · 40 kg en total incluida la barra» por «Flexiones», el ejercicio se
quedaba con los 40 kg. Nueva `pesoTrasCambio()`: a peso corporal pone «solo peso corporal»; a banda,
«banda con la tensión que te deje el RIR pautado»; si el ejercicio nuevo no admite carga externa y el
texto traía kilos, pide ajustar. Con mancuernas o barra se respeta lo que hubiera.
- `_orig` guarda ahora también `peso` y `p`, de modo que volver al ejercicio original **restaura la
  carga original**, no una inventada.
- `swapExercise()` actualizaba nombre, descripción y músculos pero **no el patrón**: se quedaba con
  el del ejercicio anterior, lo que falseaba la figura y la siguiente búsqueda de compatibles.
  Corregido.

### Corrección del arnés
El resumen de resultados estaba escrito ANTES de los bloques añadidos en la v80, así que las seis
comprobaciones del reproductor se ejecutaban pero **no se contaban ni se reportaban**. El total real
de la v80 eran 132, no 126. Movido al final; ahora ningún bloque puede quedar fuera del recuento.

### Validación
- **169 comprobaciones en verde, 0 fallos**, en Europe/Madrid, UTC, America/Santiago,
  Australia/Sydney y Pacific/Kiritimati (`test-v81.js`).
- **Contraste con la v80**: 5 fallos, uno por cada defecto corregido — ofrece press con mancuernas
  sin tener mancuernas, repite un ejercicio ya presente en la sesión, encabeza la lista con otro
  grupo muscular y arrastra los 40 kg a unas flexiones.
- 33 comprobaciones nuevas: clasificador de grupo muscular caso a caso, filtrado por material con y
  sin anclaje de banda, exclusión de duplicados de sesión, orden por grupo, marcado de «ya lo
  trabajas hoy», ajuste de carga en las cuatro combinaciones, swap real sobre la agenda e ida y
  vuelta al ejercicio original conservando la carga.
- `node --check` y etiquetas balanceadas, incluidos los `optgroup` nuevos.
- **NO validado en navegador**: los `optgroup` dentro del `<select>` son maquetación nueva. jsdom
  confirma que se generan; no confirma cómo los pinta Safari en iOS, que usa su propio selector
  nativo. Conviene mirarlo en el móvil.

## v80: auditoría del contenido — el entrenador recupera el criterio profesional

Esta versión no arregla un fallo aislado: es el resultado de auditar QUÉ le pide la app a Claude y
qué comprueba de lo que Claude devuelve. El diagnóstico fue que el mensaje ya mandaba muchos datos
—cargas reales serie a serie, volumen por grupo, fatiga, marcadores, memoria de decisiones— pero
subordinaba el criterio del entrenador a las preferencias del usuario en tres puntos, y que la
validación del JSON era sintáctica: miraba que los campos existieran, no que el plan fuese bueno.

### 1 · La descarga estaba prohibida por contrato (y era incoherente)
El mensaje decía dos veces «NO programes semanas de descarga», en absoluto. El problema es que
confundía **descarga** con **no entrenar**: una descarga es una semana de entrenamiento con los
mismos días y la misma carga, pero menos series. Peor: en la misma frase se le pedía el mecanismo
—«reduce volumen o aleja del fallo»— mientras se le prohibía el nombre. Instrucciones contradictorias.
- Ahora: **nunca** una semana de descanso (se entrena todas las semanas, sin excepción), pero sí
  puede —y debe, si está indicado— una **semana de VOLUMEN REDUCIDO**: mismos días y patrones, carga
  igual o algo menor, 40-50% menos series, RIR 3-4.
- Con indicaciones concretas, no a ojo: fatiga alta sostenida 2+ semanas, 1RM estimado plano o a la
  baja 3+ semanas en varios ejercicios, molestia ARTICULAR repetida en la misma zona, o FC en reposo
  al alza / sueño por debajo de ~7 h de forma mantenida.
- Honestidad sobre la evidencia: no hay ensayos sólidos que demuestren que las descargas
  planificadas mejoren resultados a largo plazo, y el ACSM 2026 dice que la periodización compleja
  no es imprescindible en el adulto sano. Quitar la descarga fija cada 4 semanas (v27) fue correcto;
  prohibirla en absoluto era el error simétrico. Lo que se recupera es la HERRAMIENTA, no un
  calendario.
- Nuevo bloque **AUTORIDAD DE ENTRENADOR**: se le ordena expresamente contradecir al usuario, con
  argumentos, cuando una preferencia vaya contra el progreso o contra la prevención de lesiones, y
  explicar en `mesociclo.justificacion` qué se gana y cuándo se vuelve a subir.

### 2 · La nota libre del usuario pisaba las lesiones
`noteForPrompt()` decía que las instrucciones adicionales «tienen prioridad sobre las preferencias
generales; si algo contradice al resto del mensaje, haz caso a esto». «El resto del mensaje» incluía
el bloque de LIMITACIONES/LESIONES, la fatiga y los marcadores. Una nota del tipo «esta semana
quiero sentadillas pesadas todos los días» tenía, formalmente, prioridad sobre una lesión declarada.
Era el fallo de gobernanza más serio del prompt.
- Ahora la prioridad está ACOTADA: manda sobre preferencias (estilo, material, reparto de días,
  elección de ejercicios) y NO sobre limitaciones, dolor registrado, fatiga, marcadores ni seguridad.
  Si choca, debe sustituir por la alternativa segura más cercana y decir en `meta` qué se pidió, por
  qué no le parece buena idea y qué ha puesto en su lugar.

### 3 · «Cuerpo entero» estaba fijado en el código
El mensaje decía literalmente `Días de fuerza COMPLETA (~45 min, cuerpo entero)`. Con 2-3 días es lo
mejor; con 5-6 obliga a tocar todos los grupos cinco veces por semana y cierra la puerta a
superior/inferior o empuje-tirón. Además solo se mandaban los CÓDIGOS de día, así que Claude no
podía ver que L-M-X eran tres días seguidos.
- La estructura la decide ahora Claude y la justifica. Con ≤3 días completos, cuerpo entero.
- Los días van con FECHA (`L (Lunes 17/8)`), con instrucción de dejar ~48 h entre estímulos fuertes
  del mismo grupo cuando haya días consecutivos.

### 4 · Nadie comprobaba que la sesión cupiera en el tiempo
El mensaje decía «~45 min» y ahí acababa. Seis ejercicios × 4 series × 90 s de descanso son 65-70
minutos reales. `validatePlan()` no miraba la duración.
- Nueva `estimateSessionMin()`: calentamiento (6 min) + Σ(series × (duración de la serie +
  descanso)), a ~3,5 s por repetición; los ejercicios por tiempo («40s») usan sus segundos y los
  bloques AMRAP/EMOM/circuito su duración o sus rondas.
- La MISMA aritmética se le pide a Claude en el mensaje, para que el aviso y la instrucción hablen
  del mismo número.
- La vista previa muestra `~N min` por día, en rojo si se pasa, y se genera un aviso por encima del
  110% del tiempo declarado (20 min en los días breves). Los avisos NO bloquean: siguen alimentando
  el botón de «copiar petición de corrección» que ya existía.

### 5 · «Llegó al tope del rango» era ambiguo (esfuerzo real por serie)
`complianceFor()` decidía subir carga con kg×reps. Pero 12 repeticiones a RIR 3 y 12 repeticiones
arrastrándose al fallo piden decisiones OPUESTAS, y el entrenador no podía distinguirlas.
- En el reproductor, junto a kg y repeticiones, tres botones anchos: **😌 Fácil / 💪 Justo /
  🔥 Al límite**. En el idioma del que entrena, no en RIR (que hay que traducir a mitad de serie).
  Se prellena con lo marcado en la serie anterior del mismo ejercicio y se puede deseleccionar.
- Se guarda en cada serie (`esf`) y viaja al mensaje, tanto en CUMPLIMIENTO REAL como en las cargas
  reales del historial.
- Cambia la conclusión: «tope del rango pero series al límite → consolidar esta carga, no subir
  todavía»; «dentro del rango y con margen de sobra → puedes subir». Y una regla explícita en las
  reglas de adaptación.
- Es OPCIONAL: sin esfuerzo marcado, el comportamiento es idéntico al de la v79 (probado).

### 6 · Comprobaciones de ENTRENADOR, no de sintaxis (`coachingChecks`)
La validación anterior comprobaba `nombre`, `series`, `reps` y `dia_codigo`, y dos casos de material
por expresión regular. No comprobaba NADA de lo que el propio mensaje exige. Añadido, todo como
avisos:
- Tren inferior por debajo del 28% de los ejercicios de la semana (el mensaje pide un tercio).
- Desequilibrio empuje/tirón, con el campo nuevo `patron`. No se infiere del nombre: adivinarlo daría
  avisos falsos, que es peor que no avisar. Si ningún ejercicio trae `patron`, se dice que no se ha
  podido comprobar.
- Carga ambigua: `"20 kg"` sin aclarar si es por mancuerna, en cada mano o en total — justo lo que el
  mensaje pide evitar y antes solo se avisaba si el campo faltaba del todo.
- Material inexistente: kettlebells y máquinas/poleas, además de dominadas y barra.
- Duración estimada (punto 4), también en las sesiones sueltas (`validateSession`).

### 7 · Variables que un entrenador considera y no llegaban
- **Patrones de movimiento**: cubrir empuje/tirón horizontal y vertical, dominante de rodilla y de
  cadera, core anti-extensión y anti-rotación y transporte cargado. El tirón nunca por debajo de la
  mitad del empuje. Campo `patron` nuevo en el esquema JSON (saneado en `cleanEx`).
- **Series de aproximación**: el calentamiento era una cadena libre y la sesión guiada arrancaba en
  frío con la carga de trabajo. Ahora se piden aproximaciones concretas del primer básico pesado.
- **Orden dentro de la sesión**: básicos y lo técnico primero; unilateral tras bilateral; nunca al
  final el ejercicio en el que se espera progresar. El motor offline ya lo hacía; el mensaje no lo
  pedía.
- **Concurrencia**: en los días de fuerza breve, si la fuerza va antes o después de la carrera y con
  cuánta separación (por defecto, 6 h o más).
- **Edad ≥55**: trabajo de potencia, equilibrio monopodal e impacto suave. La edad solo se usaba para
  la FCmáx de Tanaka.
- **Sexo**: se enviaba y ninguna regla lo usaba. Se le dice explícitamente que NO programe por fases
  del ciclo menstrual —la evidencia es demasiado débil e inconsistente para prescribir así— y que
  autorregule por síntomas, sin rebajar la exigencia por el sexo.
- **Mínimo aeróbico de salud**: sumar los minutos aeróbicos de la semana y compararlos con 150-300
  min moderados (o 75-150 vigorosos), diciéndolo aunque no se le pregunte.

### 8 · Nutrición: se cierra el bucle, sin fingir precisión
El menú se generaba sin saber nada de lo que el usuario come, y las calorías no se ataban nunca al
peso observado (la serie de peso se mandaba, pero ninguna regla la usaba para ajustar).
- Tarjeta nueva en Perfil: **🍽️ Alimentación**, con alergias, intolerancias y preferencias
  (`profile.dietaNota`). Si está vacía se dice explícitamente en vez de suponer.
- Regla de ajuste con ritmos de referencia: pérdida 0,25-0,5% del peso corporal por semana, ganancia
  0,2-0,3%, mantenimiento estable. Si el ritmo real se aparta 2-3 semanas, mover el rango ~10% y
  DECIRLO. Si no hay pesos suficientes, decirlo en vez de tocar calorías a ciegas.
- Honestidad: la app NO registra la ingesta, así que el menú es una propuesta orientativa y se pide
  presentarlo con esas palabras. **No se ha añadido registro de comidas**: era mucha superficie nueva
  para un dato que el usuario no va a introducir a diario, y prometerlo sin cumplirlo es peor.

### 9 · La nota semanal no se guardaba (pérdida silenciosa de datos)
`userNoteFrom('week-note')` leía el `<textarea>` y el valor NO se escribía en `S` en ningún sitio. Si
iOS descartaba la PWA en segundo plano o entraba una versión nueva del service worker, la
instrucción desaparecía sin avisar y el mensaje salía sin ella.
- Ahora se persiste (`S.weekNote`) mientras se escribe, con 800 ms de retardo para no machacar
  localStorage en cada tecla, y también al salir del campo; se repinta al cargar el perfil y
  `userNoteFrom()` recurre al estado si el campo aún está vacío.

### 10 · Coherencia entre los dos entrenadores
`GOALS.fuerza.rir` era `2-3` mientras el bloque de evidencia dice que en fuerza se puede dejar más
margen (RIR 3-4). El motor offline y Claude daban consejos distintos sobre lo mismo: alineado a 3-4.
También se ha reescrito el texto de la tarjeta de Mesociclo, que decía «Sin descarga programada».

### Validación
- **126 comprobaciones en verde, 0 fallos**, en Europe/Madrid, UTC, America/Santiago,
  Australia/Sydney y Pacific/Kiritimati (`test-v80.js`, jsdom con DOM real).
- Persistencia campo a campo con estado de usuario veterano: intacta. `weekPlans` y `earnedBadges` se
  comprueban como datos DERIVADOS (la app añade la foto de la semana en curso y recalcula insignias
  desde el historial): lo que se verifica es que no borran lo anterior.
- Aplicar un plan sigue conservando las cargas anotadas (regresión v74), el historial y el peso.
- **Contraste con la v79**: el mismo arnés da 44 fallos sobre la versión anterior, exactamente en lo
  corregido.
- Regresiones cubiertas: bloques AMRAP/circuito y su `descanso_rondas_seg` (v79), `looseJSON` con
  comillas tipográficas (v72), fechas locales y `daysBetween` en el cambio de hora, ausencia de
  llamadas a `api.anthropic.com`, motor offline vivo.
- `node --check` sobre el script y etiquetas balanceadas.
- **NO validado en navegador**: los botones de esfuerzo son maquetación nueva dentro del reproductor.
  jsdom confirma que se pintan, que el estado alterna y que la serie se guarda con su esfuerzo; NO
  confirma cómo se ven en un iPhone con el teclado abierto. Requiere Playwright o prueba en el
  dispositivo antes de darlo por bueno.

## v79: los dos descansos que faltaban en los circuitos
- ORIGEN: uso real. El circuito mostraba el tiempo total, pero la cuenta atrás de descanso solo
  aparecía al terminar TODAS las rondas, no al cerrar cada una. Y el descanso del ejercicio anterior
  al bloque no se veía: se pasaba directo a la portada del circuito, aunque los pitidos del final
  sonaban igual.

### 1 · Descanso ENTRE rondas (no existía)
`blockRound()` sumaba la vuelta y volvía a pintar la misma pantalla: el único descanso del circuito
era el de después del bloque. En un circuito metabólico el descanso entre vueltas es parte de la
prescripción, no un extra. Ahora al cerrar una ronda aparece **DESCANSO ENTRE RONDAS** con su cuenta
atrás, cuántas vueltas quedan y la lista de movimientos para repasar, y al agotarse vuelve solo a la
ronda siguiente. Se puede saltar. La última ronda no abre descanso: cierra el bloque, como antes.
- Duración: campo nuevo `descanso_rondas_seg`, documentado en el prompt para que Claude lo prescriba
  (45-90 s según intensidad) y saneado como el resto. Si no viene, 60 s **diciéndolo**, con el mismo
  criterio que ya se aplica en el resto de la app.
- El cronómetro de tiempo total del bloque **sigue corriendo durante el descanso**, a propósito: mide
  la duración real del circuito, descansos incluidos, que es lo comparable de una semana a otra.
- No se pueden sumar rondas mientras se descansa, para no falsear el conteo con un toque accidental.

### 2 · El descanso ANTERIOR a un bloque era invisible
CAUSA: `renderPlayer()` comprobaba `isBlock()` ANTES que la fase. Al terminar el último ejercicio
normal, `beginRest()` avanzaba el índice, ponía la fase en «descanso» y pintaba… la portada del
bloque, porque el ejercicio ya apuntado era el bloque. La cuenta atrás corría por debajo, invisible:
de ahí que se oyeran los pitidos del final sin haber visto nunca el reloj. ARREGLO: la fase manda
sobre el tipo de ejercicio. Además la vista previa del descanso ahora sabe describir un bloque —un
bloque no tiene series ni repeticiones— y anuncia «Prepárate para el bloque» con su formato, rondas
y lista de movimientos.

- VALIDACIÓN: 383 comprobaciones en verde, 0 fallos, en Madrid, UTC y Sídney. Las 35 nuevas cubren:
  aparición del descanso al cerrar cada ronda con el valor declarado, conteo correcto de vueltas
  restantes, cronómetro total que no se detiene, bloqueo de rondas durante el descanso, fin
  automático y vuelta a la ronda siguiente, salto manual, que la última ronda cierre el bloque y
  conserve el descanso posterior de 120 s, caída a 60 s avisada cuando no viene declarado, que un
  AMRAP no abra descansos entre rondas por ir contra reloj, y el descanso previo al bloque con su
  reloj visible, su valor pautado, el anuncio del bloque y su vista previa sin series inventadas.
- CONTRASTE CON v78: el mismo arnés sobre la v78 se detiene en cuanto busca el salto del descanso
  entre rondas, porque esa función no existe allí.

## v78: con el teclado abierto solo existe una capa
- ORIGEN: seguía sin ser fino. Con el panel de actividad nueva abierto y el teclado desplegado
  asomaba una franja de la pantalla anterior justo encima del teclado, y al tocar ahí se desplazaba
  ESA pantalla en vez del panel. Además el desplazamiento dentro del panel daba tirones al escribir.
- CAUSA 1 (la franja): los overlays se anclaban en `top:0` de la ventana de DISEÑO. En iOS el
  teclado no encoge esa ventana: encoge y **desplaza hacia abajo** la ventana VISIBLE. El overlay
  se quedaba pegado arriba, más corto que la pantalla, y por debajo de su borde inferior quedaba a
  la vista —y al alcance del dedo— la pantalla anterior. El bloqueo de fondo de la v77 impedía que
  el documento se desplazara, pero no que esa franja existiera ni que capturase los toques.
  ARREGLO: se publica también el desplazamiento de la ventana visible (`--vvt`, de
  `visualViewport.offsetTop`) y tanto los paneles como el reproductor se anclan a él. Y `--kb`, el
  hueco real del teclado, pasa a descontarlo: antes se calculaba solo con la altura y se quedaba
  corto.
- CAUSA 2 (dos capas compitiendo): un panel inferior semitransparente tiene sentido para elegir algo
  de un vistazo, no para escribir. ARREGLO: mientras hay teclado, el panel ocupa **toda** la ventana
  visible con fondo opaco y sin esquinas redondeadas (`body.teclado-abierto`). Mientras se escribe
  no hay dos capas visibles: solo la de arriba. Al cerrarse el teclado vuelve a ser una hoja normal.
  La cabecera del panel se queda además fija arriba al desplazarse, para no perder de vista dónde
  estás ni cómo cerrar.
- CAUSA 3 (los tirones): el recolocado del campo enfocado usaba desplazamiento SUAVE y se repetía
  cuatro veces más una vez por cada cambio de la ventana visible; como el teclado dispara varios
  seguidos, se encadenaban animaciones que se pisaban entre sí. ARREGLO: reajuste instantáneo,
  agrupado (una sola vez por ráfaga), con margen de tolerancia —si el campo ya se ve entero no se
  toca nada— y desplazando el CONTENEDOR del panel en vez de la página, dejando el campo a un tercio
  de la altura útil.
- VALIDACIÓN: 348 comprobaciones en verde, 0 fallos, en Madrid, UTC y Sídney. Las 21 nuevas usan una
  ventana visible SIMULADA (altura y desplazamiento, como hace iOS con el teclado) y comprueban:
  publicación de `--vvh`, `--vvt` y `--kb` con y sin teclado, activación y desactivación del modo
  teclado, que el hueco del teclado descuente el desplazamiento, que las reglas de anclaje, fondo
  opaco, alto completo, cabecera fija y acotación de gestos están donde deben, que el reajuste ya no
  es suave ni se encadena, y que enfocar un campo con el teclado abierto no da error y deja el fondo
  congelado.
- CONTRASTE CON v77: el mismo arnés sobre la v77 falla en todo lo anterior, incluido el cálculo del
  hueco del teclado (408 px en vez del real).
- LÍMITE HONESTO: esto es geometría de iOS y aquí no hay navegador. El arnés comprueba la lógica y
  las reglas, no el tacto. Queda por confirmar en el iPhone.

## v77: el fondo deja de moverse detrás de los paneles, y una sola puerta para generar la semana
- ORIGEN: uso real en el iPhone (el fondo que se desplaza detrás del panel de registro) y una
  pregunta del usuario que destapó un problema de diseño: nadie podía saber en qué se diferenciaban
  los dos botones de generar semana.

### 1 · El fondo se movía detrás del panel
SÍNTOMA: al abrir «Añadir actividad» y tocar un campo, el panel se encoge para dejar sitio al
teclado y hay que desplazarse dentro de él; pero la pantalla de debajo TAMBIÉN se movía, el panel
parecía flotar y se perdía la referencia de qué se estaba tocando.
CAUSA: no había bloqueo del fondo. En iOS, cuando el desplazamiento dentro de un panel llega a su
tope, el gesto «se escapa» al documento de debajo y lo arrastra.
ARREGLO: mientras haya un panel o el reproductor abiertos, `<body>` se fija en su posición actual
(`body.modal-abierto`) y se restituye el desplazamiento exacto al cerrar —fijarlo sin guardar la
posición habría devuelto al usuario al principio de la página—. El bloqueo se levanta solo cuando
se cierra el ÚLTIMO panel, no el primero. Además: `touch-action` acotado (el fondo no acepta
gestos, el panel solo vertical), `overscroll-behavior:contain` también en el fondo, y el velo pasa
de 55% a 72% con desenfoque, para que se vea de un vistazo qué capa está activa.

### 2 · Dos botones que hacían casi lo mismo
DIAGNÓSTICO: «Adaptar próxima semana» (Progreso) enviaba historial, cumplimiento, cargas reales y
reglas de progresión. «Generar con Claude» (Perfil) enviaba el MISMO prompt sin nada de eso: era el
plan inicial para quien todavía no ha registrado nada. Elegir el segundo por error significaba
pedirle a Claude que planificara a ciegas teniendo los datos delante, y nada en la interfaz lo
advertía.
ARREGLO: una sola acción, `openWeekBridge()`, en los tres sitios (Progreso, Perfil y el acceso
directo de la portada). Decide sola: si hay historial o punto de partida, adapta; si no hay
absolutamente nada, genera el plan inicial. Y antes de abrir el puente, si estás sobre la semana en
curso, ofrece saltar a la próxima, que es lo que se quiere casi siempre. El generador sin conexión
sigue donde estaba, ahora etiquetado como lo que es: el recambio para cuando no puedas usar Claude.

### 3 · Marcadores de Salud: trayectoria en vez de foto fija
Se enviaba el último valor y la diferencia contra el mes anterior. Un salto aislado dice poco. Ahora
va la serie completa guardada (hasta 6 medias mensuales) de FC en reposo, HRV, VO2max, % de grasa,
pasos y sueño —datos que ya estaban en `healthLog` sin usarse—, más la serie de peso corporal con su
variación total y el intervalo de días. La interpretación se reescribe para encuadrarlos contra la
línea de base propia y no contra valores absolutos, y **se advierte explícitamente de su límite**:
son medias mensuales, una señal lenta y de trazo grueso para decidir una semana concreta, que debe
leerse junto a la fatiga y el esfuerzo registrados, que son información mucho más fresca.

- VALIDACIÓN: 327 comprobaciones en verde, 0 fallos, en Madrid, UTC y Sídney. Las 27 nuevas cubren:
  congelado y descongelado del fondo con una hoja, con dos encadenadas, con el reproductor y al
  cerrar tocando fuera; restitución exacta de la posición; presencia de un único botón en Progreso y
  en Perfil y ausencia de los dos antiguos; elección automática de modo con y sin historial; salto a
  la semana próxima desde la semana en curso; bloqueo si faltan los datos básicos del perfil; y
  envío de la trayectoria de marcadores, de la serie de peso con su variación, de la advertencia
  sobre las medias mensuales, y que una sola medición no fabrique una trayectoria inexistente.
- CONTRASTE CON v76: el mismo arnés sobre la v76 falla en el congelado del fondo, en el botón único
  y en la trayectoria de marcadores.

## v76: corregir repeticiones sin pelearse con el teclado, y bloques metabólicos con reloj
- ORIGEN: dos fallos detectados usando la app de verdad en el iPhone.

### 1 · Registrar repeticiones era un suplicio
SÍNTOMA: al tocar el campo de repeticiones para corregirlo, lo que saltaba a primer plano era la
explicación general del ejercicio y el bloque de registro se iba de la pantalla; había que buscar a
ciegas dónde escribir.
CAUSA: dos cosas a la vez. (a) El bloque de registro estaba colocado DETRÁS de la nota de la
sesión, la descripción técnica y los avisos, así que en cuanto el teclado recortaba la altura
visible quedaba fuera de la vista. (b) La rutina que desplaza el campo enfocado hasta ponerlo a la
vista se ejecutaba UNA sola vez, a los 320 ms; en iOS el teclado tarda más en asentarse y, sobre
todo, cada cambio de `--vvh` vuelve a maquetar el reproductor y deshace ese desplazamiento.
ARREGLO:
- **Botones − / + en kilos y repeticiones**, que es el arreglo de fondo: entre serie y serie, con
  las manos ocupadas, se corrige de un toque y sin abrir el teclado. El escalón de los kilos es el
  de tu mancuernería real (2 kg, 2,5 kg…), no un incremento inventado. No bajan de cero.
- El bloque de registro **sube justo debajo del objetivo de la serie**; la técnica, la nota y los
  avisos pasan debajo del botón, que es donde corresponde a un texto de consulta.
- La comprobación de visibilidad se reintenta a 120, 320, 600 y 900 ms **y en cada recolocación del
  viewport** mientras el campo siga enfocado.

### 2 · Los circuitos metabólicos no tenían reloj ni descanso
SÍNTOMA: un circuito no mostraba tiempo, y al dar por terminado el bloque no aparecía el descanso
previsto ni cuenta atrás alguna.
CAUSA: el reloj solo se pintaba y solo se ponía en marcha para AMRAP y EMOM. Y `endBlock()` iba a
una pantalla de «Continuar» sin más: el descanso solo empezaba DESPUÉS de pulsarla, y ni siquiera
eso si el ejercicio siguiente era otro bloque.
ARREGLO:
- **Cronómetro para el circuito**, contando hacia ARRIBA: AMRAP y EMOM van contra un tiempo fijo, el
  circuito va contra un número de rondas, así que lo que importa es el tiempo empleado. Anclado al
  reloj del sistema como el resto desde la v71, de modo que salir de la app no lo congela. Ese
  tiempo pasa al resumen del bloque («3 de 3 rondas en 08:42»), que ya se guarda con la sesión.
- **Pausa también en circuito** (antes solo AMRAP/EMOM), congelando el tiempo transcurrido.
- Al cerrar el bloque, **el descanso pautado se muestra y corre solo**, con su cuenta atrás; al
  agotarse encadena con el ejercicio siguiente. Si la sesión no traía `descanso_seg`, usa 60 s y lo
  dice explícitamente en vez de fingir que estaba prescrito. El botón pasa a ser «Saltar descanso».
- `advanceAfter()` recibe si el descanso ya se ha consumido, para no encadenar dos seguidos.

- VALIDACIÓN: 300 comprobaciones en verde, 0 fallos, en Madrid, UTC y Sídney. Las 35 nuevas cubren:
  orden del bloque de registro frente a la explicación y al botón, los cuatro botones ±, subida y
  bajada de repeticiones y de kilos con el escalón real, tope en cero, que lo ajustado con ± es
  exactamente lo que se registra, cronómetro ascendente del circuito y su anclaje al reloj, pausa
  que congela de verdad, cierre del bloque con descanso pautado visible y corriendo, encadenado
  automático sin descanso doble, y caída a 60 s avisada cuando el JSON no trae descanso.
- CONTRASTE CON v75: el mismo arnés sobre la v75 falla en cuanto busca los botones ± (no existen) y
  se detiene ahí.

## v75: de generador de ejercicios a entrenador — comparar, contar, estimar y recordar
- ORIGEN: auditoría de CONTENIDO (no de código). Diagnóstico: la app MEDÍA bien y PRESCRIBÍA bien,
  pero no COMPARABA. Faltaba el eslabón central del oficio: prescribir → medir → contrastar →
  ajustar → explicar.

### 1 · Prescrito frente a realizado (el eslabón que faltaba)
Se guardaba lo pautado en `schedule[dia].exercises` y lo hecho en `.sets`, y no se cruzaban nunca:
Claude recibía «16 kg × 10» sin saber si el encargo eran 3×8-12 a 16 kg o 4×6 a 20, así que su
propia regla estrella («si alcanzó el tope del rango, sube un escalón») era inaplicable. Ahora el
prompt lleva, ejercicio a ejercicio y de las últimas 3 semanas, lo pautado, lo realizado y un
veredicto: *tope del rango en todas las series → subir*, *series incompletas*, *por debajo del
rango → mantener o bajar*, *sin registrar*.

### 2 · Volumen semanal por grupo muscular
La magnitud que gobierna la hipertrofia no se contaba en ningún sitio: el prompt afirmaba «~10+
series por grupo» sin que nadie contase una serie. Nuevo cálculo (`weeklyVolumeByGroup`) que usa las
series REALIZADAS cuando existen y las pautadas cuando no, con tarjeta propia en Progreso —los
grupos por debajo de 10 salen en ámbar— y dos semanas de volumen en el prompt. Los grupos se
deducen de la ficha de EXDB y, para lo que devuelve Claude, del campo `musculos`; si no hay nada
reconocible se cae al patrón. **Es una estimación con recuento total** (cada serie cuenta para todos
los grupos implicados) y así se declara en la propia tarjeta.

### 3 · Fuerza estimada (1RM de Epley)
El prompt hablaba de «≥80% 1RM» sin que existiera ningún 1RM: decorativo. Ahora se estima con Epley
sobre las series reales (solo hasta 12 repeticiones, porque por encima el error crece), con gráfica
propia bajo la de carga y resumen en el prompt. Es la métrica que de verdad refleja progreso: 20 kg
× 10 es más fuerza que 22 kg × 4, y el «kg máximo» no lo distingue.

### 4 · Progresión de carga REAL en el motor offline
`pesoHintFor()` devolvía siempre «elige la mancuerna que te deje RIR 1-3», ignorando el historial:
una semana generada offline en el mes 6 era, en carga, idéntica a la del mes 1. Ahora aplica doble
progresión sobre lo último registrado y propone kilos concretos: «18 kg por mancuerna — subes desde
16: la última vez completaste el tope del rango en todas las series», o mantiene y explica por qué.
Avisa además cuando ya se ha llegado a la mancuerna más pesada disponible.

### 5 · Cardio de verdad (adelantado desde la v77)
- **Zonas de pulso** por reserva de frecuencia cardiaca (Karvonen) con FCmáx estimada por la fórmula
  de Tanaka (208 − 0,7 × edad, más precisa en adultos que 220 − edad). Tarjeta en Progreso y cifras
  concretas en el prompt, para que «Z2» deje de ser una etiqueta y sea un rango de pulsaciones.
  Se declara como ESTIMACIÓN: sin prueba de esfuerzo la FCmáx real puede desviarse ±10 lpm.
- **Volumen semanal**: km, minutos y ritmo medio, comparados con la semana anterior, con aviso
  cuando la subida supera el 10% semanal. El ritmo se calcula solo con las sesiones que tienen
  distancia, para que un paseo sin km no falsee el min/km de la semana.

### 6 · Memoria y matices del entrenador (adelantado desde la v76)
- **Memoria**: cada plan aplicado guarda enfoque, justificación y análisis (`coachLog`, últimas 10,
  una por semana). Las cuatro últimas van en el prompt para que haya continuidad de criterio y para
  que Claude tenga que justificarse si se desvía de lo que él mismo decidió.
- **Fatiga**: `recentFatigueTrend()` miraba las 3 últimas sesiones SIN ventana temporal —podían ser
  de hace un mes— y devolvía sí/no. Sustituida por `fatigueLevel()`: ventana de 14 días, puntuación
  proporcional al número de sesiones y tres niveles con respuestas distintas (normal / moderada:
  mantener volumen sin apretar / alta: una serie menos y más margen al fallo).
- **Agujetas frente a molestia articular**: el registro ahora pregunta el tipo. Las agujetas se
  anotan como contexto y NO retiran ejercicios; solo lo articular o punzante activa la protección de
  14 días. Los registros anteriores a la v75, que no traen tipo, se tratan como articulares (lado
  prudente). El prompt distingue ambos casos.
- **Días de fuerza breve**: el prompt pedía a Claude priorizar tren superior el día que hay carrera,
  y el motor offline hacía justo lo contrario, porque su orden de patrones empieza por «pierna» en
  todas las sesiones. Corregido usando el parámetro `lead`, que estaba implementado desde la v50 y
  no usaba nadie, más exclusión de la pierna pesada esos días.
- **Volumen que progresa dentro del bloque**: `mesoInfo()` sabía en qué semana del mesociclo estás y
  el motor offline no lo miraba. En la última semana del bloque añade una serie.

### 7 · Citas verificadas una a una contra su DOI
Se comprobaron las tres que quedaban pendientes. **Las cuatro existen y los datos son correctos**;
se añaden volumen, páginas y DOI tanto al prompt como a la ficha de Ajustes:
- ACSM 2026 Position Stand — Med Sci Sports Exerc 58(4):851-872, DOI 10.1249/MSS.0000000000003897.
- Robinson et al. 2024 — Sports Med 54(9):2209-2231, DOI 10.1007/s40279-024-02069-2.
- Pelland et al. — Sports Med 56(2):481-505, en línea 4-12-2025, DOI 10.1007/s40279-025-02344-w.
- Morton et al. 2018 — Br J Sports Med 52(6):376-384, DOI 10.1136/bjsports-2017-097608.

Tres afirmaciones se corrigen a la luz de lo que dicen de verdad esas fuentes:
- Robinson: la hipertrofia mejora cuanto más cerca del fallo, pero **la fuerza apenas se ve afectada
  por la proximidad al fallo**. El prompt lo aprovecha: en trabajo de fuerza se puede dejar más
  margen (RIR 3-4) sin perder resultado y ahorrando fatiga.
- Pelland: **manda el volumen**; la frecuencia importa sobre todo como forma de repartirlo. Se retira
  el «cada grupo ≥2 veces por semana» como regla rígida.
- Morton: el punto donde deja de aumentar la masa magra es **~1,62 g/kg/día** (IC 1,03-2,20); el
  1,6-2,2 se explica como lo que es, un rango con margen, no como una horquilla arbitraria.
- Y «≥80% 1RM» pasa a presentarse como referencia orientativa, no como umbral, que es lo que
  sostiene el propio ACSM 2026.

- VALIDACIÓN: 265 comprobaciones en verde, 0 fallos, en Madrid, UTC, Santiago y Sídney. Las 64
  nuevas cubren: reconocimiento de grupos musculares (ficha, texto libre de Claude y caída al
  patrón), volumen con series reales frente a pautadas, Epley y sus límites, detección de tope de
  rango / series incompletas / por debajo de rango / sin dato, km-minutos-ritmo, Karvonen y Tanaka
  con y sin FC en reposo, los tres niveles de fatiga y su ventana de 14 días, registro y sustitución
  de la memoria del entrenador, presencia de todas las secciones y de los cuatro DOI en el prompt,
  progresión offline en sus cuatro casos, días breves sin pierna pesada, agujetas frente a molestia
  articular (incluidos registros antiguos) y pintado de las dos tarjetas nuevas.
- FALLOS PROPIOS QUE CAZÓ EL ARNÉS: el press no sumaba volumen al tríceps porque la ficha solo
  nombra el músculo principal; el ritmo medio salía a 15:00/km porque incluía los minutos de un
  paseo sin distancia; y el umbral de fatiga era absoluto, de modo que dos sesiones duras de dos no
  puntuaban igual que dos de seis.
- TAMAÑO DEL PROMPT: ~13-15.000 caracteres con datos reales (unos 3.500-3.800 tokens). Sigue siendo
  cómodo de pegar.
- PENDIENTE: nutrición (factor de actividad derivado de datos reales en vez de 1,55 fijo, alergias e
  intolerancias, revisión de 2-3 semanas con ajuste concreto de calorías) y redistribución de la
  semana cuando se pierden sesiones.

## v74: se cierra la auditoría — Perfil/Ajustes, navegación en la sesión guiada y restos
- ORIGEN: los puntos que quedaban abiertos de la auditoría de la v70.
- DIVISIÓN PERFIL / AJUSTES. Perfil era un scroll de 15 tarjetas que mezclaba lo que se toca cada
  semana (datos, objetivos, limitaciones, estructura, material, instrucciones, generar, mesociclo)
  con lo que se toca una vez al año (base científica, importar Salud, tipografía, sonido, copias,
  versión). Se parte en dos pantallas: **Perfil** describe al usuario y su plan; **Ajustes**
  configura la app. Los identificadores de los campos NO cambian, así que todo el JavaScript que
  los usa sigue funcionando; se comprueba en el arnés. La barra pasa a seis pestañas, con las
  etiquetas a 9,5 px y sin partirse en dos líneas. `tab('set')` existe por fin (era el destino roto
  que se corrigió en la v70) y al entrar refresca el aviso de copia de seguridad. Corregidos dos
  textos que ahora mentían: el enlace del material y el aviso de limitaciones decían «en Ajustes» y
  ambas cosas viven en Perfil.
- NAVEGACIÓN EN LA SESIÓN GUIADA. La sesión solo iba hacia delante: si te equivocabas de ejercicio o
  querías saltarte uno (una molestia, el material ocupado), la única salida era cerrar el
  reproductor. Ahora hay «◀ Anterior» y «Saltar ▶» en la pantalla de preparado y durante el
  descanso. Retroceder es seguro: las series anotadas se conservan y se siguen guardando en la
  agenda. Saltar pide confirmación —avisando si no se ha anotado ninguna serie— y saltar el último
  ejercicio termina la sesión. Cualquier cuenta atrás en curso se detiene al navegar.
- CERRAR A MEDIA SESIÓN. Desde la v71 no se pierde nada al salir, pero el usuario no lo sabía: ahora
  se avisa de cuántas series quedan guardadas antes de salir. La pantalla de fin no pregunta nada.
- CARGAS QUE SE PERDÍAN AL REGENERAR UN DÍA. Aplicar un plan nuevo sobre un día que ya tenía cargas
  anotadas construía la entrada desde cero y esas cargas desaparecían sin avisar. Ahora se arrastran
  (`conservarRegistro`) en los cuatro sitios que sustituyen una sesión: puente, generador offline,
  modificar y generar día. Son un dato del usuario, no del plan.
- UNA SOLA DEFINICIÓN DE ADHERENCIA. El anillo de la portada contaba SESIONES y la pestaña Progreso
  contaba DÍAS: para la misma semana podían verse dos porcentajes distintos sin que nada estuviera
  roto. Se unifica en `weekStats()` con el criterio por sesiones, que es el más fino. AVISO: el
  porcentaje de Progreso puede cambiar respecto a la v73; el nuevo es el coherente con el anillo.
  También se unifica la regla para deduplicar las sesiones de un día (`sesionesDelDia`), que estaba
  escrita literalmente dos veces.
- CÓDIGO MUERTO Y RESTOS: eliminadas `appendInsight()` (huérfana desde la v67) y `patternOf()`
  (sustituida por `patFromName()` en la v58); fuera el `DAYS.indexOf(DAYS[x])` que solo se devolvía
  a sí mismo; anotados los `catch` vacíos que quedaban explicando por qué se ignora el error;
  unificada la cabecera «Utilidades de refactor», que estaba repetida tres veces en el CSS.
- ESTILOS EN LÍNEA: las cinco declaraciones que se repetían 3 o más veces pasan a clase, con el
  texto de la declaración idéntico y verificado en el arnés. **El resto NO se toca, y es una
  decisión, no un olvido:** son estilos irrepetibles (posiciones, anchos y colores de un solo uso) y
  convertirlos en masa exige regresión visual con Playwright, que la convención del proyecto pide y
  que no puede ejecutarse en este entorno. Cambiar riesgo por estética sería mal negocio.
- CONTEXTO-DESARROLLO.md REGENERADO: decía «versión actual: v54», citaba `icon-192.png` como error
  cuando es el nombre correcto y remitía a un changelog «v17 → v40». Ahora está al día e incluye las
  reglas nuevas (fechas con `daysBetween`, escapado al pintar, la excepción de red de la v73) y dos
  trampas del proceso.
- VALIDACIÓN: 201 comprobaciones en verde, 0 fallos, en Madrid, UTC, Santiago y Sídney. Sobre las
  159 de la v73 se añaden: existencia y contenido de las dos pantallas sin tarjetas duplicadas,
  navegación entre pestañas y refresco del aviso de copia, que ningún render pierde su hueco tras
  mover las tarjetas, «Anterior» desactivado en el primer ejercicio, salto que conserva lo anotado y
  detiene la cuenta atrás, retroceso, fin de sesión al saltar el último, conservación de cargas al
  aplicar un plan nuevo sobre un día con registro, coincidencia entre el anillo y Progreso,
  deduplicación de sesiones, ausencia de las funciones muertas y equivalencia exacta de las cinco
  clases nuevas con el estilo en línea que sustituyen.
- FALLOS PROPIOS DETECTADOS POR EL ARNÉS ANTES DE ENTREGAR: (1) al unificar el cálculo de adherencia
  quedaron referencias a variables que ya no existían dentro de `renderTodayHero`, que rompía el
  calendario entero; (2) dos scripts de parcheo abortaron a mitad y dejaron llamadas a funciones que
  no llegaron a escribirse (`navEjercicios`, `conservarRegistro`). Ambos casos se cazaron en la
  validación, no en el móvil.

## v73: los datos dejan de depender solo de Safari, y rendimiento y accesibilidad
- ORIGEN: petición explícita (evitar perder datos si se reinicia el móvil o se borra el historial de
  Safari) más los puntos de rendimiento y accesibilidad que quedaban de la auditoría de la v70.

### Durabilidad: tres capas, y decir la verdad sobre cada una
- CAPA 1 · Espejo en IndexedDB. Cada guardado replica el estado completo en IndexedDB con 1,5 s de
  retardo (guardar una serie no debe costar dos escrituras). Sobrevive a reiniciar el móvil, a
  cerrar la app y a que Safari descarte localStorage por falta de espacio. Al arrancar, si el
  almacenamiento está vacío o ilegible, la app busca el espejo y OFRECE restaurarlo indicando fecha,
  número de sesiones y de días planificados; no restaura por su cuenta, porque escribir encima de
  datos buenos sería peor que no hacer nada.
  LÍMITE HONESTO: «Borrar historial y datos de sitios web» de Safari borra localStorage E IndexedDB.
  Esta capa no protege de eso, y la interfaz lo dice con esas palabras.
- CAPA 2 · Copia a archivo por la hoja de compartir. `exportData()` usa ahora `navigator.share` con
  el archivo adjunto: en iOS aparece «Guardar en Archivos» → iCloud Drive, en vez de una descarga
  que acaba escondida en Descargas de Safari. Si el navegador no admite compartir archivos, se cae a
  la descarga de siempre. Es la única capa que sobrevive a formatear o cambiar de móvil.
  Se registra la fecha de la última copia y la tarjeta «Mis datos» avisa: nunca / hace N días /
  aviso en ámbar a partir de 14 días.
- CAPA 3 · Gist SECRETO de GitHub, opcional y apagada por defecto. Sube `fitcoach-backup.json` a un
  gist de la cuenta del usuario; permite recuperar todo en un móvil nuevo sin manejar archivos.
  POR QUÉ UN GIST Y NO EL REPOSITORIO DE LA APP: el repositorio de GitHub Pages es público, así que
  subir ahí el historial dejaría peso, marcadores de salud y lesiones a la vista de cualquiera. Se
  descartó por eso, no por dificultad.
  Advertencias que se muestran en la propia pantalla: secreto no es privado (quien tenga la URL lee
  el gist); el token vive solo en este dispositivo y debe crearse con el permiso «gist» y nada más;
  si no se activa, la app no hace NINGUNA conexión a internet con los datos.
  Detalles: el gist se crea con `public:false` (comprobado en las pruebas); si el gist se borró en
  GitHub (404) se crea otro automáticamente; restaurar desde la nube conserva la conexión y pasa lo
  descargado por `initState()`; la subida automática opcional se dispara al registrar una sesión con
  un freno de una subida cada 10 minutos como mucho; cualquier fallo de red deja los datos locales
  intactos y lo dice.

### Rendimiento
- El historial se pintaba ENTERO en cada `renderProg()`, y renderProg se llama al registrar, al
  marcar como no realizada, al deshacer… Ahora se pintan las 50 últimas con un botón para ampliar
  de 50 en 50.
- Pintar la pestaña Progreso escribía en localStorage cada vez (los logros se guardaban en cada
  render). Ahora solo escribe si la lista de logros ha cambiado de verdad.
- Import de Salud: si el XML pesa más de 25 MB se avisa antes de intentarlo, porque Safari lo lee
  entero en memoria y lo más probable es que la app se cierre; se recomienda el JSON. Además el
  lector de archivos ya informa si falla en vez de quedarse callado.

### Accesibilidad
- Se recupera el zoom con dos dedos: fuera `maximum-scale=1, user-scalable=no`. Los campos ya usan
  16 px como mínimo, así que iOS no hará zoom automático al enfocarlos.
- Los elementos pulsables que no son botones (chips, días del calendario, botones de esfuerzo,
  fatiga y dolor) reciben `role="button"` y `tabindex`, y se activan con Enter o Espacio. Como se
  generan en decenas de plantillas, se marcan al vuelo con un MutationObserver; incluye los que
  reciben el manejador por propiedad (`el.onclick=…`) y no como atributo, que era el caso de los
  días del calendario.

- VALIDACIÓN: 159 comprobaciones en verde, 0 fallos. Sobre las 118 de la v72 se añaden: escritura y
  lectura del espejo (con IndexedDB real de pruebas), rescate completo tras perder localStorage,
  exportación por hoja de compartir con nombre de archivo y registro de fecha, los tres estados del
  aviso de copia, ausencia total de tráfico de red con la nube desactivada, creación del gist como
  secreto y con el token correcto, reutilización del mismo gist en subidas sucesivas, token
  inválido, caída de red, restauración desde la nube conservando la conexión, tope de 50 sesiones
  del historial y su ampliación, ausencia de escrituras al pintar Progreso, viewport sin bloqueo de
  zoom y activación por teclado de un elemento pulsable. Ejecutado en Madrid, UTC, Nueva York y
  Sídney.
- FALLO DETECTADO POR EL ARNÉS DURANTE EL DESARROLLO: la comprobación de arranque vacío leía
  `S.history.length` ANTES de `initState()`, lo que rompía la app en una instalación nueva. Estaba
  en el código entregado hasta que el arnés lo cazó.
- PENDIENTE: división de Perfil en dos pestañas, controles de retroceso/salto de ejercicio en el
  reproductor y revisión de los 214 estilos en línea.

## v72: el JSON pegado desde Claude deja de poder deformar la app
- ORIGEN: la auditoría de la v70 detectó que el contenido del puente (títulos, nombres de ejercicio,
  descripciones, enfoque del mesociclo, menú) se guardaba tal cual y luego se inyectaba con
  `innerHTML` SIN escapar en el calendario, la ficha del día, el reproductor, la vista de bloques,
  el resumen final y el enfoque del mesociclo. `showSess`, la vista previa del puente y nutrición sí
  escapaban; el resto no. Comprobado sobre la v71 con un JSON hostil: el `<img src=x onerror=…>`
  llegaba al DOM como elemento real y creaba atributos de evento.
- DECISIÓN, distinta a la que quedó apuntada en la v71: NO se retira el escapado de las vistas que
  ya lo hacían. Escapar al pintar es la capa correcta —es donde el texto se convierte en HTML— y es
  la única que protege también lo ya guardado de versiones anteriores. Guardar el texto ya escapado
  habría sido peor: los mismos campos alimentan el prompt de Claude, las plantillas de notas y las
  copias exportadas, y ahí aparecerían `&amp;` y `&lt;` en vez de texto legible.
- CAPA 1, al pintar: `esc()` en TODOS los puntos que faltaban (ficha del día, las tres vistas del
  reproductor, lista de movimientos de bloque, resumen final, enfoque del mesociclo, opción del
  buscador de ejercicios). Los datos dentro de atributos `onclick` (listas de Spotify) pasan al
  patrón seguro estrenado en la v70: `esc(JSON.stringify(...))`, que sobrevive a comillas simples y
  dobles en el texto.
- CAPA 2, al entrar: todo lo que llega por el puente pasa por `cleanStr`/`cleanMulti`/`cleanInt`
  antes de guardarse. Quita caracteres de control, colapsa espacios, acota longitudes (título 90,
  nombre 120, descripción 600, análisis 2000), convierte a número lo que debe serlo y acota rangos
  imposibles (`duracion_min` a 90, `rondas` a 30, `series` a 20, hasta 25 ejercicios y 20
  movimientos por bloque). `descanso_seg` queda en 60 cuando no viene, que es el valor del que ya
  avisa el validador antes de aplicar: explícito en el dato en vez de implícito en el reproductor.
  Los bloques AMRAP/EMOM/circuito quedan exentos de `series` y `descanso_seg`, que no les aplican.
- LO QUE NO HACE EL SANEADO, a propósito: no toca el contenido legítimo. No elimina `<` ni `>` del
  texto, así que un nombre con símbolos raros se guarda tal cual y se ve tal cual; lo que cambia es
  que al pintarse ya no puede ser HTML. Un ejercicio llamado `Press " onmouseover="x` se guarda
  íntegro, se muestra íntegro y llega íntegro al prompt.
- VALIDACIÓN: 118 comprobaciones en verde, 0 fallos, con un JSON deliberadamente hostil (marcador
  `<img src=x onerror=…>` en título, meta, nombre, descripción, plato, enfoque y análisis; nombre
  con comillas dobles pensado para romper un atributo; 30 movimientos; duración 999; ejercicio sin
  series ni descanso; título y nombre de 400 caracteres). Se comprueba que el texto se guarda tal
  cual, que ninguna vista crea elementos ni atributos de evento a partir de él, que sí aparece
  escapado (`&lt;img`), que no se ejecuta nada, y que la plantilla de notas y el prompt lo reciben
  como texto plano sin entidades HTML. Ejecutado en Madrid, UTC, Nueva York, Santiago, Sídney y
  Auckland: 118/118 en todas.
- CONTRASTE CON v71: el mismo arnés sobre la v71 da 16 fallos, entre ellos "el reproductor inyecta
  el HTML pegado" y "la ficha del día crea atributos de evento a partir del texto pegado".
- PENDIENTE (auditoría): rendimiento del historial y del import XML de Salud, división de
  Perfil/Ajustes, accesibilidad de los elementos pulsables y controles de retroceso en el
  reproductor (v73).

## v71: cambio de hora, cargas del reproductor a salvo y cronómetros que no se quedan clavados
- ORIGEN: los cinco puntos de integridad que quedaron señalados en la auditoría de la v70. Ninguno
  daba error visible: fallaban en silencio, que es peor.
- FIX 1 — el número de semana del programa se descuadraba con el cambio de hora. `programWeekFor()`
  restaba dos fechas y dividía entre `7*86400000`. La semana del adelanto de marzo dura 167 h
  (167/168 = 0,994 → se contaba una semana DE MENOS, y el desfase se arrastraba hasta octubre) y la
  del retraso dura 169 h (se SALTABA una semana). Reproducido en `TZ=Europe/Madrid` con inicio el
  2026-03-02: los lunes daban 1, 2, 3, 4, **4**, 5, 6. Afectaba a la cabecera, al bloque y semana
  del mesociclo, y al texto "FASE DEL PROGRAMA" que se envía a Claude, que planificaba creyendo que
  se repetía una semana. Ahora hay `daysBetween()`, que normaliza a UTC solo año/mes/día, y una
  diferencia de días de calendario es exacta siempre. Se usa también en los avisos de "hace N días
  que no actualizas los marcadores", que tenían el mismo error de ±1 día en la frontera.
- FIX 2 — cerrar el reproductor a media sesión perdía todas las cargas anotadas. `P.setLog` vivía
  solo en memoria hasta `finishSession()`: si iOS purgaba la app durante un descanso largo, o se
  pulsaba ✕, se iban los kg×reps de toda la sesión sin ningún aviso. Ahora `persistSetLog()` vuelca
  lo registrado en la agenda EN CUANTO se anota cada serie, al terminar un bloque, al cerrar el
  reproductor y al pasar la app a segundo plano. Los resultados de los bloques AMRAP/EMOM/circuito
  se guardan igual.
- FIX 3 — los cronómetros se quedaban clavados al salir de la app. Contaban restando 1 por tick de
  `setInterval`; iOS estrangula los timers en segundo plano y los detiene con la pantalla bloqueada,
  así que un descanso de 2 min podía mostrar 1:40 después de tres minutos reales. Descanso, trabajo
  por tiempo, bloques y el cronómetro suelto del botón ⏱ se anclan ahora al reloj del sistema
  (instante de fin + recálculo en cada tick, cada 250 ms): volver a la app corrige el tiempo al
  momento. Los pitidos solo suenan en los segundos por los que se pasa de verdad, así que una
  suspensión larga no encadena avisos atrasados. La pausa de los bloques congela el tiempo restante
  y al reanudar recalcula el fin.
- FIX 4 — descanso infinito con un JSON incompleto. Si Claude omitía `descanso_seg`, `P.sec` quedaba
  en `undefined`: el cronómetro mostraba `NaN:NaN` y, como `NaN` nunca es `<=0`, el descanso no
  terminaba nunca (solo se salía con "Saltar descanso"). Ahora el reproductor cae a 60 s, `fmtSec()`
  protege valores inválidos y el validador del puente lo señala como AVISO (no bloquea: el plan es
  aplicable, solo se advierte del valor que se usará).
- FIX 5 — el historial dejaba de estar ordenado. `saveLog()` insertaba con `unshift`, así que
  registrar un día pasado lo colocaba el primero. El prompt de Claude asume "más reciente primero" y
  recorta a 38 entradas: un registro atrasado podía desplazar fuera sesiones recientes de verdad.
  Ahora se reordena por fecha tras cada registro (orden estable: varias sesiones del mismo día
  conservan el orden en que se anotaron).
- FIX 6 — los datos ilegibles ya no se destruyen. Si `localStorage` no se podía leer, `load()`
  devolvía `{}` y el primer `save()` lo sobrescribía: siendo la única copia que existe, un simple
  truncamiento se volvía irrecuperable. Ahora el contenido crudo se aparta bajo
  `fitcoach-danado-AAAA-MM-DD`, el aviso al usuario dice dónde ha quedado, y un guardado posterior
  nunca lo pisa. También se trata como dañado un JSON válido que no sea un objeto.
- VALIDACIÓN: arnés con DOM real (jsdom) — 91 comprobaciones en verde, 0 fallos. Sobre las 58 de la
  v70 (arranque, persistencia campo a campo del usuario veterano y regresiones de interfaz) se
  añaden: semanas del programa y bloques del mesociclo en las dos semanas de cambio de hora,
  `daysBetween` con entradas inválidas y negativas, serie anotada que llega a `localStorage` sin
  terminar la sesión, cierre del reproductor a media sesión, plantilla de registro con la carga
  real, instante de fin del descanso, recuperación tras simular una suspensión de iOS, caída a 60 s
  sin `descanso_seg`, pausa/reanudación del cronómetro suelto, aviso del validador, orden del
  historial tras registrar un día pasado y copia del almacenamiento dañado.
- EJECUTADO ADEMÁS en UTC, America/New_York, America/Santiago (hemisferio sur), Australia/Sydney y
  Atlantic/Canary: 91/91 en todas.
- CONTRASTE CON v70: el mismo arnés sobre la v70 da 25 fallos, incluida la secuencia de semanas
  1, 2, 3, 4, **4**, 5, 6 y el descanso que no se recupera tras la suspensión.
- PENDIENTE (auditoría, para más adelante): sanear el JSON de Claude al aplicarlo (v72), rendimiento
  del historial y del import XML, división de Perfil/Ajustes y accesibilidad de los elementos
  pulsables (v73).

## v70: cuatro fallos que rompían funciones visibles (cronómetro ⏱, enlace a Ajustes, icono de iOS)
- ORIGEN: auditoría completa del código. Ninguno de los cuatro afectaba a los datos guardados;
  los tres primeros dejaban muerta una función de la interfaz sin dar ningún aviso al usuario.
- FIX 1 — el botón ⏱ de "Ver sesión" no funcionaba en NINGÚN ejercicio. El atributo se generaba con
  `startTimer(${ex.descanso_seg},${JSON.stringify(ex.nombre)})` dentro de un `onclick="…"`
  delimitado por comillas dobles: las comillas que añade `JSON.stringify` cerraban el atributo
  antes de tiempo y el navegador se quedaba con `startTimer(90,` → error de sintaxis y handler
  nulo. Ahora el nombre se escapa con `esc()` y, si el ejercicio no trae `descanso_seg` (posible
  en un JSON de Claude), el cronómetro cae a 60 s en vez de mostrar `NaN`.
- FIX 2 — el enlace "editar en Ajustes" de las hojas Modificar/Generar lanzaba una excepción.
  Llamaba a `tab('set')`, pero esa pantalla no existe (son `cal`, `sess`, `prog`, `nutri`, `prof`):
  `getElementById('s-set')` devolvía null. Ni navegaba ni cerraba la hoja. Ahora usa `tab('prof')`.
- FIX 3 — código muerto con un botón roto: la hoja `add-bg` ("Añadir actividad libre") quedó
  huérfana al pasar ese flujo a `openLog(key,'add')`, y su botón invocaba `saveAdd()`, una función
  que no existe en todo el archivo. Eliminada la hoja y la llamada a `closeSheet('add-bg')` que
  quedaba en `saveLog()`. Además, `openSheet`/`closeSheet` ya no fallan si el id no existe: un
  panel ausente nunca debe interrumpir un guardado.
- FIX 4 — nombres de icono, otra vez: CORRECCIÓN DE LA v69. En la v69 se dio por hecho que el
  repositorio contenía `icon192.png`/`icon512.png` y se cambiaron `sw.js` y `manifest.json` a esos
  nombres. Es al revés: los archivos del repositorio son `icon-192.png` e `icon-512.png`, con guion
  (comprobado por el usuario en GitHub). Consecuencia: desde la v69 el manifiesto y el precacheo
  apuntaban a dos archivos inexistentes. No rompió el modo sin conexión porque la propia v69 hizo
  el precacheo tolerante a fallos (guarda archivo a archivo), pero sí dejó sin icono la pantalla de
  inicio de iOS y sin iconos el manifiesto. `index.html` era el único de los tres que conservaba el
  nombre correcto. Ahora los TRES archivos usan `icon-192.png`/`icon-512.png`.
- LECCIÓN: el nombre real de los archivos del repositorio es la única fuente de verdad; no debe
  deducirse del contenido de un paquete de entrega. Antes de tocar rutas de recursos, comprobarlas
  en GitHub (o abriendo la URL publicada del archivo).
- VALIDACIÓN: arnés con DOM real (jsdom) sobre el `index.html` entregado — 55 comprobaciones en
  verde, 0 fallos. Incluye:
  · Arranque limpio y arranque con datos de usuario veterano, sin errores de consola.
  · Persistencia: perfil, objetivos, limitaciones, distribución de días, `weekPlans`, agenda,
    cargas serie a serie, historial, nutrición, insight, punto de partida, marcadores y healthLog,
    weightLog, mesociclo, material (mancuernas/bandas/kettlebell/anclaje), fontScale y recientes
    de Spotify — todo idéntico antes y después de subir de versión.
  · Regresión de los fixes de interfaz, incluido un ejercicio con comillas dobles y `<b>` en el
    nombre (JSON hostil de Claude): el ⏱ funciona y el nombre se escapa en el HTML.
  · Coherencia de nombres de icono entre `index.html`, `manifest.json` y `sw.js`.
  · Flujo dominical (avanzar semana + generar offline) sin tocar semanas pasadas, y apertura del
    reproductor guiado.
- CONTRASTE CON v69: el mismo arnés sobre la v69 da 14 fallos, con los dos errores reproducidos en
  consola (`SyntaxError: Unexpected token '}'` al pulsar ⏱ y `TypeError … reading 'classList'` al
  pulsar "editar en Ajustes").
- PENDIENTE (detectado en la auditoría, no incluido aquí): desfase del número de semana del
  programa con el cambio de hora, persistencia incremental de las cargas del reproductor,
  cronómetros por marca de tiempo, orden del historial, escapado del JSON de Claude al aplicarlo.

## v69: la app se quedaba anclada a una versión antigua (y el modo offline nunca funcionó)
- SÍNTOMA REPORTADO: tras subir la v68 a GitHub y reabrir la app, seguía mostrando la v67.
- LOS DATOS NUNCA ESTUVIERON EN RIESGO: viven en `localStorage`, que es independiente de la caché
  de la aplicación. Verificado en la simulación: tras actualizar, perfil, historial y punto de
  partida siguen intactos.
- CAUSA 1 — caché-primero para el HTML: el service worker respondía `caches.match()` antes que la
  red también para `index.html`, así que una vez cacheada una versión podía servirse
  indefinidamente aunque se publicara otra. Reproducido en un servidor local: con el SW antiguo
  activo y la v69 ya publicada, al reabrir seguía mostrando la v68.
- CAUSA 2 (más grave, encontrada al investigar) — NOMBRES DE ICONO QUE NO COINCIDÍAN: el
  repositorio tiene `icon192.png`/`icon512.png` pero `sw.js` y `manifest.json` pedían
  `icon-192.png`/`icon-512.png`. Como `cache.addAll()` rechaza si falla UN solo archivo, la
  instalación del service worker fallaba siempre: **el modo sin conexión nunca llegó a
  funcionar**, y la versión antigua venía de la caché HTTP del navegador y del CDN de GitHub Pages.
  Corregidos los nombres en ambos archivos.
- FIX 1: `sw.js` reescrito. El DOCUMENTO va a la red primero (con respaldo a caché si no hay
  conexión, así que offline sigue igual); el resto de recursos siguen con caché primero. El
  precacheo ahora guarda cada archivo por separado y tolera fallos, de modo que un recurso ausente
  no vuelve a impedir la instalación. Se añade un mensaje `skipWaiting` para activar al momento.
- FIX 2: la app detecta versiones nuevas (`updatefound`, y `reg.update()` al abrir y al volver a
  primer plano, porque iOS suspende la app en vez de cerrarla) y recarga una sola vez cuando el
  service worker nuevo toma el control.
- FIX 3: botón "🔄 Buscar actualización" en Ajustes, junto al número de versión, que comprueba y
  aplica la actualización en el momento e informa de si ya se tiene la última.
- REGRESIÓN PROPIA DETECTADA Y CORREGIDA ANTES DE ENTREGAR: la primera versión del bloque de
  actualización llamaba a `navigator.serviceWorker.addEventListener` sin protección; si eso fallaba
  se interrumpía el arranque de la app (el bloque está antes de `loadProfile()`/`renderCal()`). Lo
  detectaron dos comprobaciones de las suites existentes. Todo el bloque va ahora en `try/catch`:
  un problema con las actualizaciones nunca puede impedir que la app arranque.
- VERIFICADO en un servidor local con el ciclo completo (instalar versión antigua → guardar datos →
  publicar versión nueva → reabrir):
  · Desde v68 (service worker antiguo, caché-primero): 1ª reapertura aún v68, 2ª reapertura v69.
  · Desde v69 en adelante (red-primero): la versión nueva aparece ya en la PRIMERA reapertura.
  · En ambos casos los datos guardados se conservan íntegros.
- 139 comprobaciones funcionales en verde y accesibilidad con el teclado (v68) sin cambios.

## v68: el teclado del móvil ya no tapa los campos de registro
- SÍNTOMA REPORTADO: al registrar una serie, intentar corregir las repeticiones reales, el material
  o el peso a veces era imposible porque el teclado del teléfono tapaba esa parte de la pantalla.
- CAUSA: en iOS, al abrir el teclado NO se encoge el viewport de diseño, solo el visible. El
  reproductor y las hojas modales usan `position:fixed` con `inset:0`, así que mantenían el alto de
  la pantalla completa y los campos quedaban por debajo del teclado, fuera de alcance.
- MEDIDO ANTES DEL ARREGLO (Chromium, iPhone 12 mini, teclado de 336px → solo 476px visibles):
  el reproductor seguía midiendo 812px de alto; el campo de repeticiones caía en 455-491px, el de
  peso igual, el botón "Serie completada" en 530-570px y las notas del registro en 642-714px.
  Todos por debajo del límite de 476px, es decir, tapados. Reproducido exactamente.
- FIX 1 — alto real: se publica la altura de la ventana VISIBLE en la variable CSS `--vvh`,
  actualizada con la API `visualViewport` (más `orientationchange` y `resize` como respaldo).
  `.player`, `.sheet-bg` y `.sheet` la usan, así que el contenido siempre cabe por encima del
  teclado. La hoja conserva su aspecto de siempre cuando no hay teclado (`min(88vh, …)`).
- FIX 2 — desplazamiento al foco: al enfocar un campo se comprueba si queda fuera de la zona
  visible y, si es así, se centra automáticamente (con un retardo que espera a que el teclado
  termine de abrirse).
- FIX 3 — zoom automático de iOS (encontrado en la auditoría): iOS amplía la página al enfocar
  cualquier campo con letra menor de 16px, lo que descolocaba la pantalla y agravaba el problema.
  Los campos estaban a 15px; ahora el mínimo efectivo es 16px, respetando la escala de fuente si
  el usuario la tiene mayor (`max(16px, …)`).
- FIX 4 — contenido centrado inalcanzable: `.pl-mid` usaba `justify-content:center`, que al
  encoger el alto desborda por arriba y deja contenido sin poder alcanzarse ni haciendo scroll.
  Cambiado a `safe center` con `min-height:0`, para que sea el contenedor el que haga scroll.
- FIX 5 — cerrar el teclado: los campos de peso/banda y repeticiones del reproductor llevan ahora
  `enterkeyhint="done"` y se cierra el teclado al pulsar Intro, sin tener que tocar fuera.
- VERIFICADO CON TECLADO SIMULADO (mismas condiciones que la medición inicial):
  · alto del reproductor 812px → 476px (se ajusta a lo visible)
  · repeticiones 455-491 → 211-247 · peso 455-491 → 192-228
  · botón "Serie completada" 530-570 → 267-307 · notas del registro 642-714 → 306-378
  · borde inferior de la hoja de registro: 812px → 476px
  · tamaño de campo: 15px → 16px (sin zoom automático)
  Todos los elementos quedan dentro de la zona visible. Comprobado además que sin teclado no hay
  desbordamiento horizontal en calendario, perfil, sesión, registro y reproductor, a tamaño de
  letra normal y máximo.
- Las 139 comprobaciones funcionales previas siguen en verde, 0 fallos.

## v67: la distribución de días deja de aplicarse retroactivamente a semanas pasadas
- SÍNTOMA REPORTADO: al cambiar la distribución de entrenamientos para la semana siguiente, las
  semanas ANTERIORES se repintaban con esa nueva distribución, como si hubiera sido lo previsto
  entonces. El calendario mostraba días "planificados" que nunca lo estuvieron y lo realizado no
  cuadraba con la previsión real de aquella semana.
- CAUSA: `S.aiDays`/`S.freeDays` son una preferencia ACTUAL, pero se usaban como si fueran
  histórico. En los días sin sesión guardada, el calendario rellenaba el hueco con la distribución
  del perfil, fuese cual fuese la semana que se estuviera mirando. Afectaba a cinco sitios: el
  calendario, el detalle del día, el anillo de cumplimiento, su desglose IA/libres y el cálculo de
  adherencia de Progreso y Nutrición.
- FIX: se guarda una FOTO de la distribución en el momento de generar cada semana
  (`S.weekPlans`, con el lunes como clave), tanto en la vía offline como al aplicar el plan de
  Claude. Al pintar se usa `planForWeek(off)`: la foto de esa semana si existe; si no, solo para la
  semana actual y futuras se usa la del perfil. Para semanas PASADAS sin foto se devuelve `null` y
  no se proyecta nada — es preferible no mostrar previsión a inventar una retroactiva. Ese día se
  muestra como "Sin registro", explicando que la semana es anterior a la planificación actual.
- MIGRACIÓN DE DATOS EXISTENTES: las semanas generadas antes de v67 no tienen foto, así que se
  reconstruye a partir de la propia agenda (los días con sesión guardada SON la previsión real de
  aquella semana). Se ejecuta una sola vez, nunca sobrescribe una foto existente y no borra nada.
- VERIFICADO EN NAVEGADOR REAL (Playwright/Chromium, iPhone 12 mini, TZ Europe/Madrid) con el
  escenario reportado —se entrenó lunes y miércoles, y después se cambió la distribución a M-J-S—:
  · ANTES: martes, jueves y sábado aparecían como "IA planificada" en la semana pasada, el viernes
    (que sí estaba previsto) como descanso, y la adherencia salía 2/5 = 40%.
  · AHORA: solo el viernes figura como previsto no realizado, y la adherencia es 2/3 = 67%.
- VERIFICADO ADEMÁS: 18 pruebas nuevas (la previsión pasada no se contamina, la actual sí usa la
  del perfil, el detalle del día no muestra sesiones fantasma, lo realizado se conserva, adherencia
  correcta por semana, semanas sin datos no generan previsión, y la migración reconstruye desde la
  agenda sin pisar fotos existentes). **Control positivo: con la lógica anterior fallan 11 de esas
  pruebas; con el arreglo, 0.**
- FLUJO DE USO REAL VERIFICADO (test-flujo-domingo.js, 24 comprobaciones): se simula el
  procedimiento habitual —domingo por la tarde, con el entreno del día ya registrado: cambiar la
  vista a la semana siguiente, modificar la distribución, ajustar material y aplicar el plan de
  Claude— confirmando que la SEMANA EN CURSO no se ve afectada: conserva su distribución, sus
  sesiones completadas y su adherencia, no aparecen días "planificados" fantasma con la nueva
  distribución, y las sesiones nuevas se crean todas en la semana siguiente. El mensaje para Claude
  se construye para la semana siguiente.
  IMPORTANTE: el orden importa. La foto se toma de la semana que se está VIENDO, así que hay que
  cambiar la vista a la semana siguiente ANTES de modificar la distribución y generar (que es como
  se hace habitualmente). Generar sin cambiar antes de vista regeneraría la semana en curso con la
  distribución nueva — es lo correcto si eso es lo que se quiere, y la app avisa antes de sustituir
  una sesión ya marcada como completada.
- Total: 139 comprobaciones (core 28, v64 24, v65 25, v66 20, v67 18, flujo domingo 24), 0 fallos.

## v66: CORRECCIÓN CRÍTICA — la agenda se desplazaba un día si se usaba la app de madrugada
- SÍNTOMA REPORTADO: todos los registros aparecían movidos un día a la derecha (lo hecho el lunes
  se mostraba en el martes, y así con todos los días).
- CAUSA (bug antiguo, latente desde el principio, no introducido por v64/v65): `fmt()` —la función
  que convierte una fecha en la clave de día que usa toda la app— usaba `toISOString()`, que
  convierte a UTC. Pero `weekDates()` construye fechas LOCALES conservando la hora actual. En
  España (UTC+1 en invierno, UTC+2 en verano), al abrir la app entre las 00:00 y las 01:00/02:00,
  la fecha en UTC es todavía la del día anterior, así que TODAS las claves de la semana retrocedían
  un día y la agenda guardada aparecía una columna a la derecha. Fuera de esa franja horaria
  funcionaba bien, por eso no se había detectado antes.
- REPRODUCIDO Y VERIFICADO EN NAVEGADOR REAL (Playwright/Chromium con `timezoneId:'Europe/Madrid'`
  y el reloj congelado a las 00:30): con el código anterior, una sesión guardada el lunes 2026-07-27
  aparecía bajo la columna "Martes" y "hoy" se calculaba como el día anterior; con el arreglo,
  aparece bajo "Lunes" y "hoy" es correcto.
- FIX: nuevo formateador `ymd(d)` que compone la fecha a partir de los componentes LOCALES
  (`getFullYear`/`getMonth`/`getDate`), más `todayKey()`. `fmt()` pasa a usarlo, y se han convertido
  las 13 apariciones del patrón `toISOString().split('T')[0]` que quedaban en el archivo:
  `inferProgramStart`, `weekKeyOf`, `computeStats`, el parseo de Salud (JSON y XML), los entrenos
  del XML, la fecha de los marcadores manuales, la marca de última importación y el nombre del
  archivo de copia de seguridad. Ya no queda ninguna clave de día generada en UTC, y hay una prueba
  que lo verifica para que no vuelva a colarse.
- TUS DATOS ESTÁN INTACTOS: el fallo era de PRESENTACIÓN, no de guardado. Las sesiones se guardaron
  siempre con la clave del día correcto; lo que fallaba era la fecha con la que se dibujaban las
  columnas del calendario al abrir la app de madrugada. Al actualizar, todo vuelve a verse en su
  día. (Único matiz: una sesión REGISTRADA entre las 00:00 y las 02:00 sí pudo guardarse en el día
  anterior; si ves alguna descolocada, es de esas. No se toca ningún dato automáticamente.)
- VERIFICADO: 20 pruebas nuevas de regresión con reloj y zona horaria simulados (el lunes es el
  lunes a las 09:00, 18:00, 23:50, 00:30 y 01:45; `todayKey` correcto de madrugada; la sesión del
  lunes cae en la columna del lunes a cualquier hora; `weekKeyOf` no retrocede; y ninguna clave se
  genera ya con `toISOString`). **Control positivo: con el código anterior fallan 5 de ellas, con el
  arreglo 0.** El test lleva un guardarraíl que pide ejecutarlo con `TZ=Europe/Madrid`.
- De paso se corrigió el MISMO error en mis propios ficheros de prueba, que calculaban las fechas
  esperadas con `toISOString()` y daban un falso fallo al ejecutarse en horario español de madrugada.
- Total: 97 comprobaciones (core 28, v64 24, v65 25, v66 20), 0 fallos.

## v65: la resistencia de banda se detecta en TODOS los ejercicios, no solo en algunos
- SÍNTOMA REPORTADO: en varios ejercicios propuestos con banda, el reproductor seguía mostrando el
  campo de "kg" (que quedaba vacío) en vez del selector de resistencia, y al registrar la sesión no
  se reflejaba qué banda se había usado. Solo funcionaba en algunos ejercicios.
- CAUSA: `isBandExercise()` (v62) deducía si un ejercicio era de banda SOLO consultando la base de
  ejercicios por nombre exacto. Eso dejaba fuera tres casos, todos frecuentes:
  1. **Ejercicios propuestos por Claude** cuyo nombre no coincide exactamente con ninguna entrada de
     EXDB (p. ej. "Remo sentado con banda elástica"): no se encontraba, el equipo quedaba vacío y no
     se detectaba. Este es el caso más habitual al adaptar la semana con Claude.
  2. **Ejercicios que admiten banda Y otro material** ("Curl de bíceps", "Elevaciones laterales",
     "Elevación frontal"): si el usuario tiene mancuernas además de bandas, se descartaban como
     ejercicio de banda aunque la sesión pidiera explícitamente "banda media".
  3. **Nunca se leía la carga propuesta**, que es la señal más fiable de cómo se va a hacer HOY ese
     ejercicio.
- FIX: `isBandExercise()` ahora prioriza lo que dice LA SESIÓN sobre lo deducido de la base:
  (1) si la carga propuesta menciona banda/goma/elástica → es de banda; (2) si lo dice el nombre →
  es de banda; (3) si no, se mantiene la deducción anterior por EXDB (banda como único material
  compatible disponible). Comparación insensible a tildes y con sinónimos.
- `suggestedBand()` también se amplía: busca la resistencia en la carga, el nombre Y la descripción
  (Claude la escribe donde le encaja) y entiende sinónimos habituales (suave/ligera = baja,
  fuerte/dura = alta), respetando siempre las resistencias que el usuario tiene configuradas.
- NO se rompe lo que ya iba bien: un "Curl de bíceps" propuesto con "12 kg por mancuerna" sigue
  registrándose en kg; los ejercicios de mancuerna nunca se confunden con banda.
- VERIFICADO: 25 pruebas nuevas cubriendo los tres casos que fallaban, los casos de kg que deben
  seguir igual, los ejercicios de banda de la base, la banda sugerida desde carga/nombre/descripción
  y con sinónimos, y la integración completa (reproductor y plantilla de registro). **Control
  positivo: con la lógica anterior fallan 9 de esas pruebas; con el arreglo, 0** — el bug reportado
  queda reproducido y corregido. Verificación en navegador real (Playwright/Chromium, iPhone 12
  mini): "Curl de bíceps · banda media" y "Remo sentado con banda elástica · banda alta" muestran
  ambos el selector de resistencia y ningún campo de kg, y el registro guarda `banda:"media"`.
- Total: 77 comprobaciones (test-core 28, v64 24, v65 25), 0 fallos, sin desbordamiento.

## v64: instrucciones de texto libre en todos los flujos de generación y adaptación
- QUÉ RESUELVE: había cosas que ningún ajuste predefinido podía expresar ("el jueves solo tengo
  25 minutos", "añade un día de carrera suave", "hoy me molesta el hombro, cambia los press",
  "esta semana sin saltos"). Ahora hay un campo de texto libre en los tres puntos donde se pide
  un plan, y alimenta tanto la vía offline como la de Claude.
- DÓNDE: tres campos que cubren los seis flujos (cada uno sirve a su versión offline y a la de IA):
  · Perfil → "💬 Instrucciones adicionales": generar/adaptar SEMANA (offline y con Claude).
  · Modal "Modificar sesión": adaptar UNA sesión (offline y con Claude).
  · Modal "Generar sesión IA": crear una sesión suelta (offline y con Claude).
- CON CLAUDE: el texto se inyecta literal en el mensaje, en un bloque marcado como INSTRUCCIONES
  ADICIONALES DEL USUARIO, indicando que tienen PRIORIDAD sobre las preferencias generales y que,
  si algo contradice al resto del mensaje, mande la instrucción libre y lo explique en "meta".
- OFFLINE, CON HONESTIDAD: el generador offline NO interpreta lenguaje natural — hacerlo con
  coincidencia de palabras sería adivinar y fallaría con frases como "no quiero reducir el tiempo".
  En vez de fingirlo, la nota se guarda adjunta a la sesión y se muestra al entrenar (en la vista
  de sesión y en el reproductor guiado), y un aviso bajo el campo lo dice claramente: "el generador
  offline no interpreta texto libre: para que se aplique de verdad, usa el botón de Claude". El
  aviso aparece en vivo mientras se escribe, antes de pulsar nada.
- La nota queda adjunta a la sesión también cuando se aplica la respuesta de Claude, para que quede
  constancia de lo que se pidió, y sobrevive a una adaptación posterior por material si no se
  escribe una nueva.
- Límite de 600 caracteres (cuota de localStorage) y escapado de HTML al mostrarla.
- VERIFICADO: 24 pruebas nuevas (los 3 campos y sus avisos existen; la nota llega al prompt en los
  3 flujos de IA y no se añade la sección si está vacía; se adjunta a la sesión en los 3 flujos
  offline; el aviso menciona que offline no la interpreta y dirige a Claude; se muestra al entrenar;
  se escapa el HTML; se recorta a 600; una nota en blanco se ignora) + comprobación visual real con
  Playwright/Chromium en iPhone 12 mini a tamaño de letra normal y máximo: sin desbordamiento en
  perfil, sesión, modificar, generar y calendario.
- NOTA SOBRE LA VERIFICACIÓN: el entorno de trabajo se reinició durante esta sesión y se perdieron
  los ficheros de test acumulados de v54-v63 (los archivos entregados no se vieron afectados). Se
  reconstruyó `test-core.js`, que cubre los invariantes no negociables: persistencia aditiva con un
  usuario veterano completo (21 campos, incluidos limitaciones, bandas/anclaje, cargas reales,
  dolor/fatiga, rangos de nutrición, weightLog y notas de sesión), arranque de usuario nuevo,
  escapado HTML, la regla de v63 sobre `display:none` y la ausencia de `class` duplicados. Total
  actual: 52 comprobaciones, 0 fallos. Las suites específicas de v55-v63 habrá que rehacerlas si se
  quiere volver a esa cobertura.

## v63: refactor de estilos inline a clases CSS (con verificación pixel a pixel)
Pendiente desde v56, cuando se aplazó por no poder verificar el resultado visualmente. Con
Playwright disponible desde v57, ya era abordable con garantías.

- POR QUÉ ERA DELICADO: 93 de los 282 atributos `style=""` estaban en etiquetas que YA tenían
  `class=""`. Un buscar/reemplazar ingenuo crea un SEGUNDO atributo `class`, el navegador se queda
  con uno de los dos y la clase original (`card`, `chip`, `note`…) desaparece en silencio, rompiendo
  el layout sin que ningún test de lógica lo detecte.
- SOLUCIÓN: el script de refactor FUSIONA la utilidad dentro del `class` existente
  (`class="card" style="margin-top:8px"` → `class="card mt-8"`), nunca crea un atributo nuevo, y
  aborta si detecta cualquier `class` duplicado. Las utilidades se declaran al FINAL de la hoja de
  estilos para conservar la precedencia que tenía el inline frente a reglas anteriores.
- RED DE SEGURIDAD (lo que hacía viable el refactor): baseline de 22 capturas a pantalla completa
  (11 pantallas/estados × 2 tamaños de letra: normal y "Máximo"), comparadas pixel a pixel tras cada
  lote. Incluye calendario, sesión (cerrada/abierta/con buscador), progreso, nutrición, perfil, hoja
  de registro, reproductor guiado, modal de modificar y puente con Claude. Se validó el comparador
  en ambos sentidos: da "idénticas" sin cambios, y detecta un cambio deliberado de 1px en el margen
  de `.card` (20 de 22 capturas marcadas). Para que fuera determinista hubo que congelar animaciones
  y transiciones durante la captura (las figuras de ejercicio y el fade de pestaña se captaban en
  fotogramas distintos).
- REGRESIÓN REAL DETECTADA Y CORREGIDA EN EL PROCESO: el primer lote convirtió
  `style="display:none"` en `class="hide"` y el comparador detectó que la pantalla de Progreso se
  acortaba 710px. Causa: la app muestra esas tarjetas con `el.style.display=''`, que limpia el
  estilo inline pero NO puede desactivar una clase, así que la tarjeta de progresión de carga
  quedaba oculta para siempre. `display:none` se excluyó del refactor y queda documentado.
- RESULTADO: 282 → 207 estilos inline (−27%); los casos delicados `class`+`style` bajan de 93 a 37
  (−60%); 75 conversiones en 3 lotes (espaciado/layout, contenedores, color/tipografía), cada uno
  verificado por separado. Nuevas utilidades: `.mt-4/6/8/9/10/12/16`, `.mb-8/9/10/11/12`, `.my-8`,
  `.w100`, `.flex1`, `.flexrow`, `.gap8`, `.pad-exsec`, `.box-sub`, `.nodec`, `.ul-tight`,
  `.c-free`, `.c-stand`, `.fw6`, `.c-text`.
- 9 pruebas nuevas de integridad estructural y de regresión: sin `class` duplicados, todas las
  utilidades usadas están definidas, los elementos que el JS muestra/oculta no llevan el display en
  una clase, y las tarjetas de progresión y de salud siguen mostrándose y ocultándose según haya
  datos. Verificado que este test DETECTA la regresión si se reintroduce.
- Herramientas añadidas al flujo de trabajo (no se despliegan): `visual-baseline.js`,
  `visual-diff.js` y `refactor-css.js`, reutilizables para futuros cambios de maquetación.
- Las 161 comprobaciones previas siguen en verde: 170 en total, 0 fallos, y las 22 capturas son
  pixel-idénticas al estado anterior al refactor.

## v62: registro por tipo de banda y ejercicios de banda sin anclaje
Dos problemas reportados sobre el entrenamiento con bandas elásticas.

### 1. El registro no tenía en cuenta QUÉ banda se usaba
- SÍNTOMA: al hacer un ejercicio con banda, el reproductor mostraba un campo "kg" que quedaba
  vacío (una banda no tiene peso en kg) y solo se registraban las repeticiones. La resistencia
  usada (baja/media/alta) se perdía, así que ni el registro, ni la plantilla de notas, ni el
  historial que se envía a Claude sabían con qué banda se había entrenado — imposible progresar.
- FIX: en ejercicios de banda, el campo "kg" se sustituye por un SELECTOR de resistencia
  (baja/media/alta, limitado a las que el usuario tiene en su perfil), preseleccionado con la banda
  que proponía la sesión. La serie se guarda como `{reps, banda}` y `fmtSets()` la formatea como
  "banda media × 18, 16, 14". Como todo el resto de la app ya usaba `fmtSets`, la banda se propaga
  automáticamente a: pantalla de fin de sesión, plantilla de cargas del registro (v59), historial y
  el bloque "CARGAS REALES serie a serie" del prompt de Claude.
- `isBandExercise()` solo trata un ejercicio como "de banda" si es exclusivo de banda con el
  material del usuario: si tiene mancuernas y el ejercicio admite ambas (p. ej. curl de bíceps), se
  sigue registrando en kg. El registro en kg no cambia en nada.

### 2. Se proponían ejercicios que exigen anclar la banda
- SÍNTOMA: con bandas seleccionadas se proponían ejercicios que requieren anclarla a una puerta,
  barra o poste, sin que el usuario tenga dónde hacerlo.
- FIX: se marcan en la base los 6 ejercicios que dependen de un anclaje externo (`anc:1`): jalón,
  face pull, press Pallof, aperturas, leñador y curl femoral con banda. Los otros 12 de banda se
  pueden hacer pisándola o sujetándola con el cuerpo y no se tocan.
- Nueva pregunta en Perfil → Bandas elásticas: "¿Puedes anclar la banda a un punto fijo?" con dos
  opciones ("No, solo pisarla o sujetarla" / "Sí, puerta, barra…"). **Por defecto: NO**, que es lo
  más restrictivo y evita proponer algo que no se pueda hacer.
- Sin anclaje, esos 6 ejercicios se excluyen del generador offline (centralizado en
  `pickExercises`, así que cubre los tres flujos de generación) y de la adaptación por material de
  v58. En el buscador manual de sustitución se marcan con ⚓ pero NO se bloquean, siguiendo el
  mismo criterio que las limitaciones de v56: ahí el usuario elige deliberadamente y puede tener
  un anclaje puntual.
- El prompt a Claude refleja la restricción: sin anclaje se le indica explícitamente que no
  disponemos de ningún punto donde anclar, se listan los ejercicios a evitar y se le pide explicar
  cómo pisar o sujetar la banda; con anclaje, se le indica que sí puede proponerlos. También se le
  pide siempre indicar la banda (baja/media/alta), no un peso en kg.
- VERIFICADO: 35 pruebas nuevas (formato de banda uniforme y variable, registro en kg intacto,
  detección de ejercicio de banda con y sin mancuernas, banda sugerida según carga propuesta y
  resistencias disponibles, los 6 ejercicios marcados y los otros no, 40 generaciones sin ningún
  ejercicio anclado con el ajuste en "No", sí aparecen con "Sí", adaptación por material coherente,
  y ambas variantes del prompt) + verificación visual real con Playwright/Chromium en iPhone 12
  mini: el reproductor muestra el selector "banda baja/media/alta" y ningún campo kg, al completar
  la serie guarda `{reps:"15", banda:"alta"}`, y la plantilla del registro muestra "Remo con banda:
  banda media × 18, 16, 14". Las 126 comprobaciones previas siguen en verde: 161 en total, 0 fallos.

## v61: la progresión de carga lista TODOS los ejercicios registrados (no solo los de 2+ sesiones)
- SÍNTOMA REPORTADO: en "Progresión de carga" (pestaña Progreso) solo se veían dos ejercicios en
  el selector, sin poder elegir otros; no quedaba claro si faltaban datos o si fallaba la app.
- CAUSA (no era de visualización): `exercisesWithLoggedSets()` filtraba con `n>=2`, así que un
  ejercicio solo aparecía en el selector si tenía carga registrada en 2 o más sesiones distintas.
  Los registrados una sola vez quedaban invisibles. Reproducido: con 6 ejercicios registrados (2
  con 2 sesiones, 4 con 1), el selector mostraba solo los 2 — exactamente el síntoma descrito.
- FIX: el selector ahora lista TODOS los ejercicios con al menos una sesión con carga registrada
  (umbral `n>=1`), ordenados por nº de sesiones (los que ya tienen gráfica primero) y luego
  alfabéticamente. Cada opción muestra su nº de sesiones, p. ej. "Press con mancuernas (2
  sesiones)", "Curl de bíceps (1 sesión)".
- Al elegir un ejercicio con una sola sesión, en vez de esconderlo o dar un mensaje seco, se
  muestra su carga registrada ("Carga registrada hasta ahora: 10 kg") y un aviso claro de que la
  gráfica de evolución aparece a partir de la 2ª sesión. Con 2+ sesiones se dibuja la gráfica como
  antes. La nota de la tarjeta se actualizó en consecuencia.
- Se añade `loggedSessionCount()` (nº de sesiones con carga por ejercicio) para etiquetar el
  selector.
- VERIFICADO: 19 pruebas nuevas (los 6 ejercicios aparecen y no solo 2; orden por nº de sesiones;
  conteo correcto; selector poblado y etiquetado; ejercicio de 1 sesión muestra carga + aviso sin
  ocultarse; ejercicio de 2 dibuja gráfica; historial vacío mantiene la tarjeta oculta) +
  verificación visual real con Playwright/Chromium en iPhone 12 mini confirmando los 6 ejercicios
  en el selector, el mensaje del de 1 sesión y la gráfica del de 2, sin overflow. Se actualizó la
  prueba de v56 que codificaba el umbral antiguo (n>=2) al nuevo comportamiento. Las 107
  comprobaciones previas siguen en verde: 126 en total, 0 fallos.

## v60: el Análisis del entrenador muestra un único análisis vigente (no acumula semanas)
- BUG REPORTADO: al adaptar la semana y pegar la respuesta de Claude, el "Análisis del entrenador"
  (pestaña Progreso) conservaba el texto de la semana anterior y añadía el nuevo debajo, dejando
  dos análisis a la vista y generando dudas sobre cuál era el vigente.
- CAUSA: `applyBridgePlan` usaba `appendInsight()` para las tres piezas del análisis
  (`analisis_progreso`, fase del mesociclo y cardio), y esa función ACUMULA entradas (solo limitaba
  el tamaño total a 4000 caracteres). Diseño heredado de cuando se quería un histórico de análisis;
  en la práctica confunde.
- FIX: al aplicar un plan, el análisis se RECONSTRUYE desde cero con solo las piezas de la
  adaptación actual (análisis + fase + cardio de ESE plan), reemplazando el anterior. Un único
  análisis vigente. No se pierde nada del historial de lo realizado: eso vive aparte en `S.history`
  y se le sigue enviando a Claude en cada adaptación, así que su análisis ya tiene en cuenta la
  progresión previa — que es justo lo que se pedía ("un solo análisis, pero teniendo en cuenta el
  historial"). Si un plan no trae análisis nuevo, se conserva el anterior en vez de vaciar el panel.
- `appendInsight()` queda sin uso en el flujo de aplicar plan (se mantiene definida; los tests de
  su límite de tamaño siguen pasando).
- VERIFICADO: 12 pruebas nuevas (un plan reemplaza el análisis anterior; dos adaptaciones seguidas
  dejan solo la última; no se acumulan líneas de "Fase del mesociclo"; el historial de lo realizado
  queda intacto; un plan sin análisis no vacía el panel; renderProg pinta el vigente) + verificación
  visual real con Playwright/Chromium en iPhone 12 mini partiendo de un estado con análisis previo,
  confirmando que tras adaptar solo se ve el análisis nuevo (con su fase y cardio) y no el anterior,
  sin overflow. Las 95 comprobaciones previas (v54-v59) siguen en verde: 107 en total, 0 fallos.

## v59: la plantilla de registro vuelca las cargas REALES, no lo previsto
- BUG REPORTADO: al finalizar la sesión guiada, el reproductor muestra y guarda las cargas reales
  (peso×reps por serie). Pero al abrir el registro y pulsar "Plantilla cargas", se volcaba lo
  PREVISTO (series×reps·peso de la sesión), ignorando lo que se acababa de registrar. Resultado:
  las notas contradecían lo que la app decía haber guardado, generando dudas sobre qué quedaba
  realmente registrado.
- CAUSA: `insertLoadTemplate` leía `ex.series`/`ex.reps`/`ex.peso` (lo propuesto) y no tocaba
  `sess.sets`, que es donde el reproductor ya guardaba las cargas reales (desde v52) con la
  estructura `[{nombre, series:[{kg,reps}...]}]`.
- FIX: `insertLoadTemplate` ahora, para cada ejercicio, vuelca las cargas REALES si el reproductor
  las registró (usando el mismo `fmtSets()` que la pantalla de fin de sesión, así el texto coincide
  exactamente con lo que se vio al terminar), y solo cae a lo previsto —marcándolo como "(previsto
  — sin registrar)"— para los ejercicios sin registro real. La cabecera de la plantilla indica de
  qué se trata ("Cargas reales registradas en la sesión guiada" vs. el "✓ según lo previsto" de
  antes). Si no hay ningún registro real (p. ej. sesión no hecha con el reproductor), el
  comportamiento anterior con ✓ se mantiene intacto.
- MEJORA AÑADIDA: al abrir el registro justo tras finalizar la sesión guiada, si hay cargas reales
  y las notas están vacías, la plantilla real se AUTOCARGA (no hay que pulsar el botón). Así, en el
  momento exacto de la confusión reportada —acabas de ver tus cargas y abres el registro— ves ya
  reflejado lo que hiciste. El botón, además, se llama "＋ Cargas reales" cuando hay registro real
  y "＋ Plantilla cargas" cuando no.
- VERIFICADO: 10 pruebas nuevas (vuelca real y no previsto; cae a previsto sin registro; registro
  parcial mezcla real + "sin registrar"; autocarga en openLog; autocarga solo con notas vacías) +
  verificación visual real con Playwright/Chromium en iPhone 12 mini confirmando que tras finalizar
  se ve "Press con mancuernas: 18×10, 18×9, 18×8, 16×8 / Sentadilla goblet: 24 kg × 10, 10, 9, 8"
  (lo real) y no lo previsto (16/20 kg), sin overflow. Las 85 comprobaciones previas (v54-v58)
  siguen en verde: 95 en total, 0 fallos.

## v58: adaptación por cambio de material que conserva la sesión (no la rehace)
- CAMBIO DE COMPORTAMIENTO SOLICITADO: hasta ahora, "Modificar sesión" por cambio de material
  —tanto offline como con Claude— construía una sesión NUEVA desde cero, descartando los
  ejercicios que ya había. Si tenías press y sentadilla y solo cambiabas de gimnasio a mancuernas,
  podías perder ejercicios que tenían variante perfecta con el nuevo material, rompiendo la
  coherencia de la semana propuesta. Ahora se ADAPTA la sesión conservando su estructura.
- MOTOR OFFLINE (`adaptExerciseToEquip`/`adaptSessionToEquip`, reescritura de
  `regenerateDayOffline`): para cada ejercicio de la sesión prevista decide entre tres casos:
  (a) sigue siendo viable con el material de hoy → se MANTIENE igual (solo se actualiza la pista de
  carga al nuevo material); (b) no es viable pero existe una variante EQUIVALENTE de la misma
  familia (mismo patrón de movimiento + mismo grupo muscular principal) que sí usa el material
  disponible → se sustituye por esa variante conservando series/reps/descanso/RIR/tempo y su
  explicación (p. ej. Press de banca→Press con mancuernas, Sentadilla con barra→Sentadilla goblet,
  Remo con barra→Remo con mancuerna); (c) no hay equivalente → solo entonces se rellena ese hueco
  con un ejercicio fresco del generador, evitando duplicar lo que ya se conserva. Al terminar
  muestra un resumen de qué se mantuvo, qué se adaptó y qué se sustituyó.
- VÍA CON CLAUDE (`modifyWithClaude`): el mensaje ahora incluye la lista de ejercicios que YA
  estaban previstos para hoy y una instrucción explícita de "adapta, no rehagas": conservar cada
  ejercicio viable, sustituir solo los inviables por su variante equivalente más parecida con el
  material disponible manteniendo la prescripción, y NO cambiar los que ya son viables solo por
  variar. Se le pide además explicar en la descripción de cada ejercicio adaptado que es la
  variante del original para ese material. Así ambas vías (offline e IA) dan el mismo tipo de
  resultado coherente.
- Los bloques AMRAP/EMOM/circuito se conservan tal cual (no se intenta trocearlos por material).
- VERIFICADO: 25 pruebas unitarias y e2e nuevas (mantener viable, convertir barra→mancuerna en
  empuje/pierna/tirón conservando prescripción, caída a variante corporal o replace cuando solo
  hay peso corporal, no duplicar cuando dos ejercicios colapsarían al mismo, resumen al usuario, y
  presencia de la sesión actual + instrucción de adaptar en el prompt de Claude). Verificación
  visual real con Playwright/Chromium en iPhone 12 mini: se cargó una sesión de 3 ejercicios de
  barra, se pidió adaptar a solo mancuernas, y se confirmó que los tres se convirtieron a su
  equivalente con mancuerna (0px de overflow, estructura y descripciones correctas). Durante esa
  verificación se detectó y corrigió un fallo del propio script de prueba (asignar `window.MOD` en
  vez de la variable `MOD` del módulo) — no era un bug de la app, pero confirma el valor de probar
  el flujo real y no solo las funciones aisladas.
- Las 60 comprobaciones automáticas previas (v54-v57) siguen en verde: 85 en total, 0 fallos.

## v57: corrección real de desbordamiento de marcadores + mejoras de alineación
- BUG REPORTADO POR EL USUARIO: en iPhone 12 mini, algunos marcadores se salían del recuadro.
  Confirmado con Playwright (Chromium real, viewport 375×812, DPR3, fuente al "Máximo"): la
  tarjeta de Marcadores de Salud desbordaba hasta **139px** en VO₂max y "kcal activas/día", los
  dos que llevan flecha de tendencia (▲/▼). Causa raíz: `.stat` es una celda de grid/flex sin
  `min-width:0`, así que en vez de encogerse al ancho de columna disponible, empuja la fila entera
  fuera de la pantalla; lo agrava que la flecha de tendencia fuerza `white-space:nowrap`.
- FIX: `min-width:0` en `.stat` (deja que la celda se encoja) + `overflow-wrap:break-word` en
  `.stat-v`/`.stat-l` (el texto que no cabe se rompe en vez de salirse). Afecta a la vez a los
  marcadores de Salud, Progreso, Nutrición y Logros porque todos comparten la misma clase — un
  solo arreglo centralizado, no cuatro parches. Añadido además un ajuste de tamaño base para
  pantallas ≤380px (iPhone SE/12 mini), colocado con cuidado DESPUÉS de la regla `!important` de
  escalado de fuente existente para que realmente gane la cascada (una primera versión del ajuste
  se colocó antes por error y quedaba anulada en silencio; se detectó y corrigió antes de
  entregar).
- VERIFICADO CON NAVEGADOR REAL, no solo razonamiento: se instaló Playwright+Chromium y se
  reprodujo el bug exacto (139px de overflow) revirtiendo el fix temporalmente, confirmando que
  el test lo detecta; luego se restauró el fix y se confirmó 0px de overflow en las 5 pantallas
  principales más 5 estados adicionales (sesión colapsada/expandida, buscador de sustitución
  abierto, hoja de registro con los chips de fatiga/dolor de v55, tarjeta de limitaciones), con
  datos de prueba deliberadamente exigentes (fuente al máximo, marcadores con tendencia, rango de
  calorías, limitaciones activas).
- MEJORA ADICIONAL encontrada durante la revisión visual (no era overflow, pero sí un defecto real
  de diseño): en la vista de sesión, cuando la frase de carga (`peso`) es larga —el motor offline
  ya proponía frases completas tipo "elige de tus mancuernas (8–24 kg) la que te deje RIR 1-3;
  cuando completes todas las series..."—, se concatenaba en la misma línea compacta que
  series×reps·descanso·RIR·tempo, sobrecargándola, y el círculo numerado del ejercicio quedaba
  centrado verticalmente respecto a un bloque de texto que ahora podía ocupar 5-6 líneas, en vez
  de alineado arriba junto al título. Se separó la carga a su propia línea destacada (mismo
  patrón 🏋 que ya usa el reproductor guiado) y se cambió `.ex-h` a `align-items:flex-start`.
- Validado: sintaxis JS, 0 `api.anthropic.com`, etiquetas balanceadas, y las 60 comprobaciones
  automáticas previas (persistencia, gestión de datos, v55, v56) siguen en verde tras estos
  cambios de CSS/maquetación — no se tocó ninguna lógica de datos.

## v56: progresión de carga, sustitución libre de ejercicios y primeras clases CSS
- PROGRESIÓN DE CARGA (nueva tarjeta en Progreso): usa los `sets` (kg×reps serie a serie) que ya
  se guardan desde el reproductor guiado, sin ningún registro nuevo que rellenar. Un selector lista
  los ejercicios con carga numérica registrada en ≥2 sesiones distintas y dibuja la carga máxima
  por sesión a lo largo del tiempo (reutiliza `sparkline()`, la misma que ya se usaba para los
  marcadores de salud). Si no hay datos suficientes, la tarjeta se mantiene oculta en vez de
  mostrar un hueco vacío.
- BÚSQUEDA Y SUSTITUCIÓN LIBRE DE EJERCICIOS: hasta ahora "Alternativas" solo mostraba 1-2 opciones
  curadas para ~11 familias de ejercicios (`ALT`). Se añade "🔍 Buscar otro ejercicio" en cada
  ejercicio de la sesión, con un desplegable de TODOS los ejercicios compatibles (mismo patrón de
  movimiento y equipo disponible) de la base de 64. Los que caen en una zona marcada como
  limitación o con dolor reciente (v55) se marcan con ⚠, pero siguen siendo elegibles — es aviso,
  no bloqueo; la decisión es del usuario. La sustitución conserva series/reps/descanso originales
  y guarda el ejercicio propuesto en `_orig` la primera vez, igual que ya hacía "Alternativas".
- MODO ENTRENAMIENTO SIMPLIFICADO: revisado el reproductor guiado existente (`renderPlayer`) y ya
  cubre exactamente lo pedido — un ejercicio a la vez, ilustración, serie, carga, descanso y botón
  grande de acción. No se ha duplicado como función nueva porque ya existe; construir una segunda
  versión habría sido redundante.
- ESTILOS INLINE → CLASES CSS: medido antes de tocar nada. De 284 atributos `style=""` en el
  archivo, 91 comparten etiqueta con un `class=""` ya existente — sustituir esos a ciegas con
  buscar/reemplazar duplicaría el atributo `class` (HTML inválido; el navegador se queda con uno
  de los dos y la clase original —`card`, `chip`, `note`...— desaparece en silencio, rompiendo el
  layout sin que ningún test lo detecte, porque son pruebas de lógica/datos, no visuales). Se
  añaden las clases de utilidad (`.mt-6`, `.mt-8`, `.mt-9`, `.mt-10`, `.mt-12`, `.mt-16`, `.w100`,
  `.flex1`, `.hide`) y se aplican solo a las 9 ocurrencias verificadas como seguras (sin `class`
  previo en la misma etiqueta, confirmado por script antes y después con diff línea a línea). El
  resto de la limpieza de estilos inline queda pendiente y requiere revisión caso a caso con
  verificación visual real (abrir la app y comprobar cada pantalla), no un barrido automático.
- WEB WORKER PARA XML DE SALUD: se mantiene fuera, igual que en v54/v55. Sigue sin haber
  confirmación de que el `export.xml` de Apple Health llegue a congelar Safari en uso real; añadir
  un Worker sin ese problema confirmado es complejidad especulativa.
- Validado: sintaxis JS, 0 `api.anthropic.com`, etiquetas balanceadas (div/script/svg/select/
  details), diff exacto del refactor de CSS confirmando que solo cambiaron las 9 líneas esperadas,
  y 17 pruebas nuevas (ejercicios con carga suficiente/insuficiente aparecen o no en la lista,
  orden cronológico de la progresión, sets sin kg numérico no cuentan, render con y sin datos,
  compatibilidad por patrón/equipo, sustitución conserva la prescripción y marca `_orig`, aviso ⚠
  visible con limitación activa) sobre las 43 previas de v54/v55: 60 comprobaciones, 0 fallos.

## v55: limitaciones/lesiones, fatiga acumulada y calorías como rango
- LIMITACIONES Y LESIONES (nueva tarjeta en Ajustes): chips de zona (rodilla, hombro, lumbar,
  muñeca/codo, otra) + nota libre opcional. Se guardan en `S.profile.limitaciones` (aditivo).
  El motor offline (`pickExercises`) excluye automáticamente los ejercicios de mayor carga/impacto
  para esa zona (lista curada por zona, `RISK_EXCLUDE`) en los tres flujos que generan sesión
  offline (semana completa, regenerar día, generar sesión puntual) sin haber tenido que tocar los
  tres sitios por separado: la exclusión vive centralizada dentro de `pickExercises`. Lo mismo se
  comunica a Claude en el prompt semanal como instrucción explícita ("evita o adapta con cuidado
  los ejercicios de... propón alternativas de menor riesgo, no las omitas sin más").
- DOLOR POR SESIÓN: el formulario de registro añade chips de zona con dolor/molestias durante esa
  sesión (independiente de las limitaciones fijas). Los últimos 14 días de dolor reportado se
  suman a las limitaciones fijas del perfil para la misma exclusión de riesgo (`activeRiskAreas`),
  así que una molestia puntual también protege las próximas sesiones sin tener que ir a Ajustes.
  También viaja al prompt de Claude junto al esfuerzo (RPE) que ya se enviaba.
- FATIGA ACUMULADA: el formulario de registro añade "¿Cómo llegabas antes de empezar?"
  (fresco/normal/cansado/agotado). Si 2 de las últimas 3 sesiones registradas fueron
  cansado/agotado, el motor offline aplica una descarga suave automática (1 serie menos por
  ejercicio, RIR más alejado del fallo) y lo indica en el resumen de la sesión — sin renombrarla
  "descarga" (eso sigue reservado a la periodización real del mesociclo) y sin bloquear nada: es
  una sugerencia del motor, no una restricción.
- CALORÍAS COMO RANGO: `nutriPlan`/`buildNutriOffline` devuelven `calorias_min`/`calorias_max`
  (±7% del centro) en vez de una única cifra. El esquema JSON que se le pide a Claude incluye los
  mismos campos opcionales, con instrucción explícita de presentarlo como estimación con margen,
  no como objetivo exacto. `renderNutri` muestra el rango cuando existe y sigue mostrando el valor
  único si el plan (propio o de una copia antigua) no lo trae, para no romper datos existentes.
- REVISIÓN SEMANAL: nueva tarjeta en Nutrición con la adherencia de la semana (reutiliza el mismo
  cálculo que Progreso, ahora en `weekAdherencePct()`) y la tendencia de peso de las últimas ~2
  semanas (`weightTrend()`, comparando la media de los últimos 7 registros con los 7 anteriores).
  El peso se registra automáticamente en `S.weightLog` cada vez que se guarda el perfil (máx. 1
  entrada/día); no es una tabla nueva que rellenar aparte. La nota de tendencia es siempre
  informativa y de baja presión ("si quieres, prueba...", nunca una cifra exacta a cumplir), y con
  menos de 4 registros no se muestra ninguna conclusión en vez de forzar una con pocos datos.
- Validado: 0 `api.anthropic.com`, etiquetas balanceadas, sintaxis JS verificada, y una batería de
  18 pruebas nuevas (exclusión de riesgo con limitación fija y con dolor reciente, ausencia de
  exclusión sin ninguna de las dos, fatiga acumulada activando/no activando el ajuste, rango de
  calorías coherente, tendencia de peso al alza y sin datos suficientes, presencia de las
  limitaciones en el prompt, registro de peso una vez al día) más las 19 del test de persistencia
  (incluye ahora limitaciones, nota, weightLog y dolor/fatiga del historial) y las 5 de gestión de
  datos de v54: 43 comprobaciones, 0 fallos.
- Pendiente para próximas versiones: gráfica de progresión de carga por ejercicio, modo
  entrenamiento simplificado, búsqueda/sustitución de ejercicios con filtro de impacto/dolor
  explícito en la sesión (hoy la exclusión es automática, sin una vista de "cámbiame esto"), Web
  Worker para XML grandes de Salud, y mover los estilos inline a clases CSS reutilizables.

## v54: seguridad, robustez de arranque y copias de seguridad de datos
- SEGURIDAD (XSS): se añade `esc()`, función centralizada de escapado de HTML, y se aplica en
  todos los puntos donde se interpola vía `innerHTML` contenido que puede venir de fuera de la
  app: el JSON pegado desde Claude (nombres/títulos/notas de ejercicio, nutrición, mesociclo,
  mensajes de validación en la vista previa del puente) y el historial de sesiones. Antes, un
  campo `nombre` malicioso en el JSON pegado podía ejecutarse como HTML/JS en la vista de sesión
  o en la vista previa del puente; ahora se muestra siempre como texto. Probado con un plan de
  prueba que incluye `<img onerror=...>` y `<script>` en `titulo`/`nombre`.
- MIS DATOS (Ajustes): nueva tarjeta con "Exportar mis datos" (descarga un JSON con todo `S`),
  "Restaurar copia de seguridad" (sube ese JSON, valida que tenga forma de copia de FitCoach IA
  antes de aplicar, pide confirmación porque sustituye todo) y "Eliminar todos mis datos" (doble
  confirmación, borra `localStorage['fitcoach']`). Hasta ahora no había ninguna vía de salida de
  los datos: si se perdía el icono o se corrompía el almacenamiento, no había forma de recuperar
  nada, lo cual contradecía la convención de no perder datos del usuario.
- ARRANQUE MÁS ROBUSTO ante datos corruptos (antes fallaban en silencio o bloqueaban la app):
  - `load()` distingue ahora "no hay datos" de "los datos no se pudieron leer" (JSON corrupto) y
    en el segundo caso avisa con un aviso visible en vez de arrancar en silencio como si fuera un
    usuario nuevo.
  - `save()` avisa si `localStorage.setItem` falla (cuota llena, modo privado) en vez de perder el
    cambio sin más.
  - `inferProgramStart()` y `weekKeyOf()`/`computeStats()` ignoran ahora claves de fecha con
    formato inválido en vez de lanzar una excepción no capturada que bloqueaba el resto del
    arranque (`renderNutri`, `renderHealth`, etc. dejaban de ejecutarse). Encontrado con un test
    de arranque con historial corrupto; no se había observado en uso real pero es exactamente el
    escenario que "Mis datos → Restaurar" puede introducir si se sube un archivo editado a mano.
  - El registro del service worker ya no falla en silencio: si falla, se avisa en Ajustes ("el
    modo sin conexión no se ha podido activar") en vez de un `catch(()=>{})` mudo.
- PUENTE CON CLAUDE: `applyBridgePlan` pide confirmación explícita antes de sustituir una sesión
  del día que el usuario ya había marcado como completada (antes se sobrescribía sin avisar).
  De paso se corrige un bug real: el bloque que guarda la fase del mesociclo en `S.insight` estaba
  duplicado, y en medio `analisis_progreso` sobrescribía `S.insight` entero en lugar de añadirse,
  así que un plan con mesociclo + análisis podía perder contenido o dejarlo duplicado. Se sustituye
  por `appendInsight()`, que además limita el tamaño total (~4000 caracteres) para que no crezca
  sin límite en localStorage con meses de uso.
- Validado: 0 `api.anthropic.com`, etiquetas balanceadas (div/script/svg), test de arranque con
  DOM stub en Node con un usuario veterano completo (perfil, agenda, historial, baseline, healthLog,
  nutrición, mesociclo, config de material) confirma que se conserva todo tras el version bump, y
  tests específicos de exportar/restaurar/borrar datos y de los dos escenarios de arranque corrupto.
- Pendiente para próximas versiones (no incluido en v54): rangos de calorías con revisión semanal,
  registro de dolor/fatiga por sesión, onboarding de lesiones/limitaciones, Web Worker para XML
  grandes de Salud, y mover los estilos inline a clases CSS reutilizables.

## v53: citas actualizadas al ACSM 2026 Position Stand (evidencia verificada)
- CONTEXTO: en v52 se sustituyó "ACSM 2026 Position Stand" (que entonces no se pudo verificar y
  se creyó inexistente) por el de 2009. Verificación posterior en fuente primaria (acsm.org y la
  ficha del artículo en Medicine & Science in Sports & Exercise) confirma que el ACSM SÍ publicó
  en abril de 2026 un nuevo Position Stand —el primero desde 2009—, "Resistance Training
  Prescription for Muscle Function, Hypertrophy, and Physical Performance in Healthy Adults",
  síntesis de 137 revisiones sistemáticas (>30.000 participantes). v53 lo incorpora como
  referencia principal en las tres ubicaciones (tarjeta Fundamentos, comentario del motor y los
  prompts), con su título real y publicación.
- Fuentes de respaldo actualizadas y verificadas (2024-2026), todas alineadas con el diseño de la
  app: Robinson et al. 2024 (Sports Med; meta-regresión de proximidad al fallo: la hipertrofia
  mejora entrenando más cerca del fallo, la fuerza es similar lejos o cerca → respalda RIR 1-3 en
  hipertrofia); Pelland et al. 2025 (Sports Med; dosis-respuesta de volumen y frecuencia); Morton
  et al. 2018 (proteína, sin cambios: 1,6-2,2 g/kg/día sigue siendo el consenso). Se retiran de la
  redacción las citas de 2009 y las de Schoenfeld/Grgic que quedaban subsumidas por las anteriores.
- Se incorpora a Fundamentos y a los prompts el mensaje central del ACSM 2026: la constancia y el
  esfuerzo pesan más que un plan "perfecto"; bandas, peso corporal y rutinas en casa son plenamente
  eficaces; y llegar al fallo, el tipo de material y la periodización compleja no son
  imprescindibles en el adulto sano. Refuerza el enfoque ya vigente (RIR en vez de fallo, sin
  descargas forzadas, material sin barra).
- Se mantiene la instrucción a Claude de no inventar ni "actualizar" referencias.
- Cambio SOLO de contenido de referencias/explicaciones: no toca el motor, el reproductor, el
  puente ni initState. La persistencia de datos del usuario y el resto de validaciones siguen igual.

## v52: registro por serie, citas verificables y puente con revisión previa
- REGISTRO POR SERIE (reproductor): en cada serie por repeticiones aparecen dos campos kg × reps
  PRELLENADOS con lo propuesto (y con lo que escribiste en la serie anterior del mismo ejercicio):
  si hiciste lo previsto no tocas nada; si difiere, lo corriges en 2 toques. Los ejercicios por
  tiempo ("40s") se registran solos. Al terminar, la pantalla de fin muestra "Cargas registradas",
  se guardan en la sesión del calendario (campo aditivo `sets`) y viajan al historial al registrar.
  El reproductor muestra además "Última vez (fecha): 16 kg × 12, 12, 10" para cada ejercicio con
  marca previa, y el historial de Progreso enseña las cargas de cada sesión.
- El prompt semanal incluye ahora las "CARGAS REALES serie a serie" de cada sesión registrada, con
  instrucción explícita de usarlas como dato principal para la doble progresión (subir de escalón
  de mancuerna al alcanzar el tope de reps en todas las series).
- CITAS VERIFICABLES: se elimina la referencia "ACSM 2026 Position Stand" (no verificable) de la
  tarjeta Fundamentos, del comentario del motor y de los prompts. Se sustituye por fuentes reales:
  ACSM 2009 "Progression Models in Resistance Training" (Med Sci Sports Exerc); Schoenfeld, Ogborn
  & Krieger 2016 (frecuencia, Sports Med) y 2017 (volumen, J Sports Sci); Grgic et al. 2022
  (proximidad al fallo, J Sport Health Sci); Grgic et al. 2018 (descansos, Sports Med); Morton et
  al. 2018 (proteína, Br J Sports Med). El prompt además prohíbe a Claude inventar referencias.
  De paso, la tarjeta Fundamentos ya no menciona "descarga cada 4 semanas" (contradecía el modelo
  de progresión continua de v41).
- PUENTE CON REVISIÓN PREVIA (semanal): "Aplicar plan" pasa a "Revisar y aplicar". Antes de tocar
  el calendario se muestra un resumen por día (título, ejercicios con series×reps y peso, si
  sustituye a una sesión existente), la nutrición y la fase del mesociclo, junto con problemas
  detectados: errores que bloquean (falta sesiones_ia, dia_codigo inválido, ejercicios sin
  nombre/series/reps) y avisos (ejercicio sin "peso", dominadas o barra sin ese material
  configurado). Con problemas, un botón copia una petición de corrección lista para pegar en Claude.
- PEGADO EN UN TOQUE: botón "📋 Pegar respuesta" (navigator.clipboard.readText con gesto del
  usuario, permiso nativo de iOS) en el puente semanal ("Pegar respuesta y revisar") y en los
  paneles Modificar y Generar IA ("Pegar respuesta y aplicar"). El pegado manual sigue disponible.
- Modificar/Generar validan ahora la sesión pegada con el mismo validador (errores y avisos con
  opción de copiar la corrección) en lugar del chequeo mínimo de "ejercicios".
- applyBridge se refactoriza: parseo unificado con looseJSON (se elimina el duplicado) y la
  aplicación real vive en applyBridgePlan(plan), llamada tras confirmar la revisión.
- initState sin cambios; los campos nuevos (sets en schedule/history) son aditivos y opcionales.

## v51: motor y prompts a nivel "entrenador profesional" (bandas, variedad, explicaciones)
- CATÁLOGO offline ampliado de 30 a 64 ejercicios, cada uno con su propia descripción técnica
  (antes había solo 5 textos genéricos por patrón). Bandas pasan de 5 a 18 ejercicios, incluyendo
  trabajo PROPIO de banda que las mancuernas no cubren: face pull, pull-apart, press Pallof,
  leñador, paseo lateral, patada de glúteo, curl femoral tumbado, empuje de cadera, peso muerto
  rumano con banda, press de pecho y aperturas con banda… y por fin pierna con banda (antes 0).
  También más variedad de mancuernas/peso corporal (búlgara, zancada inversa, remo renegado,
  pájaros, curl martillo, flexiones diamante/declinadas, bicho muerto, superman, subida al cajón…).
- SESIONES OFFLINE más profesionales: cada ejercicio incluye ahora "peso" con guía concreta según
  TU material (rango real de tus mancuernas y cuándo subir; cómo ajustar la tensión de la banda),
  descripción técnica específica del ejercicio, reps 12-20 y vuelta lenta en ejercicios de banda
  (curva de tensión), y meta que explica la orientación de la sesión. Calentamiento y vuelta a la
  calma más útiles.
- ANTI-MONOTONÍA (offline): el generador evita (de forma blanda) repetir ejercicios usados en los
  últimos 14 días y también dentro de la misma semana; mantiene la cobertura por patrones. Probado:
  3 sesiones seguidas sin un solo ejercicio repetido.
- PROMPTS IA (semanal, modificar y generar) con principios de entrenador profesional:
  · Explicar en "descripcion" la técnica Y el porqué de cada ejercicio; "meta" con el propósito.
  · BANDAS: programar ejercicios propios de banda (no copias de mancuerna), reps 12-20, excéntrica
    lenta, especificar anclaje/pisada y cómo ajustar tensión.
  · VARIEDAD: se envía la lista de ejercicios usados en las últimas ~3 semanas con la instrucción
    de rotar accesorios (manteniendo 2-3 básicos estables para progresar).
- Corregido de paso: "Regenerar (offline)" en Modificar aún aplicaba la descarga %4 obsoleta.
- Sin cambios en initState ni en el almacenamiento; los nombres antiguos del catálogo se conservan.

## v50: "Modificar" y "Generar IA" respetan el material real (pesos, bandas y barra)
- Problema 1: al modificar/generar sesión, el mensaje para Claude solo enviaba etiquetas genéricas
  ("mancuernas, bandas") sin los pesos de mancuernas/kettlebell ni las resistencias de banda.
- Problema 2: ese mensaje NUNCA decía que no se dispone de barra ni de barra de dominadas, así que
  Claude proponía ejercicios con barra aunque no estuviera seleccionada. (El motor offline sí
  filtraba bien; el fallo era solo del prompt.)
- Solución: se extrae la lógica del prompt semanal a un helper común equipDetailFor(equipos), que
  inyecta los pesos/resistencias reales y añade prohibiciones EXPLÍCITAS cuando falta material:
  sin barra → no proponer ejercicios con barra; sin barra de dominadas → no proponer dominadas;
  sin gimnasio → no proponer máquinas. Lo usan los tres prompts (semanal, modificar y generar).
- Los selectores de material de Modificar/Generar incluyen ahora "B. dominadas", y muestran un
  resumen del material configurado (pesos de mancuernas, resistencias de banda, kettlebells) con
  enlace directo a Ajustes para editarlo.
- Sin cambios en initState ni en el almacenamiento.

## v49: pegar la respuesta de Claude tolera comillas tipográficas (Generar IA y Modificar)
- Problema: al pedir la sesión a Claude y pegar el texto en "Generar IA" (o "Modificar"), fallaba
  con "No se pudo leer el JSON" porque el texto llegaba con comillas tipográficas (“ ”) en vez de
  rectas ("), que JSON.parse no acepta.
- El puente semanal ya toleraba esto; ahora se ha extraído esa lógica a un helper común looseJSON()
  que normaliza comillas dobles/simples curvas, guiones largos, espacios duros y comas colgantes, y
  recorta texto sobrante. Lo usan applyGen (Generar IA), applyModify (Modificar) y queda disponible.
- Verificado con el texto real que fallaba (3 ejercicios): ahora se pega y crea la sesión sin error.
- Sin cambios en initState ni en el almacenamiento.

## v48: entrada de decimales con coma (41,4) en marcadores, peso y mancuernas
- Problema: los campos de marcadores de salud y otros eran type="number", que en iOS bloquea la
  coma como separador decimal, y parseFloat("41,4") truncaba a 41.
- Campos afectados pasan a type="text" con inputmode="decimal" (teclado numérico con coma en iOS):
  FC reposo, HRV, VO₂max, % grasa, sueño, pasos, kcal activas, peso, y mancuernas (desde/hasta,
  admite 2,5 kg). La distancia de actividad ya lo permitía.
- Parseo tolerante: nuevo helper toNum() (coma→punto) usado en saveManualHealth, calcBio,
  saveProfile (normaliza a punto al guardar) y saveDumbbells. Los marcadores enteros (FC, HRV,
  pasos, kcal) se siguen redondeando; los decimales (VO₂max, % grasa, sueño, peso) conservan decimal.
- Altura, edad, kcal y FC del registro siguen como enteros (sin caso decimal).
- Sin cambios en initState ni en el almacenamiento; los datos existentes se conservan.

## v47: un único botón "＋ Añadir actividad libre" (sin duplicidad)
- Se elimina el botón duplicado "＋ Añadir" del detalle del día. Queda un único botón
  "＋ Añadir actividad libre" (el de abajo del calendario), que ahora apunta de forma inteligente
  al DÍA SELECCIONADO si hay uno abierto; si no, a hoy; y si hoy no está en la semana mostrada, al
  primer día de esa semana. El formulario mantiene el desplegable de día para cambiarlo.
- Sin cambios de datos ni de almacenamiento.

## v46: "Generar IA" puede sustituir la planificada + "Modificar con Claude" usa histórico/mesociclo
- En el panel "✨ Generar IA", nuevo selector de modo: "Añadir como sesión nueva" o "Sustituir la
  planificada (será la principal)". Al sustituir, la sesión planificada se marca como NO realizada
  y la nueva pasa a ser la principal del día (offline o vía Claude). El modo "Sustituir" solo
  aparece si el día tiene una sesión IA planificada pendiente.
- Robustez con varias sesiones IA el mismo día: nuevo helper de "sesión IA principal" (la no
  saltada/no hecha). Empezar sesión, ver sesión, plantilla de notas, intercambio de ejercicios y
  el marcado de "hecho" al registrar ahora apuntan a la sesión correcta, no siempre a la primera.
- "Modificar sesión → Pedir a Claude" ahora incluye el entrenamiento reciente y la fase del
  mesociclo en el mensaje, para que la sesión regenerada complemente y respete el objetivo global
  (mismos criterios que la generación complementaria), no solo material y tiempo.
- Recordatorio de funcionamiento: la adaptación de la semana siguiente se alimenta de lo que
  REGISTRAS (historial), no de las etiquetas; sustituir o añadir es indistinto para la adaptación.
- Sin cambios en initState ni en el almacenamiento de datos del usuario.

## v45: generar sesión IA bajo demanda en cualquier día (sesión adicional)
- Nuevo botón "✨ Generar IA" en el detalle de CUALQUIER día (con sesión IA, libre o vacío). Abre
  un panel con selector completo: objetivo, nivel, tiempo y material (precargados desde el perfil,
  ajustables solo para esa sesión, sin tocar el perfil).
- La sesión se AÑADE como adicional (no sustituye lo que ya hubiera ese día; pueden convivir varias).
- Consciente del histórico: opción "Complementar mi entrenamiento reciente" (activada por defecto)
  que, en el modo offline, prioriza el grupo muscular menos entrenado en los últimos ~10 días y
  evita repetir ejercicios ya presentes ese mismo día. En el modo Claude, el mensaje incluye el
  resumen del entrenamiento reciente y la fase del mesociclo para que complemente sin interferir
  en el objetivo global.
- Base reutilizada: pickExercises/buildSessionOffline admiten ahora opciones (exclusiones y patrón
  de arranque) de forma aditiva; las sesiones offline guardan el patrón muscular (p) para análisis.
- Sin cambios en initState ni en el almacenamiento de datos del usuario.

## v44: formatos por bloque (AMRAP/EMOM/circuito) guiados + más figuras
- BUG corregido: al proponer un AMRAP (p. ej. "12 min"), el reproductor lo trataba como una
  pasada única de series×reps y terminaba en ~2 min, sin tope de tiempo ni rondas. Ahora la app
  reconoce bloques y los guía de verdad.
- Nuevo reproductor de bloques:
  · AMRAP: cronómetro de cuenta atrás (tope de tiempo) + botón "Ronda completada (+1)" para contar
    rondas; al agotarse el tiempo registra "N rondas en M min".
  · EMOM: temporizador por minutos con pitido al inicio de cada minuto y contador minuto a minuto.
  · Circuito: número fijo de rondas con contador de ronda.
  El resultado (rondas) se muestra al finalizar y se vuelca a las notas del registro.
- Esquema/prompt: Claude puede expresar estos formatos de forma estructurada con un ejercicio
  {"tipo":"amrap|emom|circuito","duracion_min"|"rondas","movimientos":[{nombre,reps}],...}. Los
  intervalos/HIIT/Tabata de un solo ejercicio siguen funcionando con series + reps en segundos
  ("40s") + descanso_seg. Tanto en el plan semanal como en la modificación de sesión.
- El detalle de sesión y la plantilla de notas muestran los bloques correctamente (antes habrían
  mostrado "undefined×undefined").
- Nota: el motor offline sigue generando fuerza clásica (series×reps); los formatos por bloque
  llegan vía el puente con Claude.
- FIGURAS: nuevas figuras animadas para movimientos comunes de HIIT/circuito en habitación:
  rodillas al pecho, sentadilla con salto, sentadilla isométrica (wall sit), patinador, giro ruso,
  saltar la cuerda y encogimientos. Más rutas por nombre (búlgara→zancada, Arnold→press militar,
  good morning→peso muerto rumano, elevación frontal→lateral, etc.).

## v43: gráficos de ejercicio correctos (fin del "todo sale como sentadilla")
- Muchos ejercicios sin figura propia (p. ej. elevación de talones, extensión de tríceps sobre
  la cabeza, press de hombro, sentadilla sumo) caían a una figura comodín (la sentadilla), por lo
  que ejercicios muy distintos compartían el mismo dibujo.
- Nuevas figuras animadas: gemelo (elevación de talones), tríceps (extensión sobre la cabeza) y
  sumo (sentadilla sumo con mancuerna).
- figKey amplía el enrutado por nombre: sumo→sumo, talones/gemelo/pantorrilla→gemelo,
  tríceps/press francés/extensión sobre la cabeza→tríceps, "press de hombro"→press militar.
- Fallback inteligente: si no hay figura específica, se infiere el grupo muscular del NOMBRE
  (patFromName) y se usa una figura representativa de ese grupo (empuje→flexión, tirón→remo,
  core→plancha, cardio→jumping jack, pierna→sentadilla), en vez de la sentadilla por defecto.
  Se pasa además ex.p como pista. Robusto para ejercicios generados por Claude (sin ex.p).
- Solo afecta a la visualización (SVG); sin cambios en estado, almacenamiento ni initState.

## v42: el historial muestra todas las sesiones (con scroll)
- La tarjeta "Historial" (pestaña Progreso) mostraba solo las 10 sesiones más recientes por un
  recorte de visualización (S.history.slice(0,10)); las más antiguas quedaban ocultas aunque en
  el calendario sí aparecían como "hecho". Los datos nunca se perdieron: S.history conserva todo.
- Se elimina ese recorte y se pintan TODAS las sesiones. El contenedor #history pasa a tener
  max-height:360px con overflow-y:auto (scroll con momentum en iOS), así con pocas sesiones se ve
  compacto y con muchas se desplaza sin alargar la tarjeta.
- Sin cambios en el almacenamiento ni en initState: solo afecta a cómo se visualiza el historial.

## v41: cabecera del calendario por semana del programa
- La cabecera deja de mostrar el contador relativo a hoy ("Semana 1/2", que confundía al
  navegar entre semanas) y muestra "Semana N del programa", coherente con programWeekFor y con
  la tarjeta "Hoy". Calcula N para la semana MOSTRADA (no la actual), así al avanzar/retroceder
  con ‹ › el número refleja la semana real del programa.
- Helper único weekHeaderLabel()/setWeekHeader() reemplaza los tres puntos que fijaban la
  cabecera (changeWeek, renderCal y arranque). Si aún no hay programStart (usuario sin datos),
  conserva el contador relativo como respaldo.
- Eliminado el sufijo "· descarga" cada 4ª semana relativa: contradecía el modelo de progresión
  continua sin descargas forzadas (la fase la decide Claude, no un módulo %4).

## v40: barra de dominadas opcional y pesos de kettlebell
- Nueva opción de equipo "Barra de dominadas" (independiente de "Gimnasio"). El prompt solo
  permite dominadas/colgarse si está seleccionada; si no, instruye explícitamente NO proponer
  dominadas y usar remos para la espalda. El ejercicio "Dominadas" del motor offline pasa a
  requerir 'dominadas' o 'gimnasio'.
- Al seleccionar "Kettlebell" aparece un campo para indicar los pesos disponibles (kg,
  separados por comas); el prompt los incluye e instruye usar solo esos pesos.

## v39: peso en la vista previa durante el descanso
- La tarjeta "A continuación" que se muestra durante el descanso entre ejercicios ahora
  incluye el peso propuesto (🏋), igual que el resumen de sesión y la pantalla de inicio de
  serie. Antes solo mostraba series/reps/RIR.

## v38: parser de JSON tolerante (comillas tipográficas iOS)
- applyBridge ahora normaliza antes de parsear: comillas tipográficas “ ” ‘ ’ → rectas,
  espacios duros, guiones largos y comas colgantes. Resuelve el "no se pudo leer el JSON"
  cuando el texto pegado desde la app de Claude en iPhone trae comillas curvas.
- Mensaje de error más útil (sugiere pedir "en texto plano, solo el JSON").

## v37: pesos de mancuernas y bandas configurables (progresión sin techo falso)
- Al seleccionar "mancuernas" aparece un selector de rango (desde/hasta/salto, kg por
  mancuerna) con vista previa de los pesos; se guarda en S.dumbbells.
- Al seleccionar "bandas" aparecen las resistencias baja/media/alta como casillas
  (S.bands).
- El prompt incluye la lista COMPLETA de pesos disponibles y las bandas, con instrucción de
  no limitarse a 12/16 kg y de subir de escalón cuando los registros lo justifiquen. Resuelve
  que la progresión se topara con los pesos iniciales.

## v36: orden de días y línea final coherente
- Los días en el prompt (completos, breves, libres) se ordenan de lunes a domingo, no en el
  orden en que se marcaron.
- La línea final de instrucción de dia_codigo refleja completos y breves explícitamente.

## v35: días de fuerza completa vs. fuerza breve (M/J con carrera)
- Nuevo concepto S.briefDays: días IA de fuerza BREVE (15-20 min) para los días que también
  tienen carrera (p. ej. martes/jueves), frente a los días de fuerza COMPLETA (L/X/V).
- Chips de día en Perfil: tocar un día IA alterna completo → ·breve → quitar (color azul más
  oscuro para breve), con nota explicativa.
- El prompt distingue explícitamente días completos y breves, e instruye sesiones cortas
  enfocadas (tren superior/core) en los días con carrera para no solapar fatiga.
- El motor offline genera ~18 min y título "Fuerza breve · complemento de carrera" en esos días.

## v34: coherencia del prompt de adaptación
- El prompt indica las FECHAS REALES de la semana destino (no solo "semana N") y avisa a
  Claude de que debe planificar la semana posterior al historial (evita planificar una
  semana ya entrenada si el usuario no avanzó de semana).
- Enfoque de mesociclo vacío ahora se expresa como "aún sin definir (primera adaptación)".
- Aclaración de días de doble propósito: en martes/jueves (carrera + IA), la sesión IA debe
  ser fuerza breve complementaria (~15-20 min), no una sesión completa; las completas van en
  los días sin carrera.

## v32: ventana de historial ampliada a ~4 semanas (mesociclo)
- El prompt de adaptación incluye hasta 38 sesiones (antes 20) ≈ 4 semanas al ritmo
  del usuario, para que Claude valore la trayectoria del mesociclo (progreso/estancamiento/
  fatiga), no solo la última semana. Notas íntegras. Se instruye dar más peso a lo reciente
  para la carga inmediata y usar el conjunto para la trayectoria. Tamaño del prompt resultante
  ~13k caracteres (~3,3k tokens), holgadamente dentro de límites.

## v31: compartir prompt como texto en iPhone
- Nuevo botón "Compartir con Claude" que usa la hoja de compartir nativa (navigator.share)
  para enviar el prompt como TEXTO, evitando que iOS lo adjunte como archivo .txt al pegarlo.
- Nota explicativa en el puente para iPhone.
- Las notas del historial viajan ÍNTEGRAS al prompt (sin recortes); el problema del adjunto .txt se resuelve solo con el botón Compartir.

## v30: corrección de teclado en duración y distancia
- Duración: el campo usaba inputmode="numeric", que en iOS abre un teclado sin ":". Ahora es
  texto con teclado completo, admite "37" o "37:02" (y convierte coma/punto a ":").
- Distancia: era type="number", que en configuración española rechaza la coma. Ahora es texto
  con inputmode="decimal"; admite "7,34" o "7.34" y se normaliza a punto internamente.
- Validación clara con mensajes específicos si el formato no es válido.

## v29: corrección del conteo semanal de la tarjeta "Hoy"
- El anillo solo miraba S.schedule y se saltaba los días libres "implícitos" (marcados como
  libres pero aún sin sesión materializada en la agenda), por lo que el denominador salía
  corto (p. ej. "5 de 8" en vez de los 9 reales).
- Nuevo conteo coherente con el calendario: por cada día suma las sesiones reales de la
  agenda (deduplicadas por firma para evitar duplicados accidentales) MÁS las previstas
  implícitas de los días marcados como IA/libres. Desglose visible "X de Y completadas ·
  a/b IA, c/d libres".

## v28: Claude propone la fase del mesociclo (entrenador profesional)
- El enfoque del bloque ya NO lo elige el usuario: lo PROPONE Claude en cada adaptación,
  según el objetivo global y el progreso (campo "mesociclo" en el JSON: enfoque,
  semanas_bloque, justificacion). El prompt instruye actuar como entrenador profesional y
  decidir la fase (acumulación, intensificación, recomposición, etc.), avanzando de bloque
  cuando corresponde.
- La tarjeta Mesociclo de Perfil muestra el enfoque propuesto (solo lectura) y la semana del
  programa; las semanas por bloque quedan como ajuste avanzado opcional.
- El análisis del entrenador muestra "🗓️ Fase del mesociclo: … — justificación".

## v27: seguimiento de mesociclo sin descarga forzada
- La app cuenta en qué SEMANA del programa estás desde tu primer registro (inferProgramStart
  = lunes de la fecha más antigua en historial/agenda; programWeekFor/mesoInfo).
- Nueva tarjeta "Mesociclo" en Perfil: enfoque del bloque (editable) y semanas por bloque;
  muestra "Semana N del programa · bloque B (semana W de L)".
- Eliminada la descarga (deload) forzada cada 4 semanas: el usuario entrena todas las
  semanas. La fatiga se gestiona con volumen/proximidad al fallo, no con descarga.
- El prompt de Claude incluye la fase del programa (semana, bloque, enfoque) con instrucción
  explícita de progresión ascendente dentro del bloque y de NO programar descargas.
- La semana del programa se muestra también en la tarjeta "Hoy".

## v26: corrección de "Añadir actividad" y aclaración de "Hoy"/semanas
- "Añadir actividad libre" ahora abre el formulario de registro COMPLETO (tipo, duración
  min:seg, distancia, kcal, FC, RPE, notas), con selector de día, y guarda la actividad
  como realizada EN EL HISTORIAL (antes creaba una sesión vacía que no contaba para la
  adaptación). Esto asegura que las sesiones añadidas sí se consideran al adaptar.
- Tarjeta "Hoy": el anillo aclara que es el % de la SEMANA y muestra "X de Y sesiones de
  la semana completadas" (Y = total planificado de la semana, no de hoy).
- Puente con Claude: muestra a qué semana (rango de fechas) se aplicará el plan y, si estás
  en la semana actual, ofrece un botón "› Ir a la semana próxima" para no volver a generar
  sobre la semana en curso. Soluciona que no se generaran las semanas siguientes.

## v25: precisión de registro y mejor programación
- Plantilla de cargas prellenada con series×reps (y peso si existe) propuestos: solo se
  corrige lo que difiera (✓ = según lo previsto).
- Duración del registro acepta min:seg ("45:30") además de minutos.
- Campo "peso" por ejercicio en los planes de Claude, con regla de claridad obligatoria
  ("16 kg por mancuerna (una en cada mano)" / "una sola mancuerna de 16 kg" / "solo peso
  corporal"); visible en resumen de sesión y reproductor.
- Ejercicios cronometrados por lado (plancha lateral, etc.): el contador repite el tiempo
  para el lado 2 con tono de cambio e indicador "lado 1/2 de 2".
- Reparto muscular: el motor offline incluye ahora 2 ejercicios de pierna por sesión
  completa, y el prompt exige ≥1/3 de ejercicios de tren inferior y ≥2 por sesión completa.
- El prompt permite proponer EMOM/AMRAP/HIIT/circuito como variación puntual (máx. 1
  sesión/semana) manteniendo la base de hipertrofia.
- "recomendacion_cardio" ahora exige prescripción concreta (actividad, duración, FC/zona)
  y se muestra en el Análisis del entrenador además de en los días libres.

## v24: registro estructurado ligero
- Campos opcionales kcal (Watch) y FC media (lpm) en el formulario de registro: dos números
  universales que viajan estructurados al prompt de adaptación.
- Tipos nuevos: "Carrera en cinta" y "Caminata / Paseo" (ya no hace falta indicarlo en notas).
- Botón "＋ Plantilla cargas" en notas: inserta los ejercicios de la sesión IA del día como
  esqueleto ("Sentadilla goblet: …") para apuntar kg × reps logradas sin teclear nombres.
- Las cargas por ejercicio se mantienen deliberadamente en notas (texto libre) para no crear
  un formulario por serie que añada fricción durante el entrenamiento.

## v23: ritual de cierre de semana (domingos)
Los domingos, en la semana actual, la tarjeta "Hoy" muestra una guía con los pasos
pendientes del cierre: registrar/descartar lo pendiente, actualizar las medias mensuales
si ya pasó un mes, y adaptar la semana próxima con Claude (con botón directo). El banner
desaparece automáticamente cuando todo está hecho. Respeta los dos ritmos: adaptación
semanal con lo entrenado; marcadores solo cada mes.

## v22: gráficas, logros, wake lock y resumen post-sesión
- 📈 Evolución de marcadores: sparklines mes a mes (FC reposo, HRV, VO2max, sueño, pasos,
  % grasa) en Progreso, en verde si la tendencia mejora y ámbar si empeora.
- 🏆 Logros: racha de semanas (≥3 sesiones/semana), km acumulados y 9 trofeos
  desbloqueables (sesiones totales, rachas, km corridos).
- 🔆 Wake lock: la pantalla no se apaga durante la sesión guiada (se reactiva al volver
  a la app); se libera al cerrar el reproductor.
- 🎉 Resumen post-sesión: al completar, muestra duración real, series totales, racha y
  logros recién desbloqueados, con fanfarria sonora y vibración.

## v21: rediseño estilo Fitness + pantalla Hoy + rendimiento
- Paleta y estética inspiradas en la app Fitness de iPhone: fondo negro puro, tarjetas
  #1c1c1e con radios de 16-20px, acentos verde/azul/rosa de anillos de actividad y color
  ámbar dedicado a avisos.
- Nueva tarjeta "Hoy" como portada del calendario: anillo de progreso semanal (sesiones
  completadas/planificadas, animado) + la sesión de hoy con botón grande ▶ Empezar, o el
  estado del día (libre, completado, descanso).
- Rendimiento: memoización de las figuras SVG (se generan una vez y se reutilizan en
  resumen, reproductor y vistas previas).

## v19: marcador de sueño
Añadido el sueño (h/noche media) como octavo marcador, por su peso en la recuperación.
% grasa queda explícitamente opcional. El sueño entra en la tarjeta con tendencia, en el
prompt de Claude (con la regla: <7h → no subir volumen, priorizar descanso) y en los
formatos JSON (simple: markers.sleep; Health Export Kit: additional.sleep.daily).

## v18: marcadores manuales con tendencia mensual
Entrada manual de marcadores (medias mensuales) prellenada con los últimos valores; guarda
un histórico (S.healthLog) y muestra flechas de tendencia frente al mes anterior. Recordatorio
mensual (30 días) para actualizar. La tendencia mes a mes se incluye también en el prompt de
Claude. Guía integrada de dónde leer cada media en la app Salud (pestaña M → PROMEDIO).

## v17: soporte de Health Export Kit
Tercer formato JSON admitido: Health Export Kit (activity.daily, activity.workouts,
additional.heart.daily). Pasos/kcal se promedian sobre los días; FC reposo y VO2max toman
el valor más reciente; se importan los entrenamientos con dedup. Nota: ese exportador puede
no incluir HRV ni % de grasa.

## Importar datos de Salud en JSON (v16)
Además del export.xml nativo, ahora se acepta JSON (más ligero, ideal para 30 días):
- Formato de la app Health Auto Export (data.metrics + data.workouts).
- Formato simple propio: {markers:{restingHR,hrv,vo2max,bodyFat,weight,height,avgSteps,
  avgActiveKcal}, workouts:[{date,type,duration,distance}]}. Todos los campos opcionales.
Pasos y kcal se deduplican por fuente (máximo por día) y los entrenamientos por solapamiento,
igual que en el XML. Se eligió JSON frente a markdown por ser estructurado y parseable sin
ambigüedad.

## Mejoras v15
1. Tamaño de texto ajustable (Normal/Grande/Muy grande/Máximo) en Perfil, para presbicia.
2. Señal acústica (pitidos) en los últimos 3 s de cada cuenta atrás de trabajo y descanso,
   además de la vibración, para no mirar la pantalla.
3. Durante el descanso que da paso a un ejercicio nuevo se muestra ya el siguiente
   ejercicio: figura, series/reps y descripción, para prepararlo sin esperar al final.
4. Spotify: en lugar de la previsualización de 30 s, ahora se abre la lista directamente
   en la app de Spotify (reproducción completa), con listas recientes y buscador. La música
   se controla desde Spotify / Centro de control de iOS.
5. Si la exportación de Apple Salud falla, se pueden introducir los marcadores a mano
   (FC reposo, HRV, VO2max, % grasa, pasos, kcal activas) en la tarjeta de Apple Health.
6. Alternativas más seguras por ejercicio (p. ej. press militar → press sentado con
   respaldo o elevaciones laterales) seleccionables en el resumen de la sesión. Si no se
   elige nada, se usa el ejercicio propuesto por defecto (marcado con ★).

## Modificar sesiones y marcar no realizado (v11)
- En una sesión IA planificada, botón **⚙ Modificar**: ajusta el material y el tiempo
  disponibles solo para ese día y pulsa "Regenerar (offline)" o "Pedir a Claude" (copiar/
  pegar). No cambia tu perfil, solo esa sesión.
- Botón **⃠ No realizado**: marca una sesión planificada como no hecha (tachada, no cuenta
  en la progresión ni se envía a Claude). Luego puedes "Registrar" o "Añadir" lo que sí
  hiciste ese día (p. ej. saliste a correr en lugar de la fuerza prevista).
- **↩ Restaurar** deshace el "no realizado"; **↩ Deshacer** revierte una sesión marcada
  como hecha (y la quita del historial).

## Deduplicación de datos de Apple Salud (v9)
El export.xml contiene registros en bruto de varias fuentes (iPhone, Apple Watch, apps
externas) que solapan el mismo periodo. Para no inflar las cifras:
- Pasos y kcal activas: se calcula por día el total de cada fuente evitando intervalos
  solapados, y se toma el MÁXIMO entre fuentes (no la suma), como hace la propia app Salud.
  Así, si el iPhone y el Watch registran los mismos pasos, se cuentan una sola vez.
- Entrenamientos: la misma sesión registrada por dos fuentes (p. ej. Watch + app externa)
  se detecta por solapamiento temporal del mismo tipo y se conserva solo una (la más
  completa). Al reimportar, no se duplican los entrenamientos ya añadidos.

## Marcadores de estado desde Apple Salud (v7)
La importación lee también, si están en tu export.xml: FC en reposo, variabilidad
cardíaca (HRV/SDNN), VO2max, % de grasa y la media de pasos y kcal activas de los
últimos 14 días. Se muestran en Perfil y se envían a Claude al generar/adaptar el plan,
para que valore tu recuperación y ajuste el volumen/intensidad (p. ej. HRV baja o pulso
en reposo elevado → semana más suave). Es contexto orientativo, no un diagnóstico médico.
El motor offline sigue usando peso/altura/edad/sexo para la nutrición; el ajuste por
estado lo realiza Claude a través del puente.

## Configuración flexible (v6)
- **Objetivo**: selección múltiple. Si combinas varios, el entrenamiento usa el esquema
  más estructural (fuerza > músculo > tonificar > resistencia > grasa) y la nutrición
  se ajusta al componente de composición: músculo+grasa = recomposición (déficit ligero,
  proteína alta); grasa = déficit; músculo/fuerza = superávit ligero.
- **Equipo**: selección múltiple, con mancuernas y bandas separadas. El peso corporal
  siempre está disponible; el equipo seleccionado añade ejercicios.
- **Minutos/sesión**: deslizador ajustable (15-120, paso de 5) más accesos rápidos
  (30/40/45/60/90), así puedes poner 40 o cualquier intermedio.
- **Días sin selección** = descanso; aun así puedes registrar o añadir un entrenamiento
  no previsto en cualquier día con "Registrar" / "Añadir".
