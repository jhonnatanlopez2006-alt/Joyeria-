# Joyería J-C

Joyería J-C es una tienda web de joyería contemporánea construida con HTML5, CSS3 y JavaScript. El proyecto evolucionó desde un catálogo visual hasta una experiencia interactiva que permite explorar piezas, guardar favoritos, administrar un carrito y registrar pedidos y solicitudes de asesoría en modo demostración.

La aplicación es un prototipo frontend: los datos operativos se conservan en el navegador mediante `localStorage`. No procesa pagos ni utiliza actualmente un backend o una base de datos centralizada.

## Características principales

- Catálogo de productos con búsqueda, filtros, ordenamiento y vista de detalle.
- Búsqueda normalizada para facilitar coincidencias sin depender de mayúsculas o tildes.
- Favoritos y carrito con cantidades y validación frente al stock de demostración.
- Persistencia local de selecciones, pedidos de prueba y solicitudes de asesoría.
- Flujo de confirmación de pedido con validación de formularios y referencia de consulta.
- Historial local y consulta de pedidos mediante su código de referencia.
- Solicitudes de asesoría con validación de fecha y horario, detección de conflictos locales y cancelación.
- Panel con indicadores calculados a partir de los registros disponibles en el navegador.
- Interfaz adaptable, navegación por teclado y respeto por la preferencia de movimiento reducido.
- Recursos visuales alternativos para imágenes y contenido audiovisual que no estén disponibles.

## Tecnologías

| Tecnología | Aplicación |
| --- | --- |
| HTML5 | Estructura de la interfaz. |
| CSS3 | Identidad visual, componentes y diseño responsive. |
| JavaScript (ES Modules) | Lógica de interfaz, catálogo y reglas del negocio. |
| Web Storage | Persistencia local de datos de demostración. |
| Chart.js | Visualización de indicadores cuando el recurso CDN está disponible. |
| Node.js 20+ | Ejecución de pruebas y comprobaciones de sintaxis. |
| GitHub Actions | Automatización de controles de calidad. |

No se utilizan dependencias de testing de terceros. Chart.js y las fuentes tipográficas externas dependen de la conexión y disponibilidad de sus respectivos proveedores.

## Arquitectura y estructura

El proyecto separa la interfaz, los datos del catálogo, las reglas de negocio, la persistencia y las utilidades.

```text
Joyeria-/
├── index.html
├── favicon.svg
├── assets/
│   ├── anillo-solitario-jc.jpg
│   ├── jc-fallback.svg
│   └── solitario-fallback.svg
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── src/
│   ├── data/
│   │   └── products.js
│   ├── models/
│   │   └── shop.js
│   ├── services/
│   │   └── storage.js
│   └── utils/
│       └── format.js
├── tests/
│   ├── shop.test.js
│   └── ui-smoke.mjs
├── documentacion/
│   ├── arquitectura/
│   │   └── README.md
│   ├── decisiones_tecnicas/
│   │   └── ADR-001-frontend.md
│   ├── pruebas/
│   │   └── PLAN.md
│   └── requerimientos/
│       └── FASE_II.md
├── .github/
│   └── workflows/
│       └── quality.yml
├── package.json
└── README.md
```

### Responsabilidades

- `index.html`: punto de entrada y estructura de la aplicación.
- `css/styles.css`: estilos y adaptación a diferentes dispositivos.
- `js/app.js`: coordinación de eventos y renderizado de la interfaz.
- `src/data/products.js`: catálogo de demostración.
- `src/models/shop.js`: reglas de negocio, validaciones y operaciones de tienda.
- `src/services/storage.js`: lectura y escritura en almacenamiento local.
- `src/utils/format.js`: funciones de formato y utilidades.
- `tests/`: pruebas automatizadas de lógica y comprobaciones de interfaz.
- `documentacion/`: arquitectura, requisitos, decisiones técnicas y plan de pruebas.
- `.github/workflows/quality.yml`: flujo de integración continua.

## Requisitos

