# Documento de Requerimientos — Página Web Informativa

**Proyecto:** Plataforma web de servicios de podología  
**Versión:** 1.0  
**Alcance:** Primera versión — Página web estática (MVP)  
**Tecnologías previstas:** Next.js, TypeScript y CSS.

---

# 1. Descripción general

## 1.1. Objetivo del proyecto

Desarrollar una página web informativa que permita presentar la empresa, dar a conocer sus servicios de podología y facilitar el contacto entre potenciales clientes y el establecimiento.

El sitio deberá proporcionar información clara sobre la empresa, sus instalaciones, los tratamientos ofrecidos, los horarios de atención, la ubicación y las experiencias de otros clientes.

La plataforma tendrá como objetivo principal mejorar la presencia digital del negocio y facilitar que los usuarios soliciten una hora de atención mediante los canales de contacto disponibles.

## 1.2. Alcance inicial

La primera versión estará compuesta por una página web estática de navegación mediante secciones.

No se implementará inicialmente un sistema interno de reservas, procesamiento de pagos, registro de usuarios ni administración de clientes.

El sitio tendrá enlaces y mecanismos de contacto externos que permitan a los interesados comunicarse directamente con el establecimiento.

---

# 2. Requerimientos funcionales

Los requerimientos funcionales describen las acciones y características que deberá ofrecer el sistema.

## RF-01 — Sección de inicio

**Descripción:** El sistema deberá disponer de una sección principal que presente la empresa y comunique su propuesta de valor.

**Características:**
- Presentar el nombre y la identidad visual de la empresa.
- Mostrar una descripción general del establecimiento.
- Informar quién presta los servicios y qué tipo de atención ofrece.
- Incorporar un botón principal denominado "Pedir hora".
- Incorporar un acceso directo a WhatsApp.
- Permitir la navegación hacia las demás secciones del sitio.

**Resultado esperado:** El usuario podrá identificar rápidamente el propósito del negocio y acceder a los canales de solicitud de atención.

## RF-02 — Sección del local

**Descripción:** El sistema deberá disponer de una galería visual que permita conocer las instalaciones y el equipamiento del establecimiento.

**Características:**
- Incorporar un carrusel de imágenes.
- Mostrar fotografías del lugar de atención.
- Mostrar fotografías del equipamiento utilizado.
- Permitir avanzar y retroceder entre las imágenes.
- Permitir visualizar imágenes en dispositivos móviles.
- Incluir descripciones alternativas en las imágenes para mejorar la accesibilidad.

**Resultado esperado:** El usuario podrá conocer visualmente las instalaciones antes de acudir al establecimiento.

## RF-03 — Sección de servicios

**Descripción:** El sistema deberá presentar los servicios de podología ofrecidos por la empresa.

**Servicios iniciales:**
- Quiropodia.
- Tratamiento de uña encarnada.
- Atención y cuidado del pie diabético.
- Evaluación y uso de plantillas.
- Otros servicios que el establecimiento decida incorporar.

**Características:**
- Mostrar el nombre de cada servicio.
- Incorporar una descripción informativa.
- Permitir organizar los servicios mediante tarjetas o elementos visuales.
- Mantener una presentación uniforme.
- Incorporar imágenes o iconografía cuando corresponda.

**Resultado esperado:** El usuario podrá identificar los servicios disponibles y conocer brevemente en qué consiste cada uno.

## RF-04 — Sección de horarios

**Descripción:** El sistema deberá presentar los horarios de atención del establecimiento.

**Características:**
- Mostrar los días de atención.
- Mostrar los horarios correspondientes a cada día.
- Identificar los días de cierre.
- Presentar la información mediante una tabla o estructura visual equivalente.
- Mantener un formato comprensible desde dispositivos móviles.

**Resultado esperado:** El usuario podrá consultar los días y horarios en que puede acudir al establecimiento.

## RF-05 — Sección de ubicación

**Descripción:** El sistema deberá proporcionar información geográfica del establecimiento para facilitar su localización.

**Características:**
- Mostrar un mapa de ubicación.
- Presentar la dirección completa.
- Incorporar un botón o enlace denominado "Cómo llegar".
- Permitir abrir la ubicación en Google Maps.
- Adaptar el mapa a distintos tamaños de pantalla.

**Resultado esperado:** El usuario podrá identificar la ubicación del establecimiento y obtener indicaciones para llegar.

## RF-06 — Sección de reseñas

**Descripción:** El sistema deberá presentar información sobre la reputación del establecimiento y experiencias de clientes anteriores.

