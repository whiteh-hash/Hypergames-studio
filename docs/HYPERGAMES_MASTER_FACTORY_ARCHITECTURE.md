# HYPERGAMES STUDIO
# Arquitectura maestra de la fábrica autónoma de videojuegos

**Estado:** documento rector de visión y arquitectura objetivo  
**Prioridad de plataforma:** Android  
**Principio estratégico:** autonomía primero  
**Audiencia:** cualquier agente de IA, desarrollador o colaborador que trabaje en HyperGames  
**Última actualización:** 2026-12-08

---

## 1. Propósito de este documento

Este documento define qué debe llegar a ser HyperGames Studio: una plataforma autónoma capaz de transformar una descripción del usuario en un videojuego completo, coherente, jugable, visualmente elaborado, probado y empaquetado.

HyperGames no debe limitarse a escribir código para videojuegos, generar una escena de demostración o ensamblar una plantilla con distintos nombres. Debe coordinar un proceso de producción real y adaptable a distintos géneros, estilos artísticos, mecánicas y plataformas.

Este documento reúne:
- La visión y los principios expresados por el propietario del proyecto.
- Las capacidades de producción que la fábrica debe desarrollar.
- La infraestructura inteligente que coordina esas capacidades.
- Los sistemas de validación, reparación, optimización y entrega.
- Una referencia preliminar del estado conocido del repositorio.
- Reglas para que cualquier agente continúe el proyecto sin empezar desde cero ni confundir objetivos con funcionalidades implementadas.

**Regla esencial:** este documento describe el destino y los criterios de trabajo; no demuestra que las capacidades ya estén implementadas. El estado real siempre debe comprobarse en el código y mediante pruebas reproducibles.

## 2. Principios no negociables

### 2.1 Autonomía primero

HyperGames debe intentar crear internamente sus propios:
- Personajes, criaturas, objetos y accesorios.
- Modelos, geometría y recursos 3D.
- Escenarios, terrenos, arquitectura y vegetación.
- Texturas, materiales y shaders.
- Esqueletos, rigging y animaciones.
- Efectos visuales y recursos de audio.
- Mecánicas, sistemas de juego, niveles e interfaces.

No sustituir una capacidad de creación por una simple descarga de modelos o packs.

### 2.2 Alternativas externas solo como último recurso

Si una capacidad no puede conseguirse razonablemente con herramientas internas, algoritmos procedurales o herramientas de código abierto, investigar alternativas externas gratuitas, sin límites prácticos de uso y con licencias compatibles.

Antes de integrar cualquier fuente externa, verificar:
- Precio real y límites de uso.
- Necesidad de créditos, suscripción o claves.
- Licencia y permisos comerciales.
- Restricciones de redistribución.
- Dependencia de red y disponibilidad.
- Privacidad y tratamiento de datos.

No consumir créditos, iniciar pruebas de pago, contratar servicios ni introducir costes sin autorización expresa del propietario.

### 2.3 Herramientas internas permitidas

Autonomía no significa reimplementar desde cero un motor gráfico, un simulador físico o todos los formatos. HyperGames puede automatizar herramientas locales y abiertas como Godot, Blender y bibliotecas compatibles. La autonomía consiste en controlar el proceso creativo y de producción, sin depender de un proveedor remoto para cada recurso.

### 2.4 Adaptación real al Prompt

Cada juego debe tener identidad propia. Un juego de terror, carreras, plataformas, supervivencia, estrategia o fantasía no debe parecer una variante cosmética de una misma plantilla.

Los sistemas deben seleccionarse según el género, la perspectiva, las mecánicas, el estilo artístico, el público, la plataforma y el alcance del proyecto. No todos los juegos necesitan todos los subsistemas.

### 2.5 Evidencia antes de declarar éxito

Un archivo, una clase, un agente o un botón no prueban que una capacidad funcione. Cada capacidad debe tener pruebas adecuadas y evidencia observable. Diferenciar claramente:
- Diseñado.
- Implementado.
- Integrado.
- Ejecutado.
- Verificado.
- Verificado en dispositivo/plataforma objetivo.

