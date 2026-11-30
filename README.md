# BO | Fomento — carta digital + Chef recomendador

Demo comercial. `index.html` se abre con doble clic, sin servidor, sin
`npm install`, sin backend y sin llamadas a ninguna API. Al lado va la
carpeta `img/`, que es donde vive lo único que no está adentro del archivo:
las fotos de los platos. Lo demás que sale a la red son las fuentes de
Google Fonts, y si no cargan el sitio se ve igual de bien con las
tipografías de sistema.

## Qué hay adentro

**La carta.** La carta oficial del local, temporada 2026-27, transcripta de
la carta impresa: 251 ítems en 18 categorías —186 de cocina, barra y
cafetería, 65 vinos— y el menú de peques. Búsqueda por texto y filtros
rápidos (vegetariano, sin TACC, para compartir). Cada plato con nombre,
precio en pesos uruguayos, sus etiquetas y su foto. La descripción va
sólo donde la trae la carta impresa: no inventamos ninguna.

Las guarniciones están en la carta pero el chef no las recomienda como
plato: son de tipo `guarnicion`. La ensalada de 2 gustos tampoco, porque
se arma a gusto y no hay nada que acertar, ni el Monster, que es un
energizante y no acompaña una comida (`recomendable:false`).

**Los nombres.** Los eligió el local: **Don Bo** para los grandes y
**Bofito** para los chicos. Adentro del código los personajes conservan
sus nombres de trabajo (`vascoHTML`, `.vasco`, `Tito.hablar`, `.tito`);
lo que se ve y se escucha sale de las constantes `CHEF` y `KID`, así que un
cambio de nombre se hace ahí.

**Los destacados, que rotan.** Pedido del local: que el chef empuje una
cocina por vez y la vaya cambiando. `DESTACADOS` dice el orden (risottos,
parrilla, pastas), cuántas semanas dura cada turno (2) y desde qué lunes
arranca. La cocina del turno gana un empujón chico al elegir el plato
fuerte, sin pasar por arriba de un filtro ni de quien pidió otra cosa con
todas las letras. Como las respuestas casi siempre llevan a alguna cocina,
el destacado se muestra donde un mozo lo diría: si no salió de plato fuerte, va de segunda alternativa,
con «esta semana es el destacado de la casa». Medido con gente al azar,
el destacado pasa a verse en el 100% de los veredictos (antes de ser
destacado, los risottos se veían en el 17%). Nunca va algo que la persona
pidió esquivar. Cuando el plato fuerte es del destacado, el chef lo dice
y la carta lo marca con una etiqueta.

**La limonada.** La carta impresa la trae dos veces, en Refrescos y en
Licuados, al mismo precio; el local confirmó que es la misma, así que va
una sola: «Limonada natural con menta (1 litro)». Pidieron que el chef la
recomiende como la bebida rica, fresca y natural: lleva `margen` y una
línea propia del chef. Sale en el 30% de los veredictos sin vino.

**El Chef.** Una experiencia de chat que termina armando la mesa entera:
entrada, plato principal, alternativas, algo para tomar y el postre.
El orden de la pantalla es el orden en que las cosas llegan a la mesa, y
no es casualidad: una entrada que aparece abajo, al lado del postre, no se
pide.

No es un test que se hace una vez. Cada tanda abre con los dos filtros y
las dos **anclas** —con qué te quedás si tenés que elegir una sola cosa, y
una de las dos del fuego (el almuerzo de domingo o qué no dejás pasar en la
mesa)—, y el resto sale de un banco de 18 preguntas rotativas, priorizando las que la persona vio menos veces: dos
corridas seguidas no repiten ninguna rotativa. El rápido son 6 preguntas
(filtros, anclas y dos más); el completo, 12. La rotación se guarda en el
celular.

**Las anclas, y por qué.** Antes todo rotaba, también la pregunta de la
proteína, y en una tanda de cada cuatro no entraba nada que dijera de qué
cocina era la persona. Ahora van siempre la proteína y una de las dos del
fuego.

**Lo que el chef no pregunta: qué tenés ganas de comer.** Hubo una versión
con una grilla «¿qué te está pidiendo el cuerpo?» (brasas, pizza, pasta,
risotto, milanesa…) y el plato fuerte salía de ahí. Acertaba más, pero
mataba la gracia: contestabas «pasta» y te recomendaba pastas. Se sacó. La cocina la deduce el chef de cómo vivís la comida —el
olor que te abre el apetito, dónde te encontramos en un almuerzo de
domingo, qué no dejás pasar en la mesa— y el autotest falla si vuelve a
aparecer una pregunta que pregunte de frente qué tenés ganas de comer.

Hay cinco formatos: botones, grilla de opciones, deslizador con el chef
comentando mientras arrastrás, una ronda de pares, y campos para escribir.
Ninguno es un juego: el reloj de tres segundos se fue, y con él la regla
que forzaba a que entrara un juego por tanda. Lo lúdico quedó del lado de
Bofito, que es donde corresponde.

