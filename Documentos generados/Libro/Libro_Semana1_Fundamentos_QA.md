# Libro de Estudio - Semana 1

## Fundamentos de QA y calidad de software

## Indice

1. Prologo
2. Capitulo 1 - Que es QA, QC y Testing
3. Capitulo 2 - SDLC y STLC
4. Capitulo 3 - Estrategias de QA
5. Capitulo 4 - Tecnicas de generacion de pruebas
6. Capitulo 5 - Tipos de pruebas
7. Capitulo 6 - Piramide de testing
8. Capitulo 7 - Historias de usuario y criterios de aceptacion
9. Capitulo 8 - Casos de prueba manuales
10. Capitulo 9 - Bugs: severidad, prioridad y ciclo de vida
11. Capitulo 10 - Herramientas habituales
12. Capitulo 11 - Aplicacion practica sobre una web demo
13. Epilogo

## Prologo

Empezar en QA no consiste solo en buscar errores. Un profesional de calidad ayuda a que el producto llegue mejor al usuario, con menos riesgo y con mas claridad para el equipo. QA participa en la conversacion sobre que construir, como validarlo y donde conviene invertir tiempo manual o automatico.

La primera semana de formacion sienta esa base. Aqui se estudian los conceptos que permiten entender el trabajo diario: como se organiza el desarrollo, como se piensa una prueba, que tipos de validaciones existen y como se documenta un problema para que pueda resolverse bien.

Este libro resume esos fundamentos con una intencion practica. La idea no es memorizar definiciones sueltas, sino aprender a pensar como una persona de QA.

## Capitulo 1 - Que es QA, QC y Testing

### QA

QA significa `Quality Assurance`. Su foco esta en prevenir problemas. No se limita a ejecutar pruebas: revisa procesos, requisitos, criterios de aceptacion, riesgos y formas de trabajo para ayudar a que la calidad se construya desde el inicio.

### QC

QC significa `Quality Control`. Su foco esta en detectar defectos en el producto ya construido. Aqui entran actividades como ejecutar casos de prueba, revisar resultados y reportar bugs.

### Testing

Testing es la actividad concreta de probar el sistema para validar su comportamiento. Puede ser manual o automatizado, funcional o tecnico, rapido o profundo, segun el objetivo.

### Diferencia clave

| Concepto | Pregunta principal | Enfoque |
| --- | --- | --- |
| QA | Como evitamos errores? | Prevencion |
| QC | Como detectamos errores? | Deteccion |
| Testing | Como comprobamos el sistema? | Verificacion |

### Idea importante

Un QA moderno no espera al final para probar. Participa antes, durante y despues del desarrollo.

## Capitulo 2 - SDLC y STLC

### SDLC

`Software Development Life Cycle` es el ciclo de vida del desarrollo de software. Describe las etapas por las que pasa un producto:

1. Analisis de requisitos
2. Diseno
3. Desarrollo
4. Pruebas
5. Despliegue
6. Mantenimiento

QA debe entender este ciclo porque los riesgos cambian en cada fase. Un requisito ambiguo al inicio puede convertirse en varios defectos al final.

### STLC

`Software Testing Life Cycle` es el ciclo de vida de las pruebas. Suele incluir:

1. Analisis de requisitos de prueba
2. Planificacion
3. Diseno de casos de prueba
4. Preparacion del entorno y los datos
5. Ejecucion
6. Reporte de defectos
7. Cierre y aprendizaje

### Relacion entre ambos

El SDLC explica como nace y evoluciona el producto. El STLC explica como se planifica y ejecuta su validacion. En equipos maduros, ambos ciclos estan conectados.

## Capitulo 3 - Estrategias de QA

Una estrategia de QA es la forma en que el equipo decide cubrir riesgos y asegurar calidad. No todos los productos necesitan el mismo nivel de prueba ni el mismo reparto entre manual y automatizado.

### Componentes de una estrategia

- Riesgos principales del producto
- Alcance de las pruebas
- Tipos de prueba necesarios
- Criterios de entrada y salida
- Herramientas y entornos
- Responsables de cada actividad
- Decisiones sobre automatizacion

### Ejemplos de preguntas estrategicas

- Que flujos no pueden fallar nunca?
- Que partes cambian mas seguido?
- Que pruebas conviene automatizar?
- Que validaciones son mejores como exploratorias?

### Ejemplo de estrategia para un producto realista

Imaginemos un producto de ejemplo: una tienda online tipo marketplace, similar a una plataforma real de comercio electronico donde miles de usuarios buscan productos, comparan opciones y completan compras.