Nunca presentar mocks, fixtures, capturas estáticas o informes de texto como prueba de una integración o capacidad real que no se haya ejecutado.

## 3. Flujo completo de producción

El objetivo es un pipeline coordinado y verificable:

1. Recibir el Prompt del usuario.
2. Interpretar intención, género, referencias, restricciones y plataforma.
3. Resolver ambigüedades importantes sin sobrecargar al usuario con preguntas.
4. Elaborar el concepto y la dirección artística.
5. Crear un documento de diseño y especificación ejecutable.
6. Planificar sistemas, recursos, dependencias y tareas.
7. Seleccionar y coordinar departamentos/agentes.
8. Generar recursos y sistemas de juego.
9. Integrar escenas, código, assets, controles, audio e interfaces.
10. Ejecutar importación, compilación y validaciones.
11. Jugar y probar el videojuego de forma automatizada.
12. Detectar defectos visuales, funcionales y de rendimiento.
13. Reparar, volver a integrar y ejecutar regresiones.
14. Optimizar para la plataforma objetivo.
15. Exportar, validar y entregar un proyecto reproducible y ejecutable.
16. Registrar resultados, limitaciones y conocimiento técnico reutilizable.

El usuario debe interactuar principalmente mediante Prompt. No se pretende convertir HyperGames en un editor visual manual para el usuario. Los editores y herramientas 3D pueden utilizarse internamente por los agentes.

## 4. Dirección, planificación y orquestación

### 4.1 Director de juego y producción (AI Game Director)

Responsable de la visión global del proyecto, coherencia, prioridades, alcance y decisiones de producción.

### 4.2 Comprensión del Prompt

Debe extraer y estructurar:
- Género y subgénero.
- Perspectiva y cámara.
- Fantasía principal y bucle de juego.
- Jugador, personajes y criaturas.
- Mundo y ambientación.
- Mecánicas y reglas.
- Estilo visual y referencias.
- Audio y tono narrativo.
- Controles y plataforma.
- Requisitos de rendimiento.
- Condiciones de victoria, derrota y progreso.

### 4.3 Compilador de diseño de juego

Transforma la intención en una especificación estructurada, consistente y verificable: visión, pilares, bucle principal, sistemas, contenido, reglas, estados, interfaces, recursos, criterios de aceptación y pruebas.

### 4.4 Planificador de producción

Descompone el proyecto en tareas pequeñas, dependencias, entregables, riesgos, estimaciones y puertas de validación.

### 4.5 Orquestador de agentes

Asigna trabajos, administra contexto, dependencias, herramientas, límites y resultados. Debe evitar agentes duplicados o que modifiquen simultáneamente recursos incompatibles.

### 4.6 Resolución de conflictos

Detecta contradicciones entre diseño, código, recursos, físicas, rendimiento y plataforma. Registra la decisión y su justificación.

### 4.7 Memoria de producción

Almacena decisiones, técnicas, recursos reutilizables, errores, causas, reparaciones, compatibilidades y resultados de pruebas. Debe permitir rastrear de qué proyecto y versión procede cada conocimiento.

### 4.8 Evaluación de capacidades

Mantiene un inventario honesto de lo que el sistema puede hacer, sus límites, las pruebas que lo demuestran y las capacidades pendientes.

## 5. Departamentos de producción de contenido

### 5.1 Personajes y criaturas

- Diseño conceptual y silueta.
- Anatomía, proporciones y topología.
- Rostro, ojos, cabello y expresiones cuando aplique.
- Ropa, calzado, armaduras y accesorios.
- Materiales y texturas.
- Retopología y niveles de detalle cuando se necesiten.
- Esqueleto, jerarquías óseas, pesos y rigging.
- Variantes, personalización y consistencia visual.
- Criaturas con anatomías y locomociones diferentes.
- Validación de deformaciones y compatibilidad con animaciones.