**Todas las preguntas son sobre comida.** La mitad son directas —qué te
pide el cuerpo, cómo te gusta que llegue la comida, hasta dónde llegás con
el queso— y la otra mitad son sensoriales —qué olor te da hambre de golpe,
qué no dejás pasar en la mesa—. Las directas le dan al motor con qué acertar;
las sensoriales son las que hacen que la persona se sienta leída, y ahora
deciden adentro de la cocina que eligió: qué corte, qué pasta, qué pizza.

Se sacaron nueve preguntas que no decían nada del plato o prometían algo
que la carta no tiene: a qué hora comés mejor, qué hacés con las sobras,
cuánto esperás por un plato, la temperatura de la bebida (la bebida se
pregunta después), el picante (la carta no tiene nada picante), el primer
bocado o el último, cómo queda tu plato, el ruido de la cocina y la
sobremesa. Movían ejes por asociaciones flojas —«comés al mediodía» subía
la acidez— y empujaban la recomendación sin razón.

Quedan tres preguntas para escribir a mano, y el chef las devuelve textual
en el veredicto. Dos además se leen (`leerTexto`): si lo escrito nombra
algo de la carta, el motor lo usa. Lo que no volverías a comer nunca más
pesa como un «prefiero que no» —antes el chef te citaba «el pescado» y te
servía pescado—, y lo que comías a los ocho años da un empujón entre
platos parejos. Lo que no nombra nada de la carta («lo de mi abuela») no
mueve nada.

El nombre es opcional, se pide una sola vez y no sale del celular.

**Don Bo.** El chef tiene cara. Es el chef de la casa, especialista en
cocina a fuego —brasa y horno de barro—, dibujado en SVG con la misma
línea del sello: gorro de cocinero plisado, chaqueta cruzada con dos filas
de botones, bigote prolijo. Antes era un parrillero de gorra, delantal y
pinzas, que guiñaba el ojo y saltaba en el veredicto; no iba con un lugar
fino. Ahora tiene cuatro gestos medidos —saluda, piensa, asiente y
presenta el plato— y ninguno es un guiño ni una carcajada. Respira y
parpadea; con
`prefers-reduced-motion` se queda quieto. Va inline y no con `<use>`,
porque `<use>` arma un shadow tree y `display` no se hereda: desde afuera
no se podrían prender y apagar las capas de gesto.

Su voz es la de un chef de oficio: cortés, sobria y precisa. Tutea, como
se habla en Uruguay, y usa tu nombre, pero no usa chicanas ni muletillas
de mostrador («dale», «te la jugás», «por menos plata»). Dice qué propone
y por qué, en una línea, con vocabulario de cocina —el punto, la acidez,
el maridaje— y sin chistes: si algo resulta simpático, es por la claridad.
El campo `chiste` de cada opción conserva el nombre por compatibilidad,
pero hoy es el comentario del chef.

**La carta, en el mismo tono.** Sin rehacerla: los platos, los precios,
las categorías y el diseño son los de la carta impresa. Cambió el texto de
la interfaz —«Consultar al Chef», «En la carta», «N opciones», el estado
vacío— y cómo se muestran tres etiquetas nuestras que habían nacido como
notas de trabajo: «distinto» se ve como «para descubrir», «de acá» como
«de Uruguay» y «de mar» como «del mar» (`ETIQUETAS`). El dato no cambia y
la búsqueda encuentra las dos formas. Bofito sigue siendo lúdico: es para
los chicos.

**La entrada, definida plato por plato.** No se elige contra la persona: se
elige contra lo que viene después, que es como se arma una comida. Una
tabla (`GRUPOS_ENTRADA`) dice, para cada plato fuerte de la carta oficial,
qué entradas van y en qué orden de preferencia: antes de un corte de
parrilla, provolone o achuras; antes de un pescado, algo del mar y
liviano; antes de una pizza, fainá; antes de algo que ya trae queso,
cualquier cosa menos queso; antes de una burger o un sándwich, algo para
picar que no repita el queso ni las papas que ya traen; lo mismo con el
chivito. Las ensaladas no llevan entrada: se piden para comer liviano.

La persona todavía corre el orden —a quien dijo que el queso no es lo suyo
no le toca un provolone— pero sólo adentro de la lista. Si los filtros la
vacían, no hay entrada, en vez de inventar una que la cocina no pondría.
El chef lo explica en una línea, y la línea depende de la entrada que
salió, así que nunca dice «queso adelante» arriba de una morcilla.

Lo que empieza la comida —provolone, achuras, chorizo, fainá— no sale como
plato fuerte, aunque la carta lo imprima bajo parrilla, salvo que los
filtros no hayan dejado otra cosa.