#### Objetivo del negocio

Permitir que el usuario encuentre productos, los agregue al carrito y complete una compra de forma sencilla y confiable.

#### Riesgos principales

- El usuario no puede iniciar sesion ni acceder a su cuenta.
- La busqueda no devuelve resultados correctos.
- El carrito pierde productos o calcula mal los importes.
- El checkout falla antes de confirmar el pedido.
- Las integraciones con stock o pagos responden con errores.

#### Estrategia QA propuesta

| Area | Estrategia |
| --- | --- |
| Flujos criticos | Validar login, busqueda, carrito y checkout en cada entrega candidata. |
| Pruebas manuales | Cubrir nuevas funcionalidades, cambios visuales, usabilidad y escenarios exploratorios. |
| Automatizacion | Automatizar regresion de flujos estables y de alto impacto para el negocio. |
| API testing | Verificar autenticacion, catalogo, carrito, stock y confirmacion del pedido. |
| Integracion | Revisar la comunicacion con pagos, inventario y notificaciones. |
| Datos de prueba | Mantener usuarios de prueba, productos con y sin stock y cupones validos e invalidos. |
| Priorizacion | Resolver primero defectos que bloqueen compra, acceso o calculo de precios. |
| Exploratorias | Enfocarlas en promociones, filtros, combinaciones inusuales y experiencia movil. |

#### Que automatizaria primero

1. Login valido e invalido
2. Busqueda de producto existente
3. Agregar producto al carrito
4. Modificar cantidades en el carrito
5. Checkout exitoso

#### Que dejaria inicialmente manual

- Mensajes visuales y de validacion
- Cambios recientes de interfaz
- Promociones nuevas o reglas aun inestables
- Escenarios menos frecuentes

#### Conclusion practica

La estrategia QA no consiste en probar todo con la misma intensidad. Consiste en proteger primero lo que mas usa el usuario, lo que mas afecta al negocio y lo que mas riesgo genera si falla.

### Idea importante

QA no prueba todo. QA prioriza aquello que mas valor aporta y mas riesgo reduce.

## Capitulo 4 - Tecnicas de generacion de pruebas

Diseñar pruebas no es improvisar. Existen tecnicas que ayudan a elegir buenos casos con menos esfuerzo.

### Particion de equivalencia

Consiste en dividir entradas en grupos que deberian comportarse igual. Si una regla acepta edades de 18 a 65, no hace falta probar cada numero; basta con representantes de grupos validos e invalidos.

#### Ejemplo

Supongamos un formulario de registro donde la edad minima es 18 y la maxima es 65.

| Grupo | Valor de ejemplo | Resultado esperado |
| --- | --- | --- |
| Menor al rango permitido | 16 | El sistema rechaza la edad |
| Dentro del rango permitido | 30 | El sistema acepta la edad |
| Mayor al rango permitido | 70 | El sistema rechaza la edad |

### Analisis de valores limite

Muchos errores aparecen en los bordes. Por eso se prueban limites como:

- justo por debajo
- en el limite
- justo por encima

#### Ejemplo

Si la edad valida va de 18 a 65, una cobertura minima pero efectiva seria:

| Valor probado | Motivo | Resultado esperado |
| --- | --- | --- |
| 17 | Justo por debajo del minimo | Rechazado |
| 18 | Minimo permitido | Aceptado |
| 19 | Justo por encima del minimo | Aceptado |
| 64 | Justo por debajo del maximo | Aceptado |
| 65 | Maximo permitido | Aceptado |
| 66 | Justo por encima del maximo | Rechazado |

### Tablas de decision

Sirven cuando varias condiciones cambian el resultado. Son muy utiles en reglas de negocio, descuentos, permisos o combinaciones de datos.

#### Ejemplo

Supongamos una regla de envio gratis en una tienda online:

- Si la compra supera 50 euros, el envio es gratis.
- Si el usuario tiene membresia premium, el envio tambien es gratis.
- Si no cumple ninguna condicion, el envio se cobra.

| Regla | Compra mayor a 50 | Usuario premium | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Si | Si | Envio gratis |
| 2 | Si | No | Envio gratis |
| 3 | No | Si | Envio gratis |
| 4 | No | No | Envio con coste |

La tabla ayuda a revisar que todas las combinaciones relevantes hayan sido consideradas.

### Transicion de estados

Aplica cuando el sistema cambia segun su estado actual. Por ejemplo:

- pedido creado
- pedido pagado
- pedido enviado
- pedido cancelado

#### Ejemplo

En un sistema de pedidos, el flujo esperado podria ser el siguiente:

| Estado actual | Accion | Nuevo estado esperado |
| --- | --- | --- |
| Creado | Confirmar pago | Pagado |
| Pagado | Preparar envio | Enviado |
| Enviado | Entregar pedido | Entregado |
| Cancelado | Intentar enviar | Accion rechazada |

Aqui se comprueba tanto la transicion valida como el bloqueo de una transicion invalida.

### Error guessing

Se basa en experiencia. La persona de QA imagina donde podria fallar el sistema por patrones ya vistos: campos vacios, doble click, sesiones vencidas, caracteres especiales o problemas de red.

#### Ejemplo

En una pantalla de login, algunos casos de `error guessing` serian:

- Pulsar dos veces seguidas el boton de iniciar sesion
- Introducir espacios antes o despues del correo
- Intentar acceder con la sesion expirada
- Pegar caracteres especiales inesperados
- Perder conexion en el momento de enviar el formulario

### Exploratory testing

Combina aprendizaje, diseno y ejecucion en tiempo real. Es muy valioso cuando el producto cambia rapido o la documentacion es incompleta.

#### Ejemplo

Supongamos que una tienda online lanza un nuevo filtro por color y talla. Una sesion exploratoria podria incluir:

- combinar varios filtros a la vez
- cambiar el orden de resultados despues de filtrar
- navegar entre paginas y volver atras
- usar el filtro desde movil
- buscar un producto despues de aplicar filtros

La intencion es descubrir comportamientos inesperados que no siempre aparecen en casos de prueba cerrados.

## Capitulo 5 - Tipos de pruebas

### Pruebas funcionales

Validan que el sistema haga lo que debe hacer segun requisitos y reglas de negocio.

### Regresion

Comprueban que cambios recientes no hayan roto funciones que antes funcionaban bien.

### Smoke testing

Es una verificacion rapida para confirmar que la aplicacion esta lo bastante estable como para seguir probando.

### Sanity testing

Es una comprobacion acotada tras un cambio o una correccion concreta para validar que el ajuste tiene sentido.

### End-to-end

Validan un flujo completo de negocio de principio a fin, atravesando varias pantallas o sistemas.

### Integracion

Verifican que modulos o servicios se comuniquen correctamente entre si.

### API testing

Comprueban contratos, respuestas, codigos de estado, tiempos y reglas de negocio a nivel de servicio.

### Exploratorias

Se basan en investigar el comportamiento real del producto para descubrir riesgos no cubiertos por guiones fijos.

### Aceptacion

Confirman si el producto cumple lo necesario para ser aceptado por negocio, cliente o usuario final.

### Como elegir el tipo correcto

La eleccion depende del riesgo. Un login critico puede necesitar funcional, regresion, API, integracion y end-to-end.

## Capitulo 6 - Piramide de testing

La piramide de testing ayuda a distribuir las pruebas de forma sostenible.

### Base

Pruebas unitarias. Son rapidas, baratas y detectan errores pronto.

### Centro

Pruebas de integracion o servicio. Validan que las piezas colaboren bien.

### Cima

Pruebas end-to-end. Cubren flujos reales, pero son mas lentas y fragiles.

### Interpretacion practica

No significa que QA solo haga E2E. Significa que el equipo debe evitar depender unicamente de pruebas costosas y lentas.

## Capitulo 7 - Historias de usuario y criterios de aceptacion

### Historia de usuario

Una historia de usuario expresa una necesidad desde el punto de vista del usuario. Un formato habitual es:

`Como [tipo de usuario], quiero [objetivo], para [beneficio].`

Ejemplo:

`Como comprador, quiero buscar productos, para encontrar articulos de mi interes.`

### Criterios de aceptacion

Son condiciones concretas que deben cumplirse para considerar la historia aceptada. Sirven para alinear negocio, desarrollo y QA.

Ejemplo:

- El buscador devuelve resultados por nombre.
- Si no hay coincidencias, muestra un mensaje claro.
- La busqueda no debe generar error del sistema.

### Valor para QA

Cuando los criterios estan claros, las pruebas son mas precisas. Cuando faltan, QA ayuda a detectar ambiguedad antes de que se convierta en defectos.

## Capitulo 8 - Casos de prueba manuales

Un caso de prueba manual es una instruccion documentada para validar un comportamiento.

### Estructura basica

- ID
- Titulo
- Precondiciones
- Pasos
- Datos de prueba
- Resultado esperado
- Prioridad

### Ejemplo breve

