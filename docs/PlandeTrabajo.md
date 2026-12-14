# Plan de trabajo — Desarrollo de plataforma web

**Versión:** 1.0  
**Estado:** Planificación  
**Tecnologías principales:** Next.js, TypeScript, CSS y PostgreSQL.

---

## 1. Objetivo general

Desarrollar una plataforma web inicialmente estática, enfocada en presentar los servicios de un negocio y captar potenciales clientes.

El proyecto deberá contar con una arquitectura escalable que permita incorporar posteriormente funcionalidades dinámicas, como agendamiento de horas, gestión de clientes, pagos en línea y administración de reservas, sin tener que reconstruir completamente el sitio.

## 2. Stack tecnológico

| Área | Tecnología |
|---|---|
| Diseño UI/UX | Figma |
| Editor de código | Visual Studio Code |
| Framework Front-End | Next.js |
| Lenguaje | TypeScript |
| Estilos | CSS Modules / CSS |
| Control de versiones | Git y GitHub |
| Base de datos futura | PostgreSQL |
| Back-End futuro | API de Next.js o Django |
| Pagos futuros | Transbank Webpay y Mercado Pago |

**Criterio tecnológico:** Se utilizará Next.js como framework principal. La primera versión tendrá contenido estático, pero se mantendrá la posibilidad de incorporar funcionalidades de servidor en etapas posteriores.

Se recomienda elegir desde el inicio un alojamiento compatible con las funcionalidades de servidor de Next.js, aunque inicialmente no se utilicen.

---

# 3. Plan de desarrollo por fases

## FASE 1 — Diseño e implementación de la página web estática

**Objetivo:** Construir la primera versión pública del sitio web, respetando el diseño elaborado en Figma.

### Actividades

- [ ] Revisar y organizar el proyecto de Figma.
- [ ] Definir la estructura de navegación.
- [ ] Identificar los componentes reutilizables.
- [ ] Definir colores, tipografías y variables de diseño.
- [ ] Preparar imágenes, iconos y recursos gráficos.
- [ ] Crear el proyecto Next.js con TypeScript.
- [ ] Implementar la estructura HTML mediante componentes React.
- [ ] Desarrollar los estilos CSS.
- [ ] Implementar la versión responsive para dispositivos móviles.
- [ ] Incorporar navegación entre secciones.
- [ ] Implementar formularios de contacto, cuando corresponda.
- [ ] Realizar pruebas visuales y funcionales.

### Secciones previstas

- Página de inicio.
- Presentación del negocio.
- Servicios ofrecidos.
- Información de contacto.
- Preguntas frecuentes, si corresponde.
- Footer.

### Entregables

- Página web funcional.
- Diseño adaptado a dispositivos móviles.
- Código organizado y documentado.
- Repositorio GitHub.
- Primera versión publicada en Internet.

**Criterio de finalización:** El sitio debe representar correctamente el diseño de Figma, funcionar en dispositivos móviles y permitir que los usuarios consulten la información del negocio.

---

## FASE 2 — Implementación del sistema de agendamiento

**Objetivo:** Transformar la página informativa en una plataforma que permita a los usuarios reservar horas.

### Actividades

- [ ] Diseñar el flujo de reserva.
- [ ] Diseñar la interfaz del calendario.
- [ ] Definir los servicios disponibles.
- [ ] Establecer duración y disponibilidad de cada servicio.
- [ ] Implementar selección de fechas.
- [ ] Implementar selección de horarios.
- [ ] Crear el formulario de datos del cliente.
- [ ] Diseñar e implementar el modelo de datos.
- [ ] Configurar PostgreSQL.
- [ ] Desarrollar la API de reservas.
- [ ] Implementar registro de reservas.
- [ ] Evitar reservas duplicadas o incompatibles.
- [ ] Implementar confirmaciones de reserva.

### Funcionalidades previstas

- Visualización de horarios disponibles.
- Selección de servicio.
- Selección de fecha y hora.
- Registro de información del cliente.
- Confirmación de reserva.
- Consulta del estado de una reserva.

### Entregables

- Sistema de agendamiento funcional.
- Base de datos PostgreSQL.
- API para gestionar reservas.
- Interfaz de reservas integrada con la página existente.

**Criterio de finalización:** Un usuario debe poder completar una reserva y el sistema debe registrar correctamente la información, evitando conflictos de horarios.

---

## FASE 3 — Integración de pagos en línea

**Objetivo:** Permitir que los clientes puedan pagar por los servicios contratados directamente desde la plataforma.

### Actividades

- [ ] Analizar las alternativas de integración de pagos.
- [ ] Crear las cuentas comerciales correspondientes.
- [ ] Revisar los requisitos técnicos de Transbank y Mercado Pago.
- [ ] Implementar la creación de órdenes de pago.
- [ ] Integrar Mercado Pago Checkout Pro.
- [ ] Integrar Transbank Webpay Plus.
- [ ] Implementar retorno desde las plataformas de pago.
- [ ] Implementar verificación de transacciones desde el servidor.
- [ ] Registrar los estados de los pagos.
- [ ] Vincular los pagos con las reservas.
- [ ] Realizar pruebas en ambientes de integración.
- [ ] Realizar pruebas de seguridad.

### Funcionalidades previstas