**El punto de la carne.** Cuando el principal es un corte de la parrilla,
el chef pregunta el punto *después* de recomendarlo. Con la respuesta
reelige el vino —bien cocida la carne pierde el jugo que ablanda el tanino—
y, si el corte sufre en ese punto, lo dice antes y ofrece el cambio —otro
corte de la misma carne que aguante el punto, si lo hay—. No lo cambia
solo: el que decide qué come es el que se lo va a comer.

**Horno, parrilla, olla o sartén, de costado.** Nada pregunta «¿horno o
parrilla?», que se contesta para quedar bien. Algunas opciones sensoriales dicen para qué fuego va la persona
(`fuego:"parrilla"`, `"horno"`, `"olla"`, `"sarten"`): el olor a brasa o a
pan recién hecho, la carne cayendo a la parrilla, lo que hace famoso al
lugar. Dos preguntas lo miden sin nombrarlo —dónde te encontramos en un
almuerzo largo de domingo, y qué no dejás pasar en la mesa—: son anclas del
mismo grupo, así que en cada tanda entra exactamente una. Entre las dos
cubren la parrilla, el horno, la olla (el pan para la salsa que quedó en el
plato) y la sartén (friendo para todos, la última milanesa). Cada señal suma un poco a los platos
de esa cocina (`FUEGO_DE`), y el veredicto lo cita sólo si el plato salió
de ahí: «por eso te llevo al horno de barro y no a la parrilla».

**El vino.** La carta real del local: 65 etiquetas, de $260 la copa de la
casa a $8.400 el Cru d'Exception. Marida de verdad: mira cuerpo, tanino y
acidez del vino contra lo que pide el plato según su proteína y lo graso
que sea. Por eso resuelve los casos que "carne tinto, pescado blanco" no
cubre.

**«¿Qué te gustaría tomar?»** La bebida se pregunta como el punto de la
carne: después de recomendar el plato, y sólo si el plato pide vino
(`meritaVino`). Antes se preguntaba en la tanda, sin saber qué plato iba a
salir, y al que contestaba «vino tinto» después le tocaba una ensalada. Si
el plato no pide vino, va la bebida de siempre sin preguntar y el vino
queda al costado como sugerencia. Mientras la persona no contesta, abajo
queda lo que propone el chef; contestar lo mismo que ya proponía no cambia
la botella (la bebida usa una semilla fija y el desempate entre vinos no
depende de cuántos quedaron en el pool). Si pide un color, el vino sale de
ese color: antes el color pedido sólo movía el puntaje, y a quien pedía
blanco con un provolone le salía un Malbec.

Tres cosas que la carta real obligó a agregar y la inventada no:

- **El precio del plato es la referencia.** Por perfil, el Cru d'Exception
  marida una carne igual de bien que el Don Pascual —son los dos Tannat—
  así que el desempate al azar mandaba la botella de $8.400 arriba de un
  asado de $580 una de cada seis veces. Se penaliza el exceso contra el
  precio del plato en vez de prohibirlo: si de verdad no hay nada mejor,
  la botella cara puede salir; lo que no puede es salir por empate.
- **La copa de la casa.** Una botella entera para alguien que vino solo y
  no comparte es mucha botella. Cuando el eje `social` está bajo, la copa
  gana; en una mesa de seis, pierde.
- **No hay ningún rosado seco.** Los únicos rosados de esta carta son
  cosecha tardía, dulces. El perfil de las verduras apuntaba a rosado, o
  sea a algo que no existe: ahora el color lo decide cómo está hecho el
  plato —una parmeggiana gratinada pide tinto liviano, una ensalada pide
  blanco—.

**El vino del postre.** La carta trae cuatro cosecha tardía y un demi sec
que con el maridaje contra el plato fuerte no los recomendaba nadie: un
vino dulce nunca gana contra una carne. Se calculan aparte, contra el
postre, y el color lo decide el postre: chocolate y dulce de leche piden
tinto, las frutas piden blanco o rosado, y lo que va al medio de la mesa
pide burbuja. Sólo se ofrece a quien ya está tomando vino.

**Armá la mesa.** Decís cuántos grandes son, si vienen chicos, y el celular
da la vuelta. Al final Don Bo arma el pedido de todos con el total y
cuánto sale por cabeza. Lo que va al medio se filtra contra la intersección
de las restricciones de la mesa entera: si hay un celíaco, nadie comparte
gluten. Y se elige contra la proteína dominante de la mesa: si la mayoría
pidió carne, al medio va queso. Lo que está al medio no se le sirve además
a alguien como plato propio.

**Bofito, el Chef Kid.** Un personaje aparte, ayudante dDon Bo, para los
chicos de 5 a 10. Recomienda **sólo** del menú de niños, y Don Bo no ve
ese menú nunca: las dos reglas están verificadas en el autotest.