No considerar terminado un personaje por crear un conjunto de primitivas geométricas o un modelo sin rig funcional.

### 5.2 Animación

- Rigging humanoide y no humanoide.
- Locomoción, caminar, correr, saltar y aterrizar.
- Combate, habilidades y uso de objetos.
- Interacciones con mundo y personajes.
- Animaciones faciales y expresiones cuando correspondan.
- Transiciones, mezcla, sincronización y estados.
- Animación procedural y herramientas de edición automatizada.
- Validación de pies, articulaciones, deformaciones y transiciones.

### 5.3 Mundos, escenarios y arquitectura

- Terrenos, biomas y paisajes.
- Ciudades, edificios, interiores y estructuras.
- Bosques, vegetación, rocas y ecosistemas.
- Cuevas, ruinas, caminos, puentes y cuerpos de agua.
- Distribución coherente de objetos y puntos de interés.
- Composición, escala, navegación y legibilidad.
- Variación procedural y control artístico.
- Optimización de geometría, instancias y LOD.

### 5.4 Objetos, props y equipamiento

Armas, herramientas, vehículos, muebles, contenedores, coleccionables, armaduras, maquinaria, objetos interactivos y accesorios. Cada objeto debe incluir escala, pivotes, colisiones, materiales y comportamiento cuando aplique.

### 5.5 Generación de niveles y mapas

- Diseño de recorridos y espacios jugables.
- Plataformas, obstáculos, rutas y desafíos.
- Mazmorras, interiores y arenas.
- Distribución de enemigos, recursos y objetivos.
- Navegabilidad, accesibilidad y progresión de dificultad.
- Detección de bloqueos, saltos imposibles y zonas inaccesibles.
- Pruebas de recorrido y cobertura.

### 5.6 Texturas y materiales

- Generación y edición de texturas.
- Materiales PBR cuando el estilo lo requiera.
- Albedo/base color, normal, roughness, metallic, AO y mapas necesarios.
- Materiales estilizados y no fotorrealistas.
- UV, escala de textura, tiling y consistencia.
- Validación bajo distintas condiciones de iluminación.

### 5.7 Shaders y laboratorio visual

Crear una biblioteca interna inteligente, no necesariamente comercial, que permita a los agentes:
- Buscar y clasificar shaders propios.
- Consultar parámetros, compatibilidades y ejemplos.
- Crear shaders nuevos.
- Modificar y parametrizar shaders existentes.
- Combinar efectos compatibles.
- Versionar, documentar y reutilizar resultados.
- Probar shaders sobre materiales y escenas de referencia.
- Comparar resultados visuales y coste de rendimiento.
- Detectar errores de compilación y artefactos.

Categorías iniciales:
- Agua, océano, ríos y superficies mojadas.
- Piedra, madera, metal, piel, tela y materiales especiales.
- Vegetación, viento, hojas, nieve y terreno.
- Cielo, nubes, niebla, atmósfera y volumetría.
- Iluminación, emisión, sombras, reflejos y transparencias.
- Fuego, energía, magia, impactos y efectos.
- Postprocesamiento y efectos de cámara.

Los shaders no sustituyen geometría, texturas, iluminación, composición ni dirección artística. La calidad final debe evaluarse dentro del juego en ejecución.

### 5.8 Iluminación y renderizado

- Iluminación estática y dinámica según plataforma.
- Sombras, oclusión, reflejos y transparencias.
- Iluminación ambiental y atmosférica.
- Perfiles visuales por dispositivo.
- Calidad escalable y pruebas de artefactos.
- Equilibrio entre estilo artístico, legibilidad y rendimiento.

### 5.9 Partículas, efectos y simulaciones visuales

Humo, fuego, polvo, lluvia, nieve, chispas, magia, impactos, explosiones, fluidos estilizados, destrucción y efectos ambientales, seleccionados según el género y el presupuesto de rendimiento.