- Pago mediante Mercado Pago.
- Pago mediante Webpay.
- Identificación de pagos aprobados y rechazados.
- Registro de transacciones.
- Actualización del estado de las reservas.
- Historial de pagos.

### Entregables

- Integración con las plataformas de pago.
- Sistema de órdenes y transacciones.
- Registro de pagos en PostgreSQL.
- Sistema de confirmación de pagos.

**Criterio de finalización:** El sistema debe procesar pagos correctamente y verificar su resultado desde el servidor antes de marcar una reserva como pagada.

**Consideración de seguridad:** Las credenciales privadas y las operaciones de pago deben mantenerse exclusivamente en el servidor. Nunca deben exponerse en el código JavaScript del navegador.

---

## FASE 4 — Panel administrativo y gestión del negocio

**Objetivo:** Incorporar herramientas para administrar la plataforma y sus operaciones.

### Actividades

- [ ] Diseñar el panel administrativo en Figma.
- [ ] Implementar autenticación.
- [ ] Definir roles y permisos.
- [ ] Desarrollar el panel de administración.
- [ ] Implementar gestión de clientes.
- [ ] Implementar gestión de servicios.
- [ ] Implementar gestión de horarios.
- [ ] Implementar gestión de reservas.
- [ ] Implementar gestión de pagos.
- [ ] Incorporar reportes y estadísticas.

### Funcionalidades previstas

- Inicio de sesión administrativo.
- Visualización de reservas.
- Modificación y cancelación de reservas.
- Administración de clientes.
- Configuración de horarios disponibles.
- Administración de servicios.
- Consulta de pagos.
- Reportes de actividad.

### Entregables

- Panel administrativo.
- Sistema de autenticación y autorización.
- Herramientas de gestión.
- Reportes básicos.

**Criterio de finalización:** El administrador debe poder gestionar los principales aspectos operativos del negocio desde una interfaz centralizada.

---

# 4. Arquitectura general del proyecto

La arquitectura evolucionará progresivamente:

```text
                    USUARIO
                       |
                       v
                 NEXT.JS
              FRONT-END WEB
                       |
             -------------------
             |        |        |
             v        v        v
          INICIO   SERVICIOS  CONTACTO
                       |
                 ETAPA FUTURA
                       |
                       v
                  API / SERVER
                       |
             -------------------
             |        |        |
             v        v        v
        RESERVAS   CLIENTES   PAGOS
             |        |        |
             -------------------
                       |
                       v
                  POSTGRESQL
                       |
                       v
              SERVICIOS EXTERNOS
                 |           |
                 v           v
              WEBPAY    MERCADO PAGO
```

La primera fase solamente requiere implementar el sitio público. El resto de los módulos se incorporarán progresivamente.

# 5. Organización inicial del proyecto

Estructura de referencia para comenzar con Next.js:

```text
proyecto-web/
│
├── public/
│   ├── images/
│   └── icons/
│
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── layout.tsx
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── Hero/
│   │   └── ServiceCard/
│   │
│   ├── styles/
│   │
│   └── lib/
│
├── package.json
├── tsconfig.json
└── README.md
```

La estructura podrá ampliarse con módulos de reservas, autenticación, pagos y administración cuando se desarrollen las siguientes fases.

# 6. Control de calidad

Se realizarán verificaciones durante todo el proyecto.

| Área | Verificación |
|---|---|
| Diseño | Correspondencia con Figma |
| Responsive | Adaptación a móviles y escritorio |
| Navegación | Funcionamiento de enlaces y menús |
| Rendimiento | Velocidad de carga |
| Accesibilidad | Contraste, etiquetas y navegación |
| Seguridad | Validación de datos y protección de operaciones |
| Pagos | Verificación de transacciones |
| Reservas | Prevención de conflictos de horarios |

# 7. Hitos del proyecto

| Hito | Resultado esperado |
|---|---|
| H1 | Diseño Figma definido |
| H2 | Proyecto Next.js configurado |
| H3 | Página web estática terminada |
| H4 | Primera publicación en Internet |
| H5 | Sistema de reservas operativo |
| H6 | Integración de pagos terminada |
| H7 | Panel administrativo operativo |

Los hitos H5, H6 y H7 se ejecutarán solamente cuando exista justificación para ampliar el producto.

# 8. Consideraciones de escalabilidad

Para evitar reconstrucciones innecesarias:

1. Mantener los componentes visuales independientes de la lógica de negocio.
2. Separar la interfaz del acceso a los datos.
3. Centralizar los estilos y variables de diseño.
4. Utilizar componentes reutilizables.
5. Mantener el código versionado en GitHub.
6. Diseñar una estructura de datos que permita incorporar reservas, clientes y transacciones.
7. Mantener las operaciones sensibles en el servidor.
8. Evitar depender de servicios externos que dificulten futuras modificaciones.

# 9. Resultado esperado

Al finalizar el desarrollo completo, se espera contar con una plataforma web que permita:

- Presentar los servicios del negocio.
- Captar potenciales clientes.
- Permitir reservas de horas.
- Gestionar clientes y disponibilidad.
- Procesar pagos mediante Webpay y Mercado Pago.
- Administrar las operaciones desde un panel privado.
- Consultar información y estadísticas del negocio.

La plataforma se construirá de forma incremental. La primera versión será una página web estática y las funcionalidades adicionales se desarrollarán en función de las necesidades y resultados obtenidos.

---

**Fin del plan de trabajo.**