- Navegador moderno con soporte para módulos JavaScript.
- Python 3 o una herramienta equivalente para levantar un servidor HTTP local.
- Node.js 20 o superior para ejecutar las pruebas.

No se requiere configurar credenciales, variables de entorno ni una base de datos para ejecutar la versión actual.

## Instalación y ejecución local

Clona el repositorio:

```bash
git clone https://github.com/jhonnatanlopez2006-alt/Joyeria-.git
cd Joyeria-
```

Levanta un servidor HTTP desde la raíz del proyecto:

```bash
python -m http.server 5500
```

Abre en el navegador:

```text
http://localhost:5500
```

También puedes utilizar la extensión Live Server de Visual Studio Code. Es importante servir el proyecto por HTTP; abrir `index.html` directamente con `file://` puede impedir la carga de módulos ES.

## Pruebas y calidad

Con Node.js 20 o superior, ejecuta:

```bash
npm run check
npm test
```

- `npm run check`: comprueba la sintaxis de los módulos principales.
- `npm test`: ejecuta las pruebas automatizadas de reglas de negocio.

No es necesario ejecutar `npm install` para las pruebas actuales, ya que no se requieren paquetes de terceros. El flujo de GitHub Actions está definido en `.github/workflows/quality.yml`; el estado real de cada ejecución puede consultarse en la pestaña **Actions** del repositorio.

El plan de pruebas manuales se encuentra en `documentacion/pruebas/PLAN.md`.

## Despliegue

El sitio puede alojarse como contenido estático, por ejemplo mediante GitHub Pages:

1. En el repositorio, abre **Settings → Pages**.
2. Selecciona **Deploy from a branch**.
3. Configura la rama que contiene el proyecto y la carpeta raíz `/(root)`.
4. Guarda la configuración y consulta la URL publicada en esa misma sección.

Los recursos externos, como videos, fuentes o bibliotecas CDN, pueden depender de conexión, políticas de reproducción automática o disponibilidad de terceros.

## Documentación del proyecto

- [Arquitectura](documentacion/arquitectura/README.md)
- [Requisitos de la Fase II](documentacion/requerimientos/FASE_II.md)
- [Decisión de arquitectura ADR-001](documentacion/decisiones_tecnicas/ADR-001-frontend.md)
- [Plan de pruebas](documentacion/pruebas/PLAN.md)

## Alcance y limitaciones

La aplicación representa una experiencia funcional de demostración en el navegador. Los pedidos, favoritos, carrito y solicitudes de asesoría no se sincronizan entre dispositivos ni se procesan en un sistema comercial real.

Actualmente no incluye:

- Pasarela o procesamiento de pagos.
- Autenticación de usuarios ni gestión de roles.
- Backend o API REST.
- Base de datos centralizada.
- Inventario sincronizado entre usuarios.
- Envío real de correos o confirmaciones.
- Agenda multiusuario o reservas efectivas.

El contenido almacenado en `localStorage` puede modificarse o eliminarse desde el navegador y no debe considerarse una fuente confiable para operaciones comerciales.

## Evolución y próximos pasos

La evolución del proyecto está organizada para conservar el frontend existente y permitir una integración posterior con servicios de servidor. Entre los siguientes pasos previstos se encuentran:

1. Desarrollar una API REST con Python y Flask.
2. Integrar persistencia centralizada en SQL Server.
3. Incorporar autenticación, autorización y roles.
4. Implementar administración de productos, inventario y pedidos.
5. Añadir controles transaccionales para evitar inconsistencias de stock.
6. Ampliar las pruebas de extremo a extremo y las validaciones de accesibilidad.

## Equipo

**Proyecto académico:** Joyería J-C  
**Integrantes:** Cristian David Cotrino Vásquez y Jhonnatan Alexander López  
**Institución:** Universidad Manuela Beltrán  
**Programa:** Ingeniería de Software  
**Repositorio:** [jhonnatanlopez2006-alt/Joyeria-](https://github.com/jhonnatanlopez2006-alt/Joyeria-)

---

Este README describe el alcance comprobable del prototipo y distingue las funcionalidades implementadas localmente de las capacidades propuestas para futuras fases.
