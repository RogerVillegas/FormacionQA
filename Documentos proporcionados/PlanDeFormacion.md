Programa: QA Automation con Playwright, TypeScript e IA aplicada
Objetivo general

Formar a una persona para que pueda diseñar, implementar, ejecutar y mantener pruebas automatizadas modernas para aplicaciones web usando Playwright + TypeScript, integrándolas en pipelines CI/CD, aplicando buenas prácticas de QA y utilizando herramientas de IA para acelerar tareas como análisis de requisitos, generación de casos de prueba, debugging, documentación y mantenimiento de suites automatizadas.

Playwright es una buena elección porque soporta TypeScript de forma nativa y permite automatizar pruebas end-to-end en Chromium, Firefox y WebKit, además de incluir runner, assertions, paralelización, reportes y herramientas de depuración.

Duración recomendada

10 semanas — 80 a 100 horas totales

Distribución sugerida:

Bloque	Duración
Fundamentos de QA y testing	1 semana
TypeScript básico para QA	1 semana
Playwright básico	2 semanas
Playwright intermedio/avanzado	2 semanas
API testing, CI/CD y reportes	1.5 semanas
IA aplicada a QA	1 semana
Proyecto final realista	1.5 semanas
Semana 1 — Fundamentos de QA y calidad de software

Duración estimada: 8–10 horas

Objetivos

Al finalizar esta semana, la persona debe entender qué hace un QA moderno, cómo se planifican pruebas y cómo se decide qué automatizar.

Temas
Qué es QA, QC y Testing.
Ciclo de vida del software: SDLC y STLC.
Estrategias QA
Tecnicas de generacion de pruebas QA
Tipos de pruebas:
Funcionales.
Regresión.
Smoke testing.
Sanity testing.
End-to-end.
Integración.
API testing.
Exploratorias.
Pruebas de aceptación.
Pirámide de testing.
Criterios de aceptación.
Historias de usuario.
Casos de prueba manuales.
Bugs: severidad, prioridad y ciclo de vida.
Herramientas habituales:
Jira.
TestRail/Xray/Zephyr.
GitHub/GitLab.
Postman.
Playwright.
Práctica

Crear un pequeño documento de pruebas para una web real o demo, por ejemplo:

Login.
Registro.
Búsqueda.
Carrito de compra.
Checkout simulado.
Entregable

Una matriz básica con:

Historia de usuario	Criterio de aceptación	Caso de prueba	Resultado esperado	Prioridad
Semana 2 — TypeScript básico para automatización

Duración estimada: 8–10 horas

Objetivos

Aprender el TypeScript necesario para escribir pruebas automatizadas mantenibles.

Temas
Lenguaje Gherkin
Cucumber
JavaScript vs TypeScript.
Variables: let, const.
Tipos básicos:
string
number
boolean
array
object
Funciones.
Promesas y async/await.
Imports y exports.
Interfaces y tipos.
Manejo básico de errores.
Uso de Node.js y npm.
Estructura de un proyecto TypeScript.
Práctica

Crear scripts simples para:

Validar datos de usuarios.
Simular una respuesta de API.
Crear funciones reutilizables.
Leer datos desde arrays u objetos.
Entregable

Mini repositorio con ejercicios TypeScript aplicados a QA:

type User = {
  email: string;
  password: string;
};

function isValidEmail(email: string): boolean {
  return email.includes("@");
}
Semana 3 — Introducción a Playwright

Duración estimada: 8–10 horas

Objetivos

Instalar Playwright, entender su estructura y crear las primeras pruebas end-to-end.

Temas
Instalación de Playwright.
Estructura de carpetas.
Primer test.
Uso de test y expect.
Navegación con page.goto().
Localizadores:
getByRole
getByText
getByLabel
locator
Assertions básicas.
Modo headed y headless.
Playwright Inspector.
Codegen.

Playwright Test proporciona las funciones test y expect para declarar pruebas y escribir assertions, lo que lo hace adecuado para enseñar automatización desde una base clara y práctica.

Práctica

Automatizar pruebas sobre una aplicación demo:

Abrir página.
Validar título.
Hacer login.
Validar mensaje de error.
Validar navegación.
Entregable

Suite básica:

import { test, expect } from '@playwright/test';