El menú de peques que decidió el local son tres platos —nuggets con
fritas, spaghettis con fileto y churrasquito de lomo— sin bebida ni postre
propios. Así que Bofito recomienda el plato y nada más, y las preguntas de
la mesada (bebida y postre) no entran en la tanda: preguntarle a un chico
qué postre quiere y después no darle ninguno es peor que no preguntar. Si
el local suma bebida o postre para chicos, se cargan con `rol:"bebida"` o
`rol:"postre"` y las preguntas vuelven solas.

No hay juegos para la espera: el juego es pedir. El chico **cocina con
Bofito**, y cada respuesta es algo que hace en la cocina:

- lo que más le gusta lo tira a la olla, tocándolo o arrastrándolo, y queda
  flotando;
- crocante o blandita sube o baja el fuego; "¿probás cosas nuevas?" le
  echa polvo mágico; el hambre agranda o achica la olla; el color pinta la
  salsa;
- la bebida y el postre van a la mesada, al lado (sólo si el menú de
  peques trae bebida o postre);
- "¿hay algo que no podés comer?" no va a la olla: es una lista que se
  marca, porque es un contrato y no un ingrediente. Recién al cerrarla se
  prende el fuego.

Arriba, una receta con un casillero por pregunta se va llenando con lo que
eligió. Con todo adentro, revuelve tocando la olla, entra al horno, cuenta
3-2-1, suena la campanita y sale su plato con confeti. Las preguntas y los
pesos son los mismos de antes: sólo cambió cómo se contestan.

Tiene sonido —sintetizado en el navegador, sin archivos—, vibración suave
y Bofito lee en voz alta cada pregunta, para el que todavía no lee bien. Un
botón arriba lo apaga todo, y queda apagado para la próxima visita. Con
`prefers-reduced-motion` no hay vuelos, temblores ni confeti.

Mientras atiende Bofito, **la carta muestra sólo la de los chicos**, con un
aviso y un botón para que un grande vea la carta entera.

En la mesa, a cada chico se le pasa el celular y cocina lo mismo, con tres
preguntas y menos vueltas de cuchara, y "elegile vos" siempre a mano. Lo
que sale de su horno es exactamente lo que después aparece en el pedido de
la mesa. Que haya chicos además baja lo más raro de lo que va al medio.

**Las fotos.** Una por plato, en `img/platos/<id>.jpg`. Sumar una foto es
copiar un archivo. Mientras no está, no deja ningún hueco: la carta se ve
exactamente como sin fotos. La lógica va al revés de lo obvio —la caja no
ocupa nada hasta que la foto carga— porque con `loading="lazy"` las de más
abajo no se piden hasta que alguien scrollea, así que nunca fallan y el
hueco se quedaba para siempre.

En la carta la foto es una miniatura al costado y nada más: el que lee una
carta está comparando platos y precios, y una foto por plato a todo el
ancho convierte 186 renglones en un scroll de media hora. La que quiera
verla la toca y se abre en grande, con el nombre y el precio abajo —el que
abre la foto de un plato está a un paso de pedirlo y no hay que mandarlo de
vuelta a buscar cuánto sale—. La lupa aparece sólo sobre las fotos que
existen: un afordance sobre una caja vacía es una promesa que no se cumple.

Donde la foto sí va grande es en el veredicto del chef, que es una sola
recomendación y no una lista, y en la tarjeta para compartir.

Con el modo sol prendido las fotos se quedan; lo que cambia es que se les
marca el borde, porque sobre blanco puro una foto clara se desarma.

**Alergias.** La primera pregunta separa lo que la persona elige de lo que
le hace mal: celiaquía, lácteos, huevo, frutos secos y mariscos se marcan
aparte, se ven distinto y filtran igual de duro que el resto. Pero además
encienden un aviso en el veredicto, y eso es lo que importa: el motor sabe
lo que dice la carta que cargamos —que es nuestra lectura del papel
impreso— y la cocina sabe lo que pasa adentro de la olla. Entre esas dos
cosas hay una distancia que ningún filtro puede cerrar, así que se dice y
se manda a confirmar con el mozo.

En la mesa el aviso dice otra cosa, porque la verdad es otra: lo que va al
medio pasa los filtros de todos, pero el plato individual del de al lado no
tiene por qué. Prometer que la mesa entera está limpia sería mentir, y acá
no se puede.

Marcar una alergia también poda las preguntas que quedaron sin sentido:
preguntarle a alguien alérgico a los lácteos hasta dónde llega con el queso
no es sólo perder una pregunta, es decirle que no lo escuchaste dos
pantallas atrás.

**Lo que me dijiste.** El veredicto abre con las respuestas de la persona
escritas, y debajo de cada una qué hizo el chef con ella: *«Que el olor a
brasa te abre el apetito — por eso te llevo a la parrilla y no al horno»*. Va
arriba de la recomendación y no abajo, porque el orden importa: primero se
demuestra que escuchaste y recién después se dice qué pedir. Al revés
suena a que la recomendación ya estaba elegida y las preguntas eran
decorado. Es lo único de la pantalla que la persona no puede atribuir a la
suerte.

