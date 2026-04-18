# Contexto del Proyecto: Gestión de Talleres

**Última actualización:** 18 de abril de 2026  
**Fuente de datos:** `Contactos talleres - Hoja 1.csv`

---

## Resumen del proyecto

Proyecto de contacto comercial con talleres mecánicos de España. El objetivo es establecer comunicación con talleres de distintas ciudades, enviarles información (presumiblemente sobre un producto o servicio), y registrar si han respondido. El seguimiento se gestiona en una hoja de cálculo de Google Drive con las columnas: Nombre, Ubicación, Mail, Teléfono, Web, Información Enviada, Respuesta Recibida.

---

## Estado actual del CSV (18 abril 2026)

### Totales

| Métrica | Valor |
|---|---|
| Total talleres | 52 |
| Información enviada (contactados) | 30 |
| Pendientes de contactar | 20 (+ 2 sin dato en Zaragoza) |
| Respuestas recibidas | **0** |

### Por ciudad

| Ciudad | Total | Contactados | Sin contactar | Respuestas |
|---|---|---|---|---|
| Madrid | 22 | 22 | 0 | 0 |
| Valencia | 15 | 8 | 7 | 0 |
| Sevilla | 9 | 0 | 9 | 0 |
| Zaragoza | 6 | 4 | 0 (2 sin dato) | 0 |

### Perfil digital de los talleres

| Tipo de email | Talleres | % |
|---|---|---|
| Dominio propio (`@taller.es`) | ~29 | 56% |
| Gmail | ~15 | 29% |
| Hotmail / Hotmail.es | ~8 | 15% |

- **100%** de los talleres tienen algún tipo de web
- **2 talleres** usan builders gratuitos (Wix/Jimdo): *Auto Javi* (Valencia) y *Talleres Family Car* (Madrid)
- **50 talleres** tienen dominio web propio

---

## Análisis realizado y conclusiones principales

### 1. Fase de contacto incompleta
Madrid está completamente cubierto (22/22). Valencia está a mitad (8/15). Sevilla no ha sido contactada en absoluto (0/9). Zaragoza tiene 4 contactados y 2 con datos incompletos.

### 2. Cero respuestas hasta la fecha
Ninguno de los 30 talleres contactados ha respondido aún. Esto puede indicar:
- El proceso es reciente y no ha habido tiempo suficiente para respuesta
- El canal de contacto (email) puede necesitar refuerzo (llamada telefónica, seguimiento)
- El asunto o contenido del mensaje puede no estar generando suficiente interés

### 3. Calidad digital como indicador de respuesta esperada
- Talleres con email de **dominio propio** → mayor profesionalización, es más probable que alguien gestione activamente el correo
- Talleres con **Gmail/Hotmail** → negocio más pequeño, posiblemente el dueño hace de todo; pueden ser más lentos en responder pero también más receptivos a propuestas directas
- Talleres con **web en builder gratuito** (Wix/Jimdo) → menor inversión digital, posiblemente menos receptivos a propuestas tecnológicas

### 4. Sevilla como oportunidad pendiente
Los 9 talleres de Sevilla tienen en su mayoría emails corporativos y webs profesionales. Es el bloque más "limpio" aún por activar.

### 5. Los 2 talleres de Zaragoza sin datos
*Talleres Jocar* y *Talleres Sancho* tienen web profesional y email corporativo pero no se ha registrado si se les envió información. Requieren revisión manual en el CSV.

---

## Próximos pasos identificados

1. **Completar el contacto de Sevilla** — 9 talleres pendientes, todos sin contactar
2. **Completar Valencia** — 7 talleres restantes sin contactar
3. **Revisar Jocar y Sancho (Zaragoza)** — aclarar si fueron contactados o no y actualizar el CSV
4. **Seguimiento a los 30 contactados** — ninguno ha respondido; considerar llamada telefónica o segundo email
5. **Actualizar la columna "Respuesta Recibida"** cuando lleguen respuestas a Gmail

---

## Estrategia recomendada

### Fase 1 — Completar la cobertura (inmediato)
Enviar información a los 16 talleres restantes (7 en Valencia + 9 en Sevilla) antes de hacer seguimiento masivo. Así el seguimiento será uniforme para todos.

### Fase 2 — Seguimiento por canal (1-2 semanas tras el primer envío)
Para los 30 ya contactados sin respuesta, hacer seguimiento en dos vías:
- **Email de recordatorio** breve y directo, con asunto diferente al original
- **Llamada telefónica** a los que tienen número visible (todos tienen teléfono en el CSV) — especialmente eficaz para talleres con Gmail/Hotmail donde el correo puede perderse

### Fase 3 — Segmentación por perfil
Una vez lleguen primeras respuestas, segmentar:
- Talleres con email corporativo → comunicación más formal
- Talleres con Gmail/Hotmail → tono más cercano y directo
- Talleres pequeños (web Wix/Jimdo) → propuesta de valor más simple

### Canales prioritarios por ciudad
| Ciudad | Prioridad | Motivo |
|---|---|---|
| Sevilla | Alta | Sin contactar, 9 talleres, emails corporativos |
| Valencia (resto) | Alta | Incompleto, 7 pendientes |
| Madrid (seguimiento) | Media | Todos contactados, 0 respuestas — activar seguimiento |
| Zaragoza | Media | Aclarar los 2 sin datos, hacer seguimiento a los 4 |

---

## Notas técnicas para Cowork

- El CSV está en: `Contactos talleres - Hoja 1.csv` (en la carpeta del proyecto)
- La hoja original está en Google Drive (cuenta francisco.g.rabago@gmail.com)
- Las columnas booleanas usan `TRUE`/`FALSE` en texto; las filas de cabecera de ciudad (VALENCIA, SEVILLA) no tienen datos — son separadores visuales
- El análisis de Gmail (correos enviados) **no se pudo realizar** porque el MCP de Gmail no autenticó correctamente desde la CLI.

### ⚠️ Tarea pendiente para Cowork
**Analizar los correos enviados en Gmail** a los talleres del CSV y cruzarlo con los datos de "Información Enviada" y "Respuesta Recibida".

Para hacerlo:
1. Abrir este proyecto desde **claude.ai web** (no desde la CLI)
2. Conectar el MCP de Gmail desde `/mcp` → "claude.ai Gmail"
3. Buscar correos enviados a las direcciones del CSV
4. Analizar: fechas de envío, asunto utilizado, si hubo respuesta en el hilo, patrones entre los que sí contestaron
