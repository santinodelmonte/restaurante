# Pendientes — Bo Fomento

La carta oficial y el menú de peques ya están cargados. La planilla de
alérgenos la mandamos nosotros para que el local la complete. Todo lo que
sigue es trabajo nuestro, en el orden en que conviene hacerlo.

Lo acordado con el local (propuesta de setiembre 2026 y documento de la
reunión de cambios), en pesos uruguayos con IVA incluido:

- Puesta en marcha: $ 32.000 de lista, o $ 25.000 contratando también el
  plan de redes.
- Mensualidad: Esencial $ 2.900 o Temporada $ 4.900.
- Fotos en la carta y en la recomendación: $ 5.000 aparte.
- Pago: 50% al arranque y 50% contra entrega.

## 1. Cargar el material recibido

- [x] **Carta oficial:** cargada desde la carta impresa, sin descripciones
      inventadas (sólo las que trae la carta). 186 ítems y 65 vinos.
- [x] **Milanesas, burgers, chivitos, pastas, risottos, ensaladas y
      guarniciones:** cargadas como categorías propias.
- [x] **Vinos:** actualizados a la carta nueva (65 etiquetas, precios nuevos,
      altas de Bo Fomento, Cerro del Toro, Fin del Mundo, Trumpeter, Rutini).
- [x] **Menú de peques:** los 3 platos que decidió el local. Como no trae
      bebida ni postre, Tito los saca de la carta general, de lo marcado
      con `paraChicos`: licuados, jugos naturales, Salus Frutté y agua; y
      brownie, massini, tarta frutal, flan, chajá, cheesecake, intenso y
      mousse de chocolate (sin café ni licor: ópera y selva negra no). La
      carta de los chicos muestra esos también. Revisar la lista con el local.
- [x] **Fotos, primera tanda:** las 31 fotos marcadas ✅ en el Drive de Aura,
      cargadas con `docs/fotos.py`. Eran verticales: se recortaron a 4:3.
- [x] **Recortes revisados uno por uno** contra los originales: el recorte
      al centro perdía el plato en varias (la Burger Bo Fomento quedaba con
      la base cortada y medio cuadro de fondo). Cada foto tiene ahora su
      encuadre en `ENCUADRES` de `docs/fotos.py`, así que volver a cargarlas
      da el mismo resultado.
- [ ] **Fotos en RAW:** Massini, Tarta frutal, Risotto de hongos y Cheesecake
      están en `.cr2` de 25 MB y no se pueden bajar por el conector de Drive.
      Pedir a Aura que las exporte en JPG.
- [x] **Planilla de alérgenos para completar:**
      `docs/planilla-alergenos-bo-fomento.xlsx`, con nuestra lectura
      preliminar y las salsas de las pastas aparte.
- [x] Mandar la planilla de alérgenos al local (la piden para revisarla).
- [ ] Cargar en el `MENU` lo que devuelvan en la planilla.
- [x] **Massini:** «Bizcocho suave de vainilla, crema y yema mola
      caramelizada», como lo mandó el local.
- [x] **Limonada con menta:** era la misma. Queda una sola, «Limonada
      natural con menta (1 litro)», y el chef la recomienda como la bebida
      rica, fresca y natural.
- [x] **Nombres:** «Don Bo» para los grandes y «Bofito» para los chicos.
- [x] **Platos a empujar:** el local pidió rotar: unas semanas risottos,
      después parrilla, después pastas. `DESTACADOS`, turnos de 2 semanas
      desde el lunes 23/11/2026.
- [x] **Entradas:** van en cada recomendación, también con burgers,
      sándwiches y chivitos (pedido del local). Sólo las ensaladas siguen
      sin entrada.

## 2. Ajustar el motor contra la carta oficial

- [x] **Vino después del plato:** «¿Qué te gustaría tomar?» aparece en el
      veredicto sólo si el plato pide vino. El color pedido se respeta.