**Características:**
- Mostrar la puntuación de Google en formato de texto.
- Indicar el número de reseñas cuando se disponga de ese dato.
- Incorporar entre dos y tres testimonios de clientes.
- Presentar los testimonios mediante tarjetas o elementos visuales.
- Identificar los testimonios de manera adecuada, respetando la autorización de publicación.

**Resultado esperado:** El usuario podrá conocer referencias sobre la experiencia de otros clientes y la valoración del establecimiento.

**Consideración:** En esta primera versión, la puntuación y los testimonios serán contenido informativo administrado manualmente. No se implementará una integración automática con la API de Google.

## RF-07 — Sección de contacto

**Descripción:** El sistema deberá proporcionar distintos canales para que los usuarios puedan comunicarse con el establecimiento.

**Características:**
- Mostrar el número telefónico de contacto.
- Incorporar un enlace directo a WhatsApp.
- Incorporar un formulario de contacto.
- Mostrar enlaces a las redes sociales de la empresa.
- Permitir abrir los canales externos desde dispositivos móviles y computadores.

**Campos del formulario:**
- Nombre.
- Número telefónico.
- Correo electrónico.
- Motivo de consulta o mensaje.

**Resultado esperado:** El usuario podrá seleccionar un canal de comunicación y enviar una consulta al establecimiento.

**Consideración técnica:** El formulario deberá conectarse a un servicio externo de recepción de mensajes o mecanismo equivalente. La interfaz por sí sola no garantiza el envío ni almacenamiento de información.

## RF-08 — Navegación entre secciones

**Descripción:** El sistema deberá permitir que los usuarios se desplacen entre las diferentes secciones de la página.

**Características:**
- Incorporar un menú de navegación.
- Permitir acceder a Inicio, Local, Servicios, Horarios, Ubicación, Reseñas y Contacto.
- Implementar navegación mediante enlaces a las secciones correspondientes.
- Mantener una navegación sencilla e intuitiva.
- Incorporar un menú adaptable a dispositivos móviles.

**Resultado esperado:** El usuario podrá acceder rápidamente a la información que necesita sin tener que abandonar la página.

## RF-09 — Accesos directos de contacto

**Descripción:** El sistema deberá proporcionar accesos visibles a los principales canales de solicitud de atención.

**Características:**
- El botón "Pedir hora" deberá dirigir al canal de solicitud de atención definido por el establecimiento.
- El acceso a WhatsApp deberá abrir una conversación con el número comercial correspondiente.
- El teléfono deberá permitir iniciar una llamada desde dispositivos compatibles.
- Los enlaces deberán funcionar correctamente.

**Resultado esperado:** El usuario podrá comunicarse con el establecimiento de manera rápida y directa.

---

# 3. Requerimientos no funcionales

Los requerimientos no funcionales establecen las condiciones de calidad que deberá cumplir el sistema.

## RNF-01 — Diseño responsive

La página deberá adaptarse correctamente a diferentes resoluciones de pantalla.

Se deberá contemplar:
- Computadores de escritorio.
- Notebooks.
- Tablets.
- Teléfonos móviles.

La distribución de los elementos deberá ajustarse al espacio disponible, evitando desplazamientos horizontales innecesarios.

## RNF-02 — Usabilidad

La interfaz deberá ser sencilla e intuitiva.

Se deberá garantizar:
- Navegación comprensible.
- Información organizada por secciones.
- Botones y enlaces fácilmente identificables.
- Textos legibles.
- Acceso sencillo a los canales de contacto.

## RNF-03 — Rendimiento

La página deberá optimizar sus recursos para reducir los tiempos de carga.

Se deberá considerar:
- Optimización de imágenes.
- Uso de formatos de imagen modernos cuando sea posible.
- Carga diferida de imágenes que no estén inicialmente visibles.
- Reducción de recursos innecesarios.
- Uso eficiente de CSS y JavaScript.

## RNF-04 — Compatibilidad

El sistema deberá funcionar correctamente en navegadores modernos.

Se considerarán principalmente:
- Google Chrome.
- Microsoft Edge.
- Mozilla Firefox.
- Safari.

## RNF-05 — Accesibilidad

La página deberá facilitar el acceso a personas con distintas necesidades de interacción.

Se deberá considerar:
- Contraste adecuado entre texto y fondo.
- Textos alternativos para imágenes.
- Etiquetas descriptivas en formularios.
- Navegación mediante teclado.
- Estructura semántica HTML.
- Identificación clara de botones y enlaces.

Se tomará WCAG 2.2 nivel AA como referencia de accesibilidad.

## RNF-06 — Posicionamiento SEO

La página deberá incorporar elementos básicos que faciliten su indexación en motores de búsqueda.