### 5.10 Cinemáticas y presentación

Cámaras, secuencias, transiciones, eventos guionizados, encuadres, sincronización de animación, audio y subtítulos.

### 5.11 Audio

- Efectos de sonido y audio ambiental.
- Música y capas adaptativas.
- Audio espacial 2D/3D.
- Voces y diálogos cuando correspondan.
- Mezcla, prioridades, atenuación y opciones.
- Sincronización con animación y eventos.
- Generación o integración respetando licencias y autonomía.

## 6. Sistemas de juego y gameplay

Los siguientes sistemas deben ser componentes reutilizables y configurables, activados según el diseño:

- Movimiento y locomoción.
- Cámara y perspectiva.
- Combate cuerpo a cuerpo y a distancia.
- Habilidades, poderes y enfriamientos.
- Inventario, objetos y equipamiento.
- Interacción contextual.
- Salud, daño, estados y recuperación.
- Progresión, experiencia y habilidades.
- Misiones, objetivos y eventos.
- Diálogos, conversaciones y narrativa.
- Economía, comercio y recompensas.
- Fabricación, construcción y recolección.
- Vehículos y conducción.
- Sigilo, detección y percepción.
- Supervivencia, hambre, sed y condiciones ambientales cuando proceda.
- Guardado, carga y persistencia.
- Tutoriales y onboarding.
- Dificultad y balance.
- Multijugador solo cuando el proyecto lo requiera y la arquitectura lo soporte.

No añadir sistemas por catálogo si no contribuyen al juego solicitado.

## 7. IA que vive dentro del videojuego

Este departamento es distinto de la IA que construye el proyecto.

Debe poder crear:
- NPC aliados, neutrales y hostiles.
- Árboles de comportamiento, máquinas de estados o planificadores.
- Navegación y búsqueda de rutas.
- Percepción visual, auditiva y contextual.
- Investigación, patrullaje, persecución, huida y combate.
- Uso de cobertura y coordinación grupal.
- Comportamientos de animales y criaturas.
- Memoria contextual y relaciones cuando el diseño lo necesite.
- Diálogos y reacciones coherentes.

Los comportamientos deben ser deterministas o controlables cuando sea necesario para pruebas, balance y rendimiento.

## 8. Controles, cámara y experiencia de entrada

El **Intelligent Control System** analiza género, perspectiva, acciones, dispositivo y contexto para construir controles adecuados.

Debe:
- Generar esquemas para pantalla táctil, teclado/ratón y mando según plataformas objetivo.
- Crear joystick, botones, gestos, apuntado, cámara y acciones contextuales cuando proceda.
- Adaptar tamaño, posición, separación, sensibilidad y zonas seguras.
- Evitar controles innecesarios y botones sin acción.
- Permitir reasignación y personalización cuando sea apropiado.
- Verificar que cada entrada activa la acción correcta.
- Probar ergonomía, accesibilidad y uso en distintas resoluciones.

Los controles de carreras no deben ser los de una aventura 3D; los controles de plataformas no deben ser los de un shooter. La configuración debe derivarse del diseño real.

## 9. Interfaces, menús y accesibilidad

El **Adaptive UI System** decide qué interfaz necesita el juego y construye una experiencia consistente con su identidad artística.

Posibles componentes:
- Menú principal y selección de modo.
- Pausa, reanudación y salida.
- Ajustes gráficos, audio y controles.
- HUD, salud, recursos y objetivos.
- Inventario y equipamiento.
- Mapa, misiones y diario.
- Selección de personajes y vehículos.
- Tutoriales, notificaciones y diálogos.
- Victoria, derrota y reinicio.
- Subtítulos, escalado, contraste y accesibilidad.

Cada pantalla, navegación y botón debe estar conectado a una acción real. No crear menús genéricos que no correspondan al juego.

## 10. Física, colisiones y simulación