Las consecuencias que afirman un resultado llevan condición y se verifican
contra el veredicto real: una frase escrita de antemano no sabe qué más
marcó la persona dos pantallas atrás, así que "la entrada va con queso" no
se muestra si la entrada no es de queso. Cuando la condición no se cumple,
el eco se muestra igual, sin la segunda mitad.

**La tarjeta.** El veredicto termina en una tarjeta con la foto del plato,
el sello, el nombre —con el punto de la carne, si lo hubo— y una frase
corta dDon Bo.

El botón no comparte texto: **arma una imagen**. La tarjeta se vuelve a
dibujar en un `canvas` de 1080 × 1350 —el vertical que Instagram no
recorta— y eso es lo que sale por el menú de compartir del celular, donde
Instagram es una opción más. Compartir texto no servía para lo único que la
gente hace con esto, que es subirlo: Instagram no recibe texto, recibe una
imagen. Publicar directo desde una página web, sin que la persona pase por
la app, no se puede —ninguna web puede— y está bien que sea así; lo que sí
se puede es dejarle la imagen hecha y que el paso que le queda sea elegir el
ícono.

En la compu no hay menú de compartir con archivos: ahí se baja el JPEG, que
es lo que esa persona iba a hacer igual. Y si la imagen no se puede armar,
el botón se esconde en vez de fallar: ofrecer compartir y después no poder
es peor que no ofrecerlo.

Nada de lo que arma la imagen puede esperar para siempre: con poca señal
en la playa, una tipografía de Google o una foto que no terminaba de bajar
dejaba el botón en «Armando la imagen…» sin salida. Ahora todo tiene tope
(`conTope`): las tipografías se esperan 2,5 s y después se dibuja con las de
respaldo, cada imagen tiene su límite, y si `toBlob` no contesta se saca de
`toDataURL`. El botón vuelve apenas la imagen está hecha, antes de abrir el
menú de compartir. Si compartir no anda (navegadores de adentro de
Instagram o WhatsApp, o el celular que ya no lo cuenta como un toque), o
en la compu después de bajarla, la imagen se muestra en pantalla para
guardarla manteniéndola apretada (`mostrarTarjeta`).

Un detalle del `canvas`: una foto traída de `file://` lo *mancha* y el
navegador no deja exportarlo. Así que si el archivo se abre con doble clic,
la imagen compartida sale sin la foto del plato —sello, nombre y frase, que
es la tarjeta de antes—. Servido desde una URL, que es como va a estar el
día que salga, sale completa. El reintento sin foto es automático.

**Modo sol.** Un botón sube el contraste a tope y agranda el texto para
leer con el sol de frente, el problema número uno de una carta digital en
un parador. El dictado de la carta en voz alta se sacó a pedido del local.

**«En la carta», en el celular.** La fila de categorías de la portada sigue
más allá del borde y quien no desliza por su cuenta no se entera. Tiene
tres pistas: el borde derecho se desvanece, un «Deslizá →» con la flecha
que empuja, y una sola vez, cuando la fila entra en pantalla, los botones
se asoman hacia la izquierda y vuelven. Todo se apaga en cuanto la persona
desliza; en la compu, donde la fila entra entera, no aparece nada.

**La letra del Chef.** Lo que dice Don Bo va en Fraunces itálica. Antes
era la Yellowtail del lema, una cursiva de letras unidas que en párrafos de
tres renglones se leía mal. La Yellowtail queda sólo para el lema de la
portada.

**El ícono de la pestaña.** El sello simplificado —el sol sobre las olas,
sin el texto del aro, que a 16 px no se lee— va adentro de `index.html`,
así anda también abierto con doble clic. El ícono para agregar al inicio
del iPhone es `img/apple-touch-icon.png`, y `docs/empaquetar.sh` lo suma
al paquete.

## El motor

No hay IA, no hay API, no hay backend. Es scoring local: costo cero por
usuario, latencia cero, anda con mala señal y es determinístico, así que se
puede testear y nunca improvisa una barbaridad delante del dueño.

Seis ejes de 0 a 10 que comparten platos y personas, y que hablan de comida
y no de estados de ánimo:

| eje | 0 | 10 |
|---|---|---|
| `intensidad` | suave | te pega en la cara |
| `untuosidad` | seco y limpio | graso, cremoso |
| `acidez` | redondo | filoso, limpia la boca |
| `aventura` | lo de siempre | sorprendeme |
| `social` | mi plato es mío | al medio de la mesa |
| `dulce` | salado | postre sí o sí |

La `untuosidad` es la que hace el trabajo nuevo: es la que pide una entrada
de queso antes de una carne y la que decide si el vino necesita tanino.