Se deberá considerar:
- Títulos y descripciones por página.
- Jerarquía adecuada de encabezados.
- Direcciones URL comprensibles.
- Metadatos.
- Etiquetas semánticas.
- Información local del establecimiento.
- Optimización de imágenes.

## RNF-07 — Mantenibilidad

El código deberá estar organizado de manera modular para facilitar modificaciones y futuras ampliaciones.

Se deberá considerar:
- Componentes reutilizables.
- Separación de estructura y estilos.
- Organización de recursos gráficos.
- Uso de variables para colores y estilos comunes.
- Control de versiones mediante Git.
- Documentación básica del proyecto.

## RNF-08 — Seguridad

El sitio deberá implementar buenas prácticas básicas de seguridad.

Se deberá considerar:
- Publicación mediante HTTPS.
- Validación de los datos ingresados en formularios.
- Protección frente a entradas maliciosas.
- No almacenar información sensible innecesaria.
- No exponer credenciales o claves privadas en el Front-End.

---

# 4. Estructura de navegación

La página tendrá una estructura de navegación de una sola página (One Page Website).

| Identificador | Sección | Contenido principal |
|---|---|---|
| SEC-01 | Inicio | Presentación, propuesta de valor y accesos de contacto |
| SEC-02 | Local | Carrusel de instalaciones y equipamiento |
| SEC-03 | Servicios | Catálogo informativo de tratamientos |
| SEC-04 | Horarios | Tabla de horarios de atención |
| SEC-05 | Ubicación | Mapa, dirección y cómo llegar |
| SEC-06 | Reseñas | Puntuación de Google y testimonios |
| SEC-07 | Contacto | Teléfono, WhatsApp, formulario y redes sociales |

---

# 5. Restricciones y exclusiones del alcance inicial

La primera versión se limitará a presentar información y facilitar el contacto.

Las siguientes funcionalidades quedan fuera del alcance inicial:

| Funcionalidad | Estado | Etapa prevista |
|---|---|---|
| Página informativa | Incluida | Fase 1 |
| Galería de imágenes | Incluida | Fase 1 |
| Información de servicios | Incluida | Fase 1 |
| Tabla de horarios | Incluida | Fase 1 |
| Mapa de ubicación | Incluida | Fase 1 |
| Reseñas y testimonios | Incluida | Fase 1 |
| Contacto por WhatsApp | Incluida | Fase 1 |
| Formulario de contacto | Incluido, con servicio externo | Fase 1 |
| Reservas internas | Excluida | Fase 2 |
| Calendario de disponibilidad | Excluido | Fase 2 |
| Registro de clientes | Excluido | Fase 2 |
| Base de datos de reservas | Excluida | Fase 2 |
| Pagos mediante Webpay | Excluidos | Fase 3 |
| Pagos mediante Mercado Pago | Excluidos | Fase 3 |
| Panel administrativo | Excluido | Fase 4 |
| Gestión de usuarios | Excluida | Fase 4 |

---

# 6. Criterios generales de aceptación

La primera versión se considerará terminada cuando cumpla las siguientes condiciones:

- [ ] Todas las secciones definidas se encuentran implementadas.
- [ ] La información de la empresa y los servicios es visible y comprensible.
- [ ] El carrusel permite navegar entre las fotografías.
- [ ] Los horarios se presentan correctamente.
- [ ] El mapa muestra la ubicación correcta.
- [ ] El enlace "Cómo llegar" funciona.
- [ ] La puntuación y los testimonios están correctamente presentados.
- [ ] El número telefónico permite iniciar llamadas desde dispositivos compatibles.
- [ ] El acceso a WhatsApp abre la conversación correspondiente.
- [ ] El formulario permite enviar consultas mediante el servicio externo configurado.
- [ ] La navegación funciona correctamente.
- [ ] La página se visualiza correctamente en escritorio y dispositivos móviles.
- [ ] Se verifica el funcionamiento en los navegadores considerados.
- [ ] El sitio se encuentra publicado mediante HTTPS.

---

# 7. Resultado esperado

Al concluir el alcance inicial, el negocio contará con una página web pública que permitirá:

1. Presentar su identidad y propuesta de valor.
2. Mostrar sus instalaciones y equipamiento.
3. Informar sobre los tratamientos y servicios disponibles.
4. Comunicar sus horarios de atención.
5. Facilitar la ubicación física del establecimiento.
6. Mostrar referencias y testimonios de clientes.
7. Facilitar la comunicación y solicitud de atención.

La solución deberá quedar preparada para evolucionar hacia una plataforma con agendamiento de horas, procesamiento de pagos y administración interna, sin que estas funcionalidades formen parte de la primera entrega.

**Fin del documento de requerimientos — Versión 1.0.**