test('usuario puede iniciar sesión correctamente', async ({ page }) => {
  await page.goto('https://example.com/login');
  await page.getByLabel('Email').fill('user@test.com');
  await page.getByLabel('Password').fill('Password123');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.getByText('Dashboard')).toBeVisible();
});
Semana 4 — Playwright aplicado a flujos reales

Duración estimada: 8–10 horas

Objetivos

Automatizar flujos completos similares a los usados en empresas.

Temas
Selectores robustos.
Buenas prácticas con localizadores.
Esperas automáticas.
Evitar waitForTimeout.
Formularios.
Tablas.
Modales.
Menús desplegables.
Validación de mensajes.
Capturas y videos.
Trazas con Playwright Trace Viewer.
Práctica

Automatizar una aplicación tipo e-commerce:

Login.
Buscar producto.
Filtrar resultados.
Añadir al carrito.
Validar total.
Simular checkout.
Entregable

Suite de 8 a 12 pruebas end-to-end.

Semana 5 — Diseño mantenible: Page Object Model y arquitectura

Duración estimada: 8–10 horas

Objetivos

Aprender a organizar pruebas para que sean mantenibles, reutilizables y escalables.

Temas
Problemas de tests duplicados.
Page Object Model.
Fixtures.
Helpers.
Datos de prueba.
Separación entre lógica de test y lógica de página.
Configuración por ambientes.
Variables de entorno.
Convenciones de nombres.
Organización de carpetas.
Estructura sugerida
tests/
  login.spec.ts
  checkout.spec.ts

pages/
  LoginPage.ts
  ProductsPage.ts
  CartPage.ts

fixtures/
  users.ts

utils/
  testData.ts
Práctica

Refactorizar las pruebas de la semana anterior usando Page Object Model.

Entregable

Framework básico de automatización con estructura profesional.

Semana 6 — Playwright intermedio y avanzado

Duración estimada: 8–10 horas

Objetivos

Dominar funcionalidades necesarias en proyectos reales.

Temas
Autenticación persistente.
storageState.
Pruebas parametrizadas.
Hooks:
beforeEach
afterEach
beforeAll
Paralelización.
Reintentos.
Tags de pruebas.
Configuración por navegador.
Mobile emulation.
Screenshots, videos y traces.
Manejo de archivos:
Upload.
Download.
Testing visual básico.
Práctica

Crear una suite con:

Pruebas para desktop.
Pruebas para mobile.
Login reutilizable.
Datos parametrizados.
Reportes HTML.
Entregable

Suite profesional con configuración multi-browser y multi-device.

Semana 7 — API Testing con Playwright

Duración estimada: 6–8 horas

Objetivos

Aprender a validar APIs y combinar pruebas API + UI.

Temas
Qué es una API REST.
Métodos HTTP:
GET.
POST.
PUT.
PATCH.
DELETE.
Status codes.
Headers.
JSON.
Validación de respuestas.
Uso de request en Playwright.
Crear datos por API antes de una prueba UI.
Limpiar datos después de una prueba.
Contratos básicos de API.
Práctica

Automatizar una API pública o demo:

Crear usuario.
Consultar usuario.
Actualizar usuario.
Eliminar usuario.
Validar errores.
Entregable

Suite API + UI donde los datos se preparan mediante API antes de ejecutar el flujo visual.

Semana 8 — CI/CD, GitHub Actions y reportes

Duración estimada: 6–8 horas

Objetivos

Ejecutar pruebas automáticamente como se hace en entornos empresariales.

Temas
Git básico:
clone
branch
commit
pull request
GitHub Actions.
Ejecución automática en cada push.
Instalación de dependencias en pipeline.
Ejecución headless.
Reportes HTML.
Artefactos.
Variables de entorno.
Buenas prácticas para pipelines QA.
Quality gates.

La demanda actual está muy conectada con la integración de pruebas en pipelines CI/CD. El mercado de software testing sigue creciendo y se asocia cada vez más con automatización, calidad continua e integración directa en procesos de entrega de software.

Práctica

Configurar GitHub Actions para ejecutar las pruebas automáticamente.

Entregable

Pipeline funcional con:

Instalación de Node.
Instalación de Playwright.
Ejecución de tests.
Publicación de reporte.

