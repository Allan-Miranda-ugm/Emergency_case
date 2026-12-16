# Nombre de tu escena

Emergency Case

Allan Miranda Páez · Realidades Extendidas y Experiencias Inmersivas · UGM · 2026

## 1 · Qué es

Simulador de casos medicos, para estudiantes de medicina, con un objetivo de inmersión en que hacer según los casos que se presentan

* Palabra que busco transmitir: Educación

## 2 · Cómo se usa

* Enlace a la escena: https://allan-miranda-ugm.github.io/Emergency_case/
* Dispositivo pensado: computador / teléfono
* Al entrar: Iniciar seleccionando el primer caso, para ser transportado al primer escenario, al entrar es posible ver elementos para su interacción, la mas notable es una medalla giratoria con símbolo de ambulancia, al hacerle click, aparece el contexto de la escena, y la recomendación sobre el procedimiento, luego están los instrumentos medicos, estos deben usarse en orden correcto para poder aprobar el caso.

## 3 · Cómo está hecha

* Herramienta: A-Frame, publicado en GitHub Pages.
* Archivos que usé:

  * **activos/icono\_ambulancia.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/IVfluid.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/jeringa.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/botiquin.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/m\_aventurero.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/male1.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/street.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/table\_f.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/table\_m.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/trees.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/bandage.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/bandage\_r.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/towel.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/shard.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/tweezer.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/barrier.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/lamp.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **activos/spray.glb**: modelo 3D. Origen: Poly.Pizza. Licencia: Gratis
  * **sonidos/ambient\_city.mp3**: sonido de fondo. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/ambient\_forest.mp3**: sonido de fondo. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/finish.mp3**: sonido al clic. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/interact.mp3**: sonido al clic. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/ambient\_city2.mp3:** sonido de fondo. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/ambient\_hospital.mp3:** sonido de fondo. Origen: Pixabay.com. Licencia: CC0
  * **sonidos/correcto\_1.mp3**: sonido al clic. Origen: http://noproblo.dayjo.org/ZeldaSounds/. Licencia: CC0
  * **sonidos/correcto\_2.mp3**: sonido al clic. Origen: http://noproblo.dayjo.org/ZeldaSounds/. Licencia: CC0
  * **sonidos/error.mp3**: sonido al clic. Origen: http://noproblo.dayjo.org/ZeldaSounds/. Licencia: CC0

## 4 · Decisiones

* Decidí una iluminación que se asemeje a un ambiente nocturno, con sonidos que solo apoyen el impacto visual y que no distraigan al usuario, para que así haya mas enfoque en las tareas a la mano, las interacciones están a la vista y se permiten los errores las veces que sean necesarias.
* Eliminé el sistema de puntaje, para Destacar aun más el enfoque de ensayo y error que quiero darlo a mi proyecto

## 5 · Testing

Video del recorrido: https://youtu.be/JhqDGyveH_k

### Abrir el enlace en ventana privada

* Resultado: Posible desde el inicio

### Dispositivo elegido

* Resultado: Principalmente Computador
* Ajuste que hice: Interacciones desde los clicks del mouse y un espacio visual limpio

### Interacciones, una por una

* Resultado: Menú de inicio, cambio de escenas entre casos, objetos seleccionables que deben ser elegidos en un orden especifico, sistema de pistas contextuales a la mano para el usuario, una forma de dejar el caso por medio de un modelo de ambulancia, dependiendo de como se sale de la experiencia, termina en fallo (ambulancia), o en victoria (procedimientos con instrumentos medicos)

### Sonido con audífonos

* Resultado: Desde sonido de fondo hasta sonidos contextuales
* Ajuste que hice: Los sonidos de fondo suenan desde el momento que el usuario interactúa con cualquier objeto, ya que al ser una experiencia web, debe tener el permiso del usuario para esto en el navegador, así que al hacer que suene desde la primera interacción, se puede omitir este paso

### Fluidez del recorrido

* Resultado: Fluidez lograda, usuario no se atora en el procedimiento medico
* Ajuste que hice: El sistema de pistas da pistas claras para seguir un procedimiento en especifico

### Entrar como si fuera la primera vez

* Resultado: La interfaz es clara y al punto
* Ajuste que hice: Un menú que solo tiene lo necesario y no ahoga visualmente

## 6 · Uso de IA

* La IA (Chat GPT y Antigravity) asistió en cuanto al uso de JavaScript en ciertas partes como por ejemplo el funcionamiento del menu principal, la transición entre escenas, la distribución random de arboles y el sistema de selecciones correcta / minijuegos.
* Hice la gran mayoría de los escenarios distribuyendo los modelos, hice el código principal fuera del JavaScript y además alteré el mismo código JavaScript para que el funcionamiento fuera especifico de lo que yo quería.

## 7 · Pendientes para el examen

* Arreglar los botones del menú principal, agregar más escenarios, agregar un menu de resultados y también que los casos varíen en su método de completado

## 8 · Hoja de ruta

\### Hoy

* Lo que mi escena ya hace: Un menú totalmente funcional, escenas medicas con procedimientos interactivos



\### Siguiente versión

* La primera mejora que haría, con lo que ya sé: Implementación de más escenas con más dificultad y procesos de completado



### Si el proyecto crece

* Tendencia que sumaría: Modelos de negocio
* Para qué la usaría en mi experiencia: Experiencia se utiliza como simulador de casos medicos, sirviendo como una clase de "Tutorial interactivo", por lo que el financiamiento de instituciones medicas sería algo clave



### Cómo se podría financiar o mostrar

* Quién podría mostrarlo o financiarlo: Se podría mostrar en establecimientos educativos y se podría financiar por medio de fondos del ministerio de salud
* Dónde se viviría la experiencia: Dentro de clases de medicina guiadas en instancias de computación