- Cuerpos estáticos, cinemáticos y rígidos según necesidad.
- Colisiones y formas adecuadas.
- Gravedad, saltos y movimiento.
- Detección de impactos y áreas.
- Interacción entre objetos.
- Juntas, restricciones y vehículos cuando proceda.
- Destrucción y deformación si el diseño lo requiere.
- Física de telas, cabello o fluidos solo cuando sea viable.
- Estabilidad, depuración y pruebas de casos extremos.

## 11. Integración y contratos comunes

Todos los departamentos deben compartir contratos de datos y convenciones.

Se necesitan:
- Esquemas versionados para especificaciones de juego.
- Contratos de assets y metadatos.
- Convenciones de nombres, rutas y dependencias.
- Identificadores estables para recursos y entidades.
- Gestión de unidades, escalas, ejes y coordenadas.
- Contratos de esqueletos y animaciones.
- Contratos de materiales y shaders.
- Interfaces entre gameplay, UI, controles, audio y mundo.
- Registro de procedencia, licencias y versiones.
- Validación antes de aceptar un entregable.
- Integración reproducible y detección de conflictos.

Cada entregable debe indicar entradas, salidas, dependencias, versión, estado, pruebas y limitaciones.

## 12. Laboratorio autónomo de experimentación

HyperGames debe disponer de entornos de prueba aislados donde los agentes puedan experimentar sin dañar el proyecto principal.

Ejemplo de ciclo:
1. Formular una hipótesis o requisito visual/técnico.
2. Generar varias soluciones.
3. Aplicarlas a una escena o fixture de referencia.
4. Ejecutar el motor y capturar resultados.
5. Medir calidad, compatibilidad y rendimiento.
6. Comparar con criterios definidos.
7. Seleccionar o reparar la mejor solución.
8. Guardar el resultado versionado y su evidencia.

Este laboratorio puede evaluar shaders, materiales, iluminación, animaciones, controles, físicas, generación procedural y otros sistemas.

No afirmar que una evaluación visual automática es infalible. Combinar métricas, pruebas instrumentadas y revisión humana cuando sea necesaria.

## 13. QA, pruebas, diagnóstico y reparación

### 13.1 Pruebas técnicas

- Unitarias.
- Integración.
- Importación de recursos.
- Carga de escenas.
- Compilación y exportación.
- Regresión.
- Compatibilidad de versiones y plataformas.

### 13.2 Pruebas de juego

- Movimiento, cámara y controles.
- Objetivos, misiones y progresión.
- Condiciones de victoria y derrota.
- Inventario, combate e interacciones.
- Navegación y accesibilidad.
- Guardado y recuperación.
- Comportamiento de NPC.
- Casos límite y secuencias inesperadas.

### 13.3 Pruebas visuales y de animación

- Capturas en puntos definidos.
- Materiales y shaders visibles y correctos.
- Iluminación, sombras y artefactos.
- Geometría, clipping y z-fighting.
- Rigging, deformación y transiciones.
- Consistencia visual entre escenas.

### 13.4 Agente de prueba de juego

Debe poder controlar el juego mediante entradas reales o instrumentadas, seguir objetivos, explorar rutas, reproducir fallos y reportar pasos reproducibles.

### 13.5 Diagnóstico y reparación

- Clasificar fallos por severidad y causa probable.
- Recoger logs, capturas, estado y pasos de reproducción.
- Proponer cambios mínimos y trazables.
- Aplicar reparaciones en rama o entorno aislado.
- Ejecutar pruebas específicas y regresión.
- Revertir cambios si empeoran el resultado.
- No declarar corregido un fallo sin volver a probarlo.

## 14. Rendimiento y plataformas

Android es la prioridad inicial. La arquitectura debe permitir ampliar plataformas sin asumir que todas tienen los mismos recursos.