Ejemplo conceptual:

name: Playwright Tests

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
Semana 9 — IA aplicada al trabajo de QA Automation

Duración estimada: 8–10 horas

Objetivos

Aprender a usar IA como asistente de productividad sin depender ciegamente de ella.

Contexto actual

La IA generativa ya está impactando directamente el área de Quality Engineering. El World Quality Report 2025–26 indica que el 43% de las organizaciones están experimentando con GenAI en QA, aunque solo el 15% la ha escalado a nivel empresarial, lo que muestra una oportunidad clara para perfiles QA que sepan combinar automatización, criterio técnico e IA.

Temas
Uso de IA para analizar requisitos.
Generación de casos de prueba.
Identificación de escenarios borde.
Generación inicial de tests Playwright.
Refactorización de código.
Explicación de errores.
Debugging asistido.
Generación de datos de prueba.
Documentación automática.
Riesgos:
Tests incorrectos.
Selectores frágiles.
Falsos positivos.
Falsos negativos.
Dependencia excesiva.
Prompts útiles para QA.
Validación humana de resultados generados por IA.
Práctica

Usar IA para convertir esta historia de usuario en casos de prueba y luego en tests automatizados:

Como usuario registrado, quiero poder añadir productos al carrito para comprarlos posteriormente.

Ejemplos de prompts útiles
Actúa como QA Automation Engineer. A partir de esta historia de usuario, genera casos de prueba positivos, negativos y de borde.
Convierte estos casos de prueba en tests Playwright usando TypeScript y buenas prácticas de localizadores.
Refactoriza este test usando Page Object Model.
Analiza este error de Playwright y sugiere posibles causas y soluciones.
Entregable

Documento comparando:

Tarea	Hecha manualmente	Hecha con IA	Revisión humana necesaria
Casos de prueba	Sí	Sí	Alta
Test automatizado	Sí	Sí	Alta
Debugging	Sí	Sí	Media
Documentación	Sí	Sí	Media
Semana 10 — Proyecto final realista

Duración estimada: 12–16 horas

Objetivo

Construir un proyecto completo de automatización similar a una prueba técnica o proyecto real de empresa.

Proyecto sugerido

Automatizar una aplicación web tipo:

E-commerce.
CRM.
Sistema de reservas.
Dashboard administrativo.
Aplicación bancaria demo.
Aplicación de gestión de tareas.
Requisitos mínimos del proyecto
Repositorio en GitHub.
README profesional.
Instalación documentada.
Tests UI con Playwright.
Tests API.
Page Object Model.
Datos de prueba.
Configuración por ambiente.
Reporte HTML.
Pipeline CI/CD.
Uso documentado de IA.
Evidencia de ejecución.
Suite mínima esperada
Módulo	Número de pruebas
Login	4
Registro o creación de entidad	3
Búsqueda/listado	3
Flujo principal de negocio	5
API	5
Responsive/mobile	2
Regresión crítica	5

Total recomendado: 25 a 30 pruebas automatizadas.

Entregable final

Un repositorio que pueda mostrarse en entrevistas laborales.

Estructura sugerida:

qa-playwright-typescript-project/
  .github/
    workflows/
      playwright.yml
  pages/
  tests/
    ui/
    api/
  fixtures/
  utils/
  playwright.config.ts
  package.json
  README.md
Plan resumido por sesiones
Modalidad de 20 sesiones de 2 horas
Sesión	Tema	Duración
1	Introducción a QA, testing y rol del QA Automation	2 h
2	Casos de prueba, bugs, criterios de aceptación	2 h
3	TypeScript básico para QA	2 h
4	Async/await, objetos, funciones y datos de prueba	2 h
5	Instalación de Playwright y primer test	2 h
6	Localizadores y assertions	2 h
7	Automatización de formularios y navegación	2 h
8	Proyecto práctico: login y flujo básico	2 h
9	Page Object Model	2 h
10	Fixtures, helpers y estructura profesional	2 h
11	Autenticación, storageState y tests parametrizados	2 h
12	Multi-browser, mobile, screenshots, traces	2 h
13	API testing con Playwright	2 h
14	Preparación de datos por API + validación UI	2 h
15	Git, GitHub y flujo de trabajo QA	2 h
16	GitHub Actions y reportes	2 h
17	IA para generar casos de prueba y escenarios	2 h
18	IA para generar, revisar y depurar tests	2 h
19	Proyecto final: implementación guiada	2 h
20	Presentación, revisión, entrevista técnica y mejoras	2 h