- [x] **Entradas definidas a mano:** tabla por plato (`GRUPOS_ENTRADA`).
      Sólo las ensaladas no llevan entrada. Lo que
      empieza la comida (provolone, achuras, fainá) ya no sale de plato
      fuerte.
- [x] **Horno, parrilla, olla o sartén sin preguntarlo:** señales en las
      preguntas sensoriales y dos preguntas nuevas («domingo» y «pelea»).
- [x] **Punto de la carne:** cortes que sufren bien cocidos revisados contra
      la carta (`SUFRE_COCIDO`); el cambio sugerido es otro corte de la
      misma carne.
- [x] **Ejes:** primera calibración (parrilla a intensidad 8, dulce a un
      tercio para el plato fuerte, salmón, pasteles, raviolones veganos,
      pizza con ananá). Detalle en el README, «Calibración de los ejes».
- [x] **Autotest y prueba de humo** con verificaciones para todo lo
      anterior, en verde.
- [x] **Lectura del chef revisada:** el antojo y la proteína van en todas
      las tandas; nueve preguntas flojas afuera; «nunca más» y «a los ocho
      años» se leen. Con personas simuladas coherentes, la cocina correcta
      pasó del 53% al 96% en el rápido. El destacado, si no sale de plato
      fuerte, va de alternativa.
- [x] **Sin la pregunta del antojo:** «¿qué te está pidiendo el cuerpo?»
      hacía todo demasiado fácil (pedías pasta y te daba pasta). La cocina
      la deduce el chef: la proteína y una de las dos preguntas del fuego
      (domingo o «qué no dejás pasar») van siempre, con opciones nuevas
      para la olla y la sartén.
- [x] **«Armando la imagen…» colgado:** todo lo que espera la tarjeta tiene
      tope, y si compartir o descargar no andan la imagen se muestra para
      guardarla con el dedo.
- [x] **Carta:** letra nueva del chef (Fraunces), sin dictado de audio,
      pista de deslizar en «En la carta», ícono en la pestaña y el pie de
      precios sin la frase del viento.
- [x] **Tito:** las opciones de «lo que más te gusta» apuntan a los tres
      platos reales.
- [x] **Batería de pruebas del motor** (`docs/pruebas.js`): datos,
      robustez, determinismo, alcance, personas, secuencias, textos, mesa,
      chicos, reparto y rendimiento. Encontró y quedaron arreglados:
      Tito mostraba platos con alérgenos a chicos con alergias combinadas;
      «sale de esa parrilla» con pizzas y milanesas; la razón de la mesa
      hablaba de queso con fainá al medio; «te bajo a un tinto» con un
      blanco; la botella entera para el que come solo; el orden de las
      respuestas cambiaba el veredicto; 43 de 65 vinos no salían nunca
      (ahora 20, ver abajo).
- [ ] **Vinos que no salen nunca** (20 de 65): la batería los lista. Revisar
      sus perfiles con alguien que conozca la carta de vinos.
- [ ] **Probar el chef con respuestas reales** (nosotros y el local) y
      ajustar los ejes con lo que salga. Ya visto: el cordero sale un poco de
      más entre los que piden carne, y las burgers casi nunca salen.
- [ ] **Revisar la tabla de entradas con el local:** es nuestra lectura de
      qué se pide antes de cada plato.
- [ ] **Banco de preguntas:** hoy son 30 rotativas más los 2 filtros (32);
      la propuesta prometía 35. Decidir si se suman 3 o se aclara.
- [x] **Frases** con la voz y el nombre definitivos del genio.
- [ ] **Guarniciones:** hoy el chef no las recomienda. Evaluar sugerir una
      guarnición junto a los platos de parrilla, que en la carta van solos.

## 3. Fotos (sólo si contrataron las fotos, $ 5.000)

- [x] **Herramienta de carga** (`docs/fotos.py`): toma las fotos como
      salen de la cámara, las endereza, recorta las verticales, las lleva a
      1.200 px, las comprime a menos de 200 KB y las nombra con el id. Los
      ids viejos de platos que siguen en la carta se renombran solos; los de
      platos que salieron se avisan y no se cargan.