Sistemas necesarios:
- Presupuestos de CPU, GPU, memoria, almacenamiento y batería.
- Perfiles de calidad escalables.
- LOD, instancing, batching y culling cuando convenga.
- Gestión de texturas, compresión y streaming.
- Optimización de shaders y materiales.
- Control de físicas, partículas y NPC.
- Resoluciones y proporciones de pantalla.
- Controles táctiles y zonas seguras.
- Medición de FPS, tiempos de frame, memoria y temperatura.
- Pruebas en dispositivos reales cuando estén disponibles.

No confundir que un proyecto exporte con que funcione correctamente en un dispositivo.

## 15. Construcción, empaquetado y entrega

- Gestión de proyecto y versiones del motor.
- Importación y validación de recursos.
- Gestión reproducible de dependencias.
- Configuración por plataforma.
- Construcción y exportación Android.
- APK/AAB cuando corresponda.
- Firma y configuración segura.
- Validación del paquete y su instalación.
- Registro de artefactos, versiones y resultados.
- Entrega de proyecto fuente y documentación.
- Reproducción de builds y diagnóstico de fallos.

No almacenar claves de firma ni secretos en el repositorio.

## 16. Estado preliminar conocido del proyecto

Esta sección es una referencia inicial basada en inspecciones previas. No sustituye una auditoría actual del repositorio. Cualquier agente debe comprobar el estado de la rama y ejecutar pruebas antes de actualizar estos estados.

### 16.1 Arquitectura observada anteriormente

Se observaron dos rutas de generación:
- Backend TypeScript bajo `server/`, con módulos que incluyen motor LLM, validación Godot, empaquetado, exportación y publicación.
- Backend Python bajo `backend/hipergames/`, con generación de proyectos, validación, importación/pruebas Godot y exportación.

También se observaron interfaces y APIs bajo `src/`, almacenamiento de trabajos bajo `.hypergames_data/` y pruebas bajo `backend/tests/`.

**Pendiente crítico:** determinar si ambas rutas siguen activas, cuáles son sus responsabilidades reales, dónde se solapan y cuál debe ser la ruta de producción principal. No fusionarlas ni eliminarlas sin auditoría, pruebas y plan de migración.

### 16.2 Evidencia observada en Solstice Ruin 3D

En una inspección estática del ZIP de Solstice Ruin 3D se observaron:
- Proyecto Godot 4.3.
- Escenas de jugador, mundo, HUD, reliquia y controles táctiles.
- Controlador de jugador con movimiento, salto, sprint y linterna.
- Construcción procedural de un rig humanoide y animación mediante script.
- Shaders para cielo, agua, piedra, vegetación/reliquia.
- Recursos de audio y un GLB.
- Pruebas de QA y playtest.

También se detectaron límites en aquella inspección:
- El GLB analizado tenía geometría, pero no skins ni animaciones y no aparecía referenciado por las escenas.
- Los scripts de QA y playtest eran duplicados byte a byte.
- Las pruebas no demostraban por sí solas completar todo el bucle de juego.
- No se encontró APK/AAB dentro del ZIP inspeccionado.
- No se ejecutó Godot en aquel entorno de inspección; por tanto, los hallazgos eran estáticos y no una validación de ejecución.

Estos hallazgos corresponden a ese ZIP y deben volver a comprobarse si el proyecto cambió.

### 16.3 Clasificación de estado obligatoria

Para cada capacidad usar exactamente una categoría:
- **VERIFICADA:** implementación ejecutada y prueba reproducible satisfactoria.
- **IMPLEMENTADA_NO_VERIFICADA:** código presente, pero falta evidencia suficiente de ejecución.
- **PARCIAL:** existe una parte funcional, pero no cubre el requisito completo.
- **PROTOTIPO:** demostración limitada que no constituye capacidad general.
- **NO_IMPLEMENTADA:** no se encontró implementación.
- **BLOQUEADA:** existe una dependencia o impedimento identificado.
- **NO_AUDITADA:** aún no se ha inspeccionado.

Nunca usar “completo” o “profesional” solo porque exista código. Toda clasificación VERIFICADA debe incluir prueba, entorno, fecha/versión y resultado.

