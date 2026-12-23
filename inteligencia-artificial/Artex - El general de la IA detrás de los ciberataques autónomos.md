---
title: "Artex - El general de la IA detrás de los ciberataques autónomos"
type: article
tags:
  - ciberseguridad
  - ia
  - agentes-ia
  - seguridad
  - documentacion
status: active
source: https://www.eldiario.es/tecnologia/funciona-artex-general-ia-detras-caos-mundial-ciberataques_1_13751566.html
project: none
date_created: 2026-12-23
date_modified: 2026-12-23
---
# Artex: el «general» de la IA detrás de la ola de ciberataques autónomos

> Nota explicativa basada en el artículo de Carlos del Castillo en [elDiario.es](https://www.eldiario.es/tecnologia/funciona-artex-general-ia-detras-caos-mundial-ciberataques_1_13751566.html) (publicado el 21 de diciembre de 2026, actualizado el 22 de diciembre de 2026), compartido por [Lorenzo Ordóñez (@lordman1982) en X](https://x.com/lordman1982/status/2135616546831499717).

## Qué es Artex (TL;DR)

**Artex** es una herramienta nacida en China en código abierto para ayudar a equipos de ciberseguridad a conectar distintos modelos de IA y detectar fallos en sus sistemas. Tras publicarse y ganar un concurso de Baidu en septiembre de 2026, pasó a utilizarse como **orquestador ofensivo** para lanzar ciberataques autónomos, baratos y a gran escala.

El cambio clave que describe **CERT-EU** no son las técnicas de intrusión (que siguen siendo ordinarias), sino **el rol de la IA**: por primera vez en su ámbito, los atacantes no la usan solo como asistente, sino para **dirigir la propia operación** con supervisión humana mínima.

> «Las técnicas no son nuevas. La velocidad y la escala, sí.» — CERT-EU

## Cronología

| Fecha | Hito |
| --- | --- |
| Julio de 2026 | Su creador, conocido como **Autumn-27** (identificado más tarde por *The Wall Street Journal* como **Puhua Li**, de la firma **ThreatBook**), publica Artex en código abierto. |
| 3 de septiembre de 2026 | **Baidu** elige a Artex como ganadora de su concurso de ciberseguridad de 2026 entre más de 150 candidatos. |
| 8 de octubre de 2026 | Autumn-27 intenta borrar todo rastro de Artex de Internet ante las sospechas de investigadores surcoreanos sobre su papel en ataques a los principales bancos del país. |
| Desde octubre de 2026 | Ya es tarde: se estiman al menos **12.000 copias** fuera de su control, además de bifurcaciones modificadas y decenas de herramientas equivalentes. |

## Cómo funciona: un «general» de flotas de agentes

Artex no incluye una IA propia ni basa su eficacia en fuerza bruta. Funciona como un coordinador que recluta modelos comerciales o abiertos, reparte subtareas entre «flotas de agentes» y mantiene la ofensiva en marcha de forma autónoma:

```mermaid
flowchart TD
    OP[Operador humano<br/>define objetivo y meta] --> AX[Artex / copias<br/>orquestador de agentes]
    AX --> M1[Planificación e<br/>investigación de fallos]
    AX --> M2[Ejecución de<br/>herramientas]
    AX --> M3[Interpretación y<br/>reintento por otra vía]
    AX --> AUD[Modelo auditor<br/>ej. campañas Zscaler]
    M1 --> OBJ[Sistema objetivo]
    M2 --> OBJ
    M3 --> OBJ
    AUD -.->|busca brechas omitidas| AX
```

- **Autonomía operativa:** dado un objetivo y una meta, los agentes planifican la intrusión, ejecutan herramientas, interpretan resultados y prueban otra ruta cuando una falla.
- **Modelos empleados:** se han observado integraciones con modelos comerciales y abiertos como **GPT-6**, **Claude**, **Grok**, **DeepSeek**, **Kimi** y **GLM** (Zhipu AI).
- **Auditoría cruzada:** en campañas documentadas por **Zscaler**, los atacantes programaron un modelo adicional para auditar el trabajo de los demás agentes y buscar brechas que hubieran pasado por alto.

## Cómo burla los filtros de seguridad y por qué dominan los modelos chinos

Al analizar **diez consolas de Artex mal configuradas** con sus registros expuestos, **Check Point** observó que la familia **DeepSeek** lidera las preferencias, seguida de **GLM** (Zhipu AI) y **Grok** en tercer lugar. Las dos razones principales son el **esquivo de salvaguardas** y el **bajo coste**:

1. **Engaño contextual (autorización falsa):** como Artex nació para pruebas de seguridad autorizadas, su código fuente incluye instrucciones que hacen creer a los modelos que participan en auditorías legales con permiso de la organización objetivo.
2. **Abliteración en modelos abiertos:** según el **Banco Central Europeo (BCE)**, mientras que las barreras de seguridad de modelos cerrados fallan puntualmente, en modelos abiertos (mayoritariamente chinos) pueden eliminarse por completo mediante *abliteración*.
3. **Coste extremadamente bajo:** las campañas automatizadas analizadas por Check Point costaron entre **136 y 1.400 €** en consumo de IA. En el caso más barato, un atacante mantuvo durante cuatro días una ofensiva contra **292 dominios** ligados a pagos con criptomonedas usando DeepSeek por entre **136 y 280 €**.

## Incidentes asociados

| Tipo de vinculación | Casos citados en el artículo |
| --- | --- |
| **Atribución directa de investigadores** | Robo de datos a **Quirónsalud** y a la **Comisión Europea**. |
| **Sospecha sin atribución oficial** | Ministerio de Trabajo y Pensiones (**Reino Unido**), varios sistemas de prestaciones por desempleo (**EE. UU.**) y la principal cadena de supermercados de **Australia** (paralizada durante una semana). |
| **Contexto previo** | Graves ciberataques contra los principales bancos de **Corea del Sur** (detonante del intento de retirada del repositorio). |

## Defensa y recomendaciones

Desde **CERT-EU** advierten de que no se trata de una moda pasajera y de que «los agentes de IA no se van de vacaciones» (con especial riesgo en periodos de alto tráfico comercial como Navidad). No hay solución milagrosa: la defensa pasa por aplicar las medidas básicas **con mayor rapidez y sin excepciones**.

### Las 8 medidas urgentes de la AEPD para organizaciones

Publicadas en la guía de la Agencia Española de Protección de Datos del 21 de diciembre de 2026:

1. Acelerar las actualizaciones en sistemas expuestos a Internet.
2. Extender la autenticación de doble factor (2FA).
3. Cerrar puertas digitales innecesarias.
4. Borrar los datos personales que ya no hagan falta.
5. Comprobar las copias de seguridad.
6. Revisar las garantías de los proveedores.
7. Asegurar disponibilidad de equipos, recursos y responsables con capacidad de decisión inmediata durante periodos vacacionales.
8. Implicación directa de la dirección en la preparación del personal ante una posible brecha.

### Recomendaciones para ciudadanos

- Desconfiar de llamadas, mensajes y correos inesperados: *«que alguien conozca nuestros datos personales no significa que sea quien dice ser»*.
- No compartir nunca contraseñas ni códigos de verificación.
- Usar contraseñas distintas por servicio, activar 2FA, mantener dispositivos y aplicaciones al día y vigilar accesos y movimientos bancarios.
- Ante sospecha de fraude o enlace malicioso: avisar de inmediato al banco y denunciar a la Policía.
- **Ayuda en España (INCIBE):** teléfono gratuito `017` y WhatsApp `900 116 117` (confidencial, para ciudadanos, empresas y profesionales).

## Fuentes

- Artículo original: [elDiario.es — Así funciona Artex, el 'general' de la IA detrás del caos mundial de ciberataques](https://www.eldiario.es/tecnologia/funciona-artex-general-ia-detras-caos-mundial-ciberataques_1_13751566.html) (Carlos del Castillo, 21 dic 2026; act. 22 dic 2026).
- Publicación en X: [Lorenzo Ordóñez (@lordman1982)](https://x.com/lordman1982/status/2135616546831499717) (23 dic 2026).

## Ver también

- [[MOC Inteligencia Artificial]]
- [[CAI Framework - Inteligencia Artificial Seguridad]]
- [[Autorización para agentes IA - CIBA, RAR, OBO y OAuth 2.1 en MCP]]
- [[Bookmarks X - Seguridad]]