- [x] **Planilla de fotos** (`docs/fotos-bo-fomento.xlsx`) para anotar qué
      archivo de la cámara es cada plato, si las fotos no vienen nombradas.
- [x] **Instructivo** (`img/platos/LEEME.txt`) al día con la carta oficial.
- [ ] **Conseguir las fotos de la sesión** (hoy no están en el repo).
- [ ] Cargarlas con `python3 docs/fotos.py cargar` (borra sola
      `ojo-bife.jpg`, la de banco de imágenes).
- [ ] Mirar las que la herramienta marque: verticales recortadas y las de
      menos de 1.000 px.
- [ ] Revisar que se vean bien en la carta, en el visor, en el veredicto, en
      la tarjeta para compartir y en modo sol (prueba de humo servida por
      http incluida).
- [ ] Faltan fotos de los platos nuevos que no estaban en la sesión
      (milanesas, burgers, chivitos, pastas, risottos, ensaladas,
      guarniciones, menú de peques y los postres de Lavazza): `estado` dice
      cuáles. Ver con Aura si se hace otra sesión.

## 4. Identidad y genio

- [ ] Ajustar la paleta, las tipografías y el sello con Aura, si hay cambios.
- [x] **Don Bo, chef de la casa:** redibujado (gorro plisado, chaqueta
      cruzada, sin pinzas ni guiño) y voz sobria de chef especialista en
      cocina a fuego. El texto de la carta, en el mismo tono.
- [ ] Validar con el local la personalidad nueva de Don Bo y si prefieren
      que trate de «usted» en vez de tutear.
- [ ] Rediseñar la tarjeta para compartir junto con Aura.
- [ ] Diseñar el QR con arte propio para mesa, vidriera y bio de Instagram.

## 5. Puesta en producción

- [ ] Registrar el dominio a nombre de Bo Fomento.
- [ ] Contratar el hosting, el certificado de seguridad y los respaldos.
- [ ] Incrustar las fuentes de Google en el archivo para no depender de
      internet.
- [ ] Publicar y correr `docs/humo.js` contra la URL real, para confirmar que
      la tarjeta sale con la foto.
- [ ] Probar en celulares reales, iOS y Android:
  - compartir la imagen a Instagram;
  - sonido, vibración y voz de Tito;
  - modo sol y carta hablada;
  - modo claro y oscuro;
  - conexión lenta.
- [ ] Revisar la accesibilidad: lector de pantalla y movimiento reducido.
- [ ] Generar los QR finales con el dominio definitivo antes de imprimirlos,
      para no tener que cambiarlos después.

## 6. Entrega y lanzamiento

- [ ] Mandarles el link de prueba para que lo usen con el equipo.
- [ ] Hacer una ronda de correcciones con lo que devuelvan.
- [ ] Hacer la revisión final con el local.
- [ ] Imprimir los QR y ponerlos en las mesas.
- [ ] Salir al aire y coordinar el anuncio en redes con Aura.
- [ ] Cobrar el 50% restante.

## 7. Documentación interna

- [ ] Actualizar el README: sacar las secciones de «Pendiente» y «Cuando
      llegue el menú oficial» y dejar documentado cómo quedó.
- [ ] Escribir un instructivo de actualización de la carta para el soporte
      mensual: cómo cambiar un precio o un plato, cómo subir una foto y cómo
      verificar antes de publicar.
- [ ] Mergear la rama de trabajo a `main` al cierre.

## Opcional (se cotiza aparte, sólo si lo piden)

- Carta en inglés y portugués.
- Métricas de uso.
- Pedido por WhatsApp.
- Reservas.
- Modo temporada para prender y apagar secciones.
- Panel para que ellos mismos cambien precios.
- Pantalla en el local.
- Fidelidad y sorteos.