## 17. Hoja de ruta recomendada

La secuencia debe ajustarse a la auditoría y a las dependencias reales.

### Fase 0 — Auditoría y arquitectura existente
- Inspeccionar repositorio y ZIP/proyectos de referencia.
- Mapear ambas rutas de generación.
- Identificar duplicaciones, contratos y dependencias.
- Crear inventario de capacidades con estados y evidencias.
- Definir arquitectura objetivo y estrategia incremental.

### Fase 1 — Contratos y pipeline de producción
- Especificación de juego estructurada.
- Orquestación y planificación.
- Contratos de assets y sistemas.
- Gestión de versiones, logs y artefactos.
- Integración y validación automáticas.

### Fase 2 — Primera capacidad de producción visual completa
- Crear un personaje detallado mediante herramientas internas.
- Generar geometría, materiales, rig y animaciones.
- Integrarlo en Godot.
- Probar deformaciones, locomoción, cámara y controles.
- Registrar evidencia visual y técnica.

### Fase 3 — Mundo y laboratorio visual
- Crear un entorno representativo.
- Generar materiales, texturas y shaders propios.
- Biblioteca inteligente y versionada de shaders.
- Iluminación, sombras y atmósfera.
- Comparación visual y medición de rendimiento.

### Fase 4 — Gameplay, controles e interfaz
- Sistemas de mecánicas reutilizables.
- Controles adaptados al género y dispositivo.
- Menús/HUD contextuales y funcionales.
- Guardado, progresión y objetivos.
- Pruebas de jugabilidad completa.

### Fase 5 — Audio, NPC y niveles
- Audio y eventos.
- IA de NPC y navegación.
- Generación de niveles y evaluación de rutas.
- Integración de sistemas según género.

### Fase 6 — QA autónomo y reparación
- Agente que juegue y pruebe.
- Pruebas visuales, físicas y de gameplay.
- Diagnóstico, reparación y regresión.
- Criterios de salida por severidad.

### Fase 7 — Android y entrega
- Optimización en dispositivos.
- Builds reproducibles.
- Validación de instalación y ejecución.
- APK/AAB y artefactos documentados.

## 18. Reglas para cualquier agente que trabaje en el repositorio

1. Leer este documento antes de proponer arquitectura o implementar subsistemas.
2. Inspeccionar el código actual; no asumir que la visión ya existe.
3. No empezar desde cero ni reemplazar módulos funcionales sin justificación.
4. No confundir agentes descritos con agentes implementados.
5. No confundir prototipos con capacidades generales.
6. No integrar APIs de pago ni consumir créditos sin autorización.
7. Priorizar creación procedural y herramientas locales/de código abierto.
8. No convertir un juego de referencia en plantilla obligatoria.
9. Mantener Android como prioridad inicial.
10. Diseñar cada sistema con contratos, pruebas, logs y evidencia.
11. Implementar cambios incrementales y mantener el proyecto ejecutable.
12. No crear botones falsos, pruebas superficiales ni informes que oculten fallos.
13. Documentar decisiones, límites, dependencias y resultados.
14. Actualizar el inventario de capacidades únicamente con evidencia.
15. Si una tarea está bloqueada, explicar exactamente qué falta y proponer una alternativa viable.
16. No realizar cambios destructivos o consumir recursos de pago sin autorización.

## 19. Criterio final de éxito

HyperGames habrá alcanzado su objetivo cuando pueda recibir Prompts diferentes y producir videojuegos diferentes, con dirección artística propia, recursos creados e integrados, mecánicas coherentes, controles adecuados, interfaces funcionales, audio, físicas, pruebas, reparaciones, optimización y entrega ejecutable.

La calidad no se medirá por la cantidad de agentes, archivos o shaders almacenados, sino por la capacidad demostrada de producir juegos completos y distintos.

**La meta no es una colección de demos. La meta es una fábrica autónoma de videojuegos.**