Además de estas sesiones, conviene añadir 40 a 60 horas de práctica individual.

Competencias que debe dominar al finalizar
Técnicas
Escribir pruebas automatizadas con Playwright.
Usar TypeScript básico/intermedio.
Automatizar flujos web reales.
Validar APIs.
Diseñar Page Object Model.
Ejecutar pruebas en CI/CD.
Interpretar reportes, traces y errores.
Mantener suites de regresión.
QA
Diseñar casos de prueba.
Priorizar escenarios.
Reportar bugs claramente.
Entender criterios de aceptación.
Diferenciar qué automatizar y qué no.
Trabajar con metodologías ágiles.
IA aplicada
Generar casos de prueba con IA.
Crear borradores de tests.
Mejorar código existente.
Explicar errores.
Generar documentación.
Revisar críticamente resultados generados por IA.
Proyectos prácticos recomendados
Proyecto 1 — Login y gestión de usuarios

Duración: 1 semana

Automatizar:

Login válido.
Login inválido.
Campos obligatorios.
Logout.
Validación de sesión.
Proyecto 2 — E-commerce

Duración: 2 semanas

Automatizar:

Búsqueda de productos.
Filtros.
Carrito.
Checkout.
Validación de precios.
Pruebas responsive.
Proyecto 3 — API + UI

Duración: 1 semana

Automatizar:

Crear datos por API.
Validarlos desde la interfaz.
Eliminar datos por API.
Validar errores.
Proyecto 4 — Framework final profesional

Duración: 2 semanas

Debe incluir:

Playwright.
TypeScript.
Page Objects.
API testing.
GitHub Actions.
Reportes.
README.
Uso documentado de IA.
Herramientas necesarias
Obligatorias
Node.js.
npm.
TypeScript.
Playwright.
Git.
GitHub.
VS Code.
Chrome/Firefox/WebKit.
GitHub Actions.
Recomendadas
Postman.
Jira o Trello.
Docker básico.
Allure Report.
ESLint.
Prettier.
ChatGPT, Copilot o herramienta IA similar.
Criterios de evaluación

La persona estará lista para un rol junior o trainee de QA Automation si puede:

Explicar qué casos automatizaría y por qué.
Crear pruebas Playwright desde cero.
Usar TypeScript sin copiar todo de IA.
Organizar pruebas con Page Object Model.
Ejecutar la suite localmente y en CI.
Leer errores y traces.
Mantener selectores robustos.
Crear pruebas API básicas.
Documentar el proyecto.
Defender su proyecto en una entrevista.
Perfil laboral objetivo

Al finalizar el programa, la persona puede aspirar a posiciones como:

QA Automation Trainee.
Junior QA Automation Engineer.
QA Tester con automatización.
Software Tester Junior.
Test Automation Junior.
QA Engineer Junior con Playwright.

La tendencia del mercado favorece perfiles que no solo “graban scripts”, sino que entienden calidad, automatización, CI/CD, APIs e IA. La IA no elimina la necesidad de criterio QA; aumenta la importancia de saber revisar, diseñar buenos escenarios y mantener pruebas confiables. Tricentis también identifica para 2026 una evolución hacia testing asistido por IA y enfoques de agentic testing, lo que refuerza la conveniencia de incluir IA desde el inicio de la formación.

Recomendación final de ritmo

Para una formación rápida pero realista:

Opción equilibrada:
10 semanas, 2 sesiones guiadas por semana, 2 horas por sesión, más 4 a 6 horas de práctica semanal.

Opción intensiva:
6 semanas, 4 sesiones por semana, 2 horas por sesión, más práctica diaria.

Opción mínima viable:
4 semanas, centrada solo en TypeScript básico, Playwright, Page Object Model y CI/CD. Esta opción sirve para iniciar, pero no alcanza la misma solidez para entrevistas o trabajo real.

Mi recomendación es usar el plan de 10 semanas, porque permite construir portafolio, practicar errores reales y llegar con un proyecto demostrable.