| Campo | Contenido |
| --- | --- |
| ID | CP-LOGIN-001 |
| Titulo | Login con credenciales validas |
| Precondicion | Usuario registrado existente |
| Pasos | Ir a login, introducir correo y contrasena, pulsar entrar |
| Resultado esperado | El usuario accede a su cuenta |
| Prioridad | Alta |

### Buena practica

Un caso de prueba debe ser claro, repetible y util para cualquier persona del equipo.

## Capitulo 9 - Bugs: severidad, prioridad y ciclo de vida

### Que es un bug

Es una desviacion entre el comportamiento esperado y el comportamiento real del sistema.

### Severidad

Indica el impacto tecnico o funcional del defecto.

Ejemplos:

- Critica: la aplicacion cae
- Alta: una funcion principal no funciona
- Media: una funcion secundaria falla
- Baja: problema visual menor

### Prioridad

Indica la urgencia de resolucion para el negocio o el equipo.

Ejemplos:

- Alta: debe resolverse cuanto antes
- Media: importante, pero no bloqueante
- Baja: puede esperar

### Ciclo de vida de un bug

Un flujo frecuente es:

1. Nuevo
2. En analisis
3. Asignado
4. En progreso
5. Resuelto
6. En validacion
7. Cerrado

Tambien puede reabrirse si el problema persiste.

### Contenido minimo de un buen reporte

- Titulo claro
- Entorno
- Version
- Pasos para reproducir
- Resultado actual
- Resultado esperado
- Evidencia
- Severidad
- Prioridad

## Capitulo 10 - Herramientas habituales

### Jira

Muy usada para gestionar historias, tareas, bugs y flujos de trabajo.

### TestRail / Xray / Zephyr

Herramientas de gestion de pruebas. Sirven para organizar suites, ejecuciones, trazabilidad y evidencia.

### GitHub / GitLab

Importantes para revisar cambios, seguir issues, colaborar con desarrollo y entender el historial del producto.

### Postman

Util para probar APIs, colecciones, autenticacion, validaciones y escenarios de servicio.

### Playwright

Herramienta moderna para automatizacion web end-to-end. Permite probar interfaces, flujos y validaciones de manera reproducible.

### Idea importante

Una herramienta no reemplaza el criterio de QA. Primero se entiende el problema; despues se elige la herramienta.

## Capitulo 11 - Aplicacion practica sobre una web demo

La semana 1 propone crear un documento sencillo de pruebas para una web real o demo. Un ejemplo tipico es una tienda online con estos flujos:

- Login
- Registro
- Busqueda
- Carrito de compra
- Checkout simulado

### Como pensar esta practica

1. Identificar al usuario y su objetivo
2. Definir criterios de aceptacion
3. Diseñar casos de prueba basicos
4. Asignar prioridad
5. Estimar que valdria la pena automatizar mas adelante

### Ejemplo de cobertura

| Flujo | Riesgo principal | Prioridad sugerida |
| --- | --- | --- |
| Login | Usuario no puede acceder | Alta |
| Registro | Cuenta no se crea o duplica | Alta |
| Busqueda | No encuentra productos | Alta |
| Carrito | No actualiza cantidades | Alta |
| Checkout | No permite completar compra | Alta |

### Que automatizaria primero

Si el sistema cambia con frecuencia, los primeros candidatos suelen ser:

- login valido
- registro basico
- busqueda principal
- agregar producto al carrito
- checkout feliz

### Que dejaria manual o exploratorio al principio

- validaciones menos criticas
- mensajes visuales
- pruebas de usabilidad
- escenarios poco frecuentes

## Epilogo

La calidad no aparece por accidente. Es el resultado de decisiones, conversaciones y validaciones bien enfocadas. En esta primera semana se construye la base mental del trabajo de QA: entender el producto, pensar en riesgos, diseñar pruebas con criterio y comunicar hallazgos con claridad.

Quien domina estos fundamentos esta mejor preparado para avanzar a la automatizacion, porque ya sabe que probar, por que probarlo y como priorizar el esfuerzo.

## Resumen final de la semana 1

- QA previene y orienta calidad; QC controla y detecta defectos.
- SDLC y STLC ayudan a ubicar el trabajo de QA en el ciclo completo.
- Las estrategias de QA se basan en riesgo y prioridad.
- Las tecnicas de diseno de pruebas permiten cubrir mejor con menos esfuerzo.
- Cada tipo de prueba responde a una necesidad distinta.
- Historias, criterios y casos de prueba conectan negocio, desarrollo y validacion.
- Un buen reporte de bug acelera la correccion.
- Las herramientas ayudan, pero no sustituyen el criterio.
- El entregable practico de la semana 1 traduce teoria en una matriz de pruebas realista.