Cada plato lleva además `proteina` —de eso cuelgan el maridaje y la
entrada— y `empieza`, porque en una parrilla el provolone es una entrada
aunque la carta lo imprima bajo parrilla.

1. Los filtros duros (vegetariano, sin gluten, algo que no come) **sacan
   platos del pool** y no se negocian con ningún puntaje. Además esconden
   las opciones imposibles de las preguntas siguientes: a un vegetariano no
   se le ofrece "carne roja".
2. El hambre no elimina a nadie: penaliza. No hay preguntas sobre dinero,
   así que el precio no influye en la recomendación.
3. Las respuestas de sabor arman el vector del usuario.
4. Cada plato se puntúa por distancia euclidiana invertida contra ese vector.
5. Las señales de fuego (`FUEGO_DE`) empujan hacia una cocina sin sacar a
   nadie del pool: es lo único que la orienta, porque el chef no pregunta
   qué tenés ganas de comer.
6. Las afinidades declaradas ("me quedo con la carne") suman sin sacar a
   nadie del pool: es lo que hace que decirlo se note en el resultado.
   Pescado y mariscos cuentan como el mismo pedido. Su espejo, `evita`,
   resta fuerte: "prefiero que no" no es una alergia, pero el chef no
   puede citar esa respuesta y servir justo eso. Lo mismo con lo que la
   persona escribió que no volvería a comer.
7. Las variantes del mismo plato no compiten entre sí. "Queso provolone" y
   "Queso provolone caprese" son el mismo plato con un agregado; ofrecer
   los dos no es dar a elegir. Si al sacarlas no quedan dos alternativas
   distintas, se ofrece una sola.
8. Empate → gana el plato que menos veces salió recomendado; si sigue
   empatado, aleatorio con semilla.

Las preguntas de tipo `chamuyo` no mueven ejes (dos de ellas se leen: ver
`leerTexto`). Como la tanda cambia en
cada corrida, el vector se calcula contra el promedio y el tope de las
preguntas que efectivamente se hicieron, así que tandas distintas siguen
dando vectores comparables.

### Cuatro correcciones que no son obvias

- **Centrado por datos.** El 5 de cada eje no está en el cero de la escala:
  está en el promedio de lo que ofrecen las preguntas. Si tres de cuatro
  opciones suben `acidez`, cualquiera que conteste sale ácido y sólo ganan
  los platos con tomate. Se corrige contra el promedio real, así que sigue
  andando si se reescriben las preguntas. Medido: el usuario promedio sale
  entre 4,85 y 5,11 en los seis ejes.
- **Ganancia.** El tope de un eje es la suma de los máximos de cada
  pregunta, y para alcanzarlo habría que elegir la opción más extrema en
  todas. Sin ganancia el vector vive pegado al 5 y los platos fuertes, que
  viven en los extremos, no ganan nunca.
- **Pesos por varianza.** Un eje en el que todos los candidatos valen lo
  mismo no sirve para elegir entre ellos. Cada eje se pesa por lo que ese
  pool realmente varía.
- **La acidez pesa la mitad para elegir el plato fuerte.** Una persona no
  "tiene" un nivel de acidez como lo tiene un plato: tiene una preferencia
  sobre lo que la acompaña. Medida como distancia, la acidez castigaba
  sistemáticamente a la parrilla —que es poco ácida por naturaleza— y
  empujaba a todo el mundo a las pizzas. Donde vale entera es en la entrada
  y en el vino, que es donde de verdad decide.

## Autotest

Abrir `index.html?test=1`, o llamar `bofoTest()` desde la consola. Recorre
1.408 tandas reales —armadas por el mismo selector que ve la gente—, 96
mesas y 96 corridas del Chef Kid, con respuestas al azar en los seis
formatos, y verifica más de 245.000 condiciones. Con las alergias, los subconjuntos
de restricciones posibles pasaron de 32 a 512: se recorren todos, con menos
vueltas cada uno, para que siga tardando dos segundos y alguien pueda
abrirlo en el celular. Entre lo que verifica:

- que un vegetariano nunca reciba carne **ni se la vean ofrecer**;
- que Don Bo nunca recomiende del menú de niños, y Bofito nunca salga de él;
- que la entrada salga de la tabla de ese plato, que los platos que no
  llevan entrada no la lleven, y que cada plato fuerte de la carta tenga su
  tabla;
- que no se pregunte por la bebida en la tanda, que «¿qué tomás?» aparezca
  sólo cuando el plato pide vino, y que cada respuesta se respete (el color
  pedido, la cerveza, nada de alcohol) sin cambiar el plato ni romper la
  cuenta;
- que el que dijo qué tenía ganas de comer lo reciba, cada una de las
  ocho cocinas, contra respuestas al azar en todo lo demás;
- que las señales de horno y de parrilla se noten en el resultado de quien
  dijo «sorprendeme», y que ninguna pregunta pregunte «¿horno o parrilla?»;
