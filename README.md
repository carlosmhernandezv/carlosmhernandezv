# Carlos Manuel Hernández Vivas

**Analista funcional técnico** · Bogotá, Colombia · Busco rol de tiempo completo, remoto o híbrido · Inglés B1

Convierto reglas de negocio complejas en sistemas que funcionan. Levanto requerimientos, modelo procesos y
datos, y construyo la solución en dominios donde un error es un problema legal o fiscal: facturación electrónica
CFDI 4.0 (México) y DIAN (Colombia), migración de sistemas legados en Excel y VBA, trazabilidad documental,
inventario y nómina.

🌐 [carlosmhernandezv.com](https://carlosmhernandezv.com) · 💼 [LinkedIn](https://www.linkedin.com/in/carlosmanuelhernandezvivas/) · ✉️ carlosmanuelhernandezvivas@gmail.com

## Casos

> El código de mis proyectos para clientes y de mis proyectos propios es privado. Cada caso documenta el problema,
> las decisiones que tomé y los resultados, con capturas de entornos de prueba.

### [Sistema de trazabilidad documental y CFDI](https://carlosmhernandezv.com/caso-cfdi.html)

México, grupo empresarial del sector construcción. **En producción desde noviembre de 2026.** Un sistema
web que reemplaza un Excel con cerca de 7.000 líneas de VBA, con trazabilidad de cada factura hasta su cotización
de origen, consulta diaria del estatus de cada factura en el SAT y conector de Descarga Masiva. Una
especificación por módulo (32), con reglas numeradas y criterios de aceptación ligados a pruebas; despliegue
automático que no publica si falla una prueba.

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `Next.js` `Docker` `pytest` `GitHub Actions`

### [MiComercializadora](https://carlosmhernandezv.com/caso-micomercializadora.html)

Proyecto propio en desarrollo: la plataforma B2B de una comercializadora de empaques, con tienda, pedidos con
crédito, inventario con kardex, rutas con app del conductor que funciona sin señal, caja del punto físico y
facturación DIAN. Las reglas del negocio las decidí yo, antes del código. 8 módulos y 471 pruebas automáticas, en
preparación para piloto. Una sola base de código con dos ediciones.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Supabase` `Tailwind` `Vitest` `Playwright` `Docker`

### [Calculadora de nómina — Colombia](https://carlosmhernandezv.com/nomina.html#ejemplo)

Demo pública. Cada hora se liquida con la regla vigente el día trabajado (Leyes 2101 de 2021 y 2466 de 2025), con
su norma a la vista, festivos calculados y desprendible en PDF. Motor de cálculo con pruebas automáticas.
[Ver el código](https://github.com/carlosmhernandezv/MiPaginaWeb).

`JavaScript` `HTML` `CSS` `Node test runner` `GitHub Actions`

### Cocina a la Colombiana · en desarrollo

Proyecto personal: plataforma para operar un restaurante desde un equipo en el propio local, que sigue vendiendo
sin internet. Caja, comandas de cocina en tiempo real, inventario por recetas, pre-nómina, domicilios y
cumplimiento legal. Falta la imagen de marca, las pruebas automáticas y la puesta en operación.

`TypeScript` `Node.js` `Fastify` `Socket.IO` `PostgreSQL` `Prisma` `React` `Vite`

## Para tu negocio

Además de buscar un rol, trabajo por proyecto con empresas. Estos son los problemas que sé resolver, cada uno con
un caso que lo demuestra:

- **Tu operación vive en un Excel.** Lo convierto en un sistema con reglas claras y sin perder el histórico.
  [Ver el caso](https://carlosmhernandezv.com/caso-cfdi.html)
- **Necesitas factura electrónica.** CFDI en México o DIAN en Colombia, dentro de tu proceso y no como un trámite
  aparte. [Ver cómo quedó](https://carlosmhernandezv.com/caso-cfdi.html#que-construi)
- **Vendes y cobras por WhatsApp.** Pedidos, inventario, entregas y caja en una sola plataforma.
  [Ver el caso](https://carlosmhernandezv.com/caso-micomercializadora.html)
- **No sabes por dónde empezar.** Levanto tu proceso y te entrego las reglas y un prototipo antes de construir
  nada. [Ver un entregable](https://carlosmhernandezv.com/caso-cfdi.html#entregables)

Cómo trabajamos: conversación, reglas y prototipo, entregas por versiones y puesta en marcha.
[Más detalle y contacto](https://carlosmhernandezv.com/#servicios).

## Cómo trabajo

- **Reglas antes que código.** Escribo las reglas de negocio y las restricciones legales en lenguaje del negocio,
  y solo después se construye.
- **La fuente oficial manda.** Valido los datos de origen contra los comprobantes fiscales antes de migrarlos.
- **Documento el porqué.** Especificaciones por módulo y bitácora de decisiones.
- **IA dirigida, no delegada.** Uso Claude Code y asigno el modelo según el riesgo de la tarea; las decisiones las
  reviso y apruebo yo.

## Herramientas

- **Análisis:** levantamiento de requisitos · historias de usuario · reglas de negocio · criterios de aceptación ·
  especificaciones funcionales · Figma
- **Datos:** PostgreSQL · SQL · modelado relacional · migración y conciliación de datos
- **Desarrollo:** Python · FastAPI · TypeScript · Next.js · React · Prisma · Tailwind
- **Calidad y entrega:** pytest · Vitest · Playwright · axe · GitHub Actions (CI/CD) · Docker · Git

En formación: Análisis y Desarrollo de Software (SENA) · certificaciones de analítica de datos de IBM SkillsBuild.