- que el vino maride con la proteína del plato, salvo que la persona haya
  pedido un color con todas las letras;
- que el punto de la carne sólo se pregunte sobre cortes de parrilla, y que
  avise cuando el corte sufre;
- que lo que va al medio de la mesa lo pueda comer todo el mundo y no se le
  sirva además a alguien como plato propio;
- que ninguna alternativa sea el mismo plato del principal con un agregado;
- que al que dijo que prefiere esquivar algo no se le sirva justo eso;
- que ninguna botella salga por empate a un precio absurdo contra el plato;
- que a unas verduras no les toque un tinto áspero;
- que ninguna consecuencia mostrada contradiga el veredicto: si el chef
  dice "te puse queso adelante", la entrada tiene que ser de queso;
- que nadie reciba como plato propio algo que ya está al medio de su mesa;
- que de las respuestas citadas, al menos una diga qué hizo el chef con ella;
- que la cuenta cierre con lo que se muestra en pantalla;
- que Bofito no le muestre a un chico un plato que no puede comer;
- que dos corridas seguidas no repitan ni una sola pregunta rotativa.

Para correrlo fuera del navegador —el motor no toca el DOM, así que se
puede— alcanza con simular `localStorage` y `document`. También hay una
prueba de humo con Chromium en `docs/humo.js`, que recorre las pantallas y
falla ante cualquier excepción o error de consola:

```
npm install puppeteer-core
node docs/humo.js                       # sobre file://, como el doble clic
node docs/humo.js http://localhost:8000/index.html
```

Conviene correr las dos formas, porque no prueban lo mismo: con `file://` la
foto mancha el canvas de la tarjeta y la imagen compartida sale sin ella, que
es exactamente lo que pasa cuando la demo se abre con doble clic. Además del
autotest del motor verifica que la foto que está aparezca, que la que no está
no deje hueco, que el visor tome el foco y que el Escape cierre la foto sin
llevarse la carta puesta.

### Las pruebas del motor

Una batería aparte del autotest, en `docs/pruebas-motor.js`. No se publica
con el sitio: `docs/pruebas.js` la inyecta en la página y la corre.

```
npm install puppeteer-core
node docs/pruebas.js        # una vuelta, unos 10 segundos
node docs/pruebas.js 3      # más corridas al azar
```

La semilla del azar es fija, así que una falla se repite igual la próxima
vez (`SEMILLA=123` para probar con otra). Mira lo que el autotest no ve:

- **datos:** ids, precios, ejes, que «vegetariano» y «sin TACC» se
  sostengan con lo que el plato contiene, que las etiquetas no prometan de
  más, el perfil de cada vino; del banco, pesos de ±3 como máximo, que lo
  que afirma un resultado lleve condición, y que cada gesto que usan
  Don Bo y Bofito esté dibujado;
- **robustez:** sin respuestas, índices fuera de rango, deslizadores con
  basura, texto con HTML y las 512 combinaciones de restricciones;
- **determinismo:** las mismas respuestas, en cualquier orden, dan lo mismo;
- **alcance:** cada plato fuerte sale para la persona hecha a su medida, y
  qué platos, entradas, vinos y postres no salen nunca con gente al azar;
- **personas:** el parrillero, el del horno de barro, el del mar, la
  vegetariana, el celíaco, el que no toma, el que come solo, el que come con
  la mano, el que tenía ganas de cada una de las ocho cocinas, el celíaco
  al que no se le ofrece pizza, el que nunca más comería pescado, el que
  la quiere cocida del todo…, cada una con lo que tiene que pasar;
- **secuencias:** punto, bebida y cambio de corte en cualquier orden, y que
  la cuenta, el vino y la entrada sigan siendo coherentes;
- **textos:** que ninguna frase quede rota y que ninguna afirme algo falso
  («sale de esa parrilla» de una pizza, «te bajo a un tinto» con un blanco);
- **mesa:** mesas de 1 a 8 con chicos y restricciones cruzadas;
- **chicos:** todas las combinaciones de restricciones de Bofito. Si nada del
  menú de peques pasa, Bofito no muestra ningún plato;
- **reparto:** que lo que sale se parezca a este local (ningún plato arriba
  del 15%; entre los que dicen «sorprendeme», quien pide carne recibe
  parrilla y quien elige el pan recibe horno);
- **destacados:** que el destacado se vea —de plato fuerte o de
  alternativa— y que no se coma la carta;
- **rendimiento:** un veredicto en menos de 8 ms, una mesa de 8 en menos
  de 80.

## Clonarlo a otro restaurante

Se cambian sólo dos constantes al principio del `<script>`: `MENU` (con
`CATEGORIAS`) y `PREGUNTAS`. El motor no sabe nada de Bo Fomento.

## Identidad

La dirección visual sale de la carta impresa, no de una idea propia: azul
marino sobre blanco, la trama de olas de fondo, el sello circular
«BO • FOMENTO / ESTAMOS EN LA PLAYA» y los zigzags que separan las
subsecciones. Tres roles tipográficos, los mismos tres que usa el papel:
brush en mayúscula para las secciones, script para el lema, y una sans
limpia para los platos y los precios. La voz del Chef tiene la suya, una
serif itálica (Fraunces): elegante y que se lee de un vistazo.

El Chef es la misma carta de noche: el mismo azul, invertido. El mundo de
Bofito es el mismo azul con un acento propio, turquesa, y todo un punto más
grande.

El único color que no está en la carta impresa es el arena del acento, que
existe porque un monocromo no puede dar jerarquía a un botón.

## Pendiente

La lista completa de lo que falta para salir está en `PENDIENTES.md`. Lo
que toca a los datos:

- **Alérgenos.** La clasificación de cada plato (vegetariano, sin gluten,
  alérgenos) es **nuestra lectura** de la carta impresa. La confirma el
  local con la planilla de `docs/`.
- **Fotos.** Ya está la primera tanda real: 31 fotos de la sesión en el
  local (las marcadas ✅ en el Drive). La de muestra de banco de imágenes
  ya se borró. Faltan las cuatro que quedaron en RAW (ver PENDIENTES). `docs/fotos.py` las carga tal como salen de la cámara
  (endereza, recorta las verticales donde está el plato según `ENCUADRES`
  —el recorte al centro dejaba la Burger Bo Fomento sin base y con medio
  cuadro de fondo—, lleva a 1.200 px, comprime a menos de
  200 KB, nombra con el id y borra la de muestra), y `img/platos/LEEME.txt`
  es el instructivo.

El desempate por margen está implementado y **vacío a propósito**: cuando el
local diga qué platos quiere empujar, se cargan en el campo `margen` de cada
plato. Es una decisión comercial de ellos, no nuestra.

## Calibración de los ejes

Los ejes de los platos nuevos de la carta oficial son una primera pasada
nuestra, y se ajustaron mirando qué recomienda el chef. Con respuestas al
azar, lo que salía al principio no se parecía a este local: quien elegía
«me quedo con la carne» recibía parrilla el 13% de las veces, y quien
elegía el olor a brasa, el 8%. Ganaban los platos «del medio»
—salmón, raviolones veganos— porque la persona promedio sale cerca del 5
en todos los ejes.

Tres correcciones:

- **La parrilla sola no es un 10 de intensidad.** El 10 es para lo que te
  pega en la cara (chivito, milanesa con cheddar, burger). Un corte a la
  brasa es un 8; los grasos suben en untuosidad, no en intensidad.
- **El dulce pesa un tercio para elegir el plato fuerte.** Casi todos los
  platos fuertes valen 0 de dulce, así que el eje variaba mucho y pesaba
  fuerte: cualquier plato con boniato, miel o ananá quedaba más cerca de
  todo el mundo. El dulce de una persona habla del postre.
- **Las señales de fuego**, de la sección de arriba.

Con eso, quien pide carne recibe parrilla el 45% de las veces y quien
elige el olor a brasa, el 59%. Las respuestas al azar no son gente real,
así que el ajuste fino se hace probando el chef con respuestas de verdad.
Lo que se vio y queda para esa revisión: el cordero (picaña y pastel) sale
un poco de más entre los que piden carne, y las burgers casi nunca salen.
La de la casa es candidata natural a `margen`, si el local quiere
empujarla.

## docs — lo que se le manda al cliente

`docs/cambios-reunion-bo-fomento.pdf` es el documento que se entrega
**después de la reunión de cambios**: qué se pidió, cómo quedó cada cosa,
qué es provisorio y qué necesitamos de ellos para sacarlo de provisorio.

`docs/siguientes-pasos-bo-fomento.pdf` es el anterior, el de después de la
demo: qué necesitamos para pasar de la demo al sitio andando, el cronograma
y lo acordado.

Los dos se escriben en HTML —un solo archivo, con las fuentes incrustadas,
así se imprimen igual sin internet— y se convierten con:

```
npm install puppeteer-core
node docs/imprimir.js                          # todos
node docs/imprimir.js cambios-reunion-bo-fomento   # uno solo
```

`docs/planilla-alergenos-bo-fomento.xlsx` es la planilla de alérgenos que
se le manda al local para completar: los 186 ítems de la carta (los vinos
no, que no tienen nada que clasificar) más las seis salsas de las pastas,
con nuestra lectura preliminar, para que corrijan vegetariano, vegano, sin
gluten, para compartir, alérgenos y precios. Se regenera desde el `MENU` de `index.html`
con:

```
pip install openpyxl
python3 docs/planilla.py
```

Lo que el local devuelva en la planilla vuelve al array `MENU`. Los seis
ejes de cada plato los cargamos nosotros y no van en la planilla.
