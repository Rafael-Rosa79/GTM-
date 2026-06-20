# GTM-
Proyecto de Gestor de Tarifas
# GTM – Gestor de Tarifas Marítimas

> Proyecto de diseño y desarrollo de un sistema para la gestión, validación y generación de pricing marítimo (compra, transformación y venta).

---

## Descripción

GTM nace con el objetivo de construir un modelo de gestión de tarifas marítimas robusto, reutilizable y escalable.

El sistema cubre el ciclo completo del pricing marítimo: importación de tarifas de compra, validación de recargos, reconstrucción del coste real del transporte y generación de tarifas de venta a partir de reglas parametrizadas.

Aunque la primera implementación se realizará utilizando Microsoft Excel y VBA, el proyecto está diseñado siguiendo una arquitectura independiente de la tecnología, de forma que pueda evolucionar en el futuro hacia otras plataformas sin necesidad de rediseñar el modelo de datos ni las reglas de negocio.

El foco del proyecto no es desarrollar una hoja de cálculo, sino construir un sistema de información para la gestión del pricing marítimo.

---

## Objetivos

- Centralizar la parametrización del negocio.
- Evitar duplicidad de información.
- Interpretar y validar tarifas recibidas de diferentes carriers.
- Reconstruir automáticamente el coste real del transporte.
- Generar tarifas de venta a partir de reglas parametrizadas.
- Facilitar la evolución futura del sistema.

---

## No objetivos

- No sustituir herramientas corporativas de facturación.
- No actuar como sistema contable o ERP.
- No eliminar la trazabilidad externa de los sistemas corporativos.

El sistema se centra exclusivamente en la lógica de pricing y estructuración de tarifas.

---

## Principios del proyecto

- Diseño antes que implementación.
- Single Source of Truth.
- Separación entre datos, reglas y cálculos.
- Parametrización antes que programación.
- Arquitectura independiente de la tecnología.
- Escalabilidad desde el diseño.

---

## Estado del proyecto

Actualmente el proyecto se encuentra en fase de definición de arquitectura.

En esta fase se está desarrollando:

- Modelo conceptual de datos.
- Diccionario del dominio.
- Decisiones de arquitectura.
- Motor conceptual de pricing.
- Modelo de validación.

No se está desarrollando todavía la implementación en Excel/VBA.

---

## Estructura del repositorio

docs/
    Documentación funcional y técnica

design/
    Diagramas y modelos

samples/
    Tarifas de ejemplo y casos de prueba

src/
    Código fuente (implementación futura)

---

## Documentación principal

| Documento | Descripción |
|-----------|-------------|
| GTM-000 | Principios del Proyecto |
| GTM-001 | Documento Fundacional |
| GTM-002 | Decisiones de Arquitectura |
| GTM-003 | Diccionario del Dominio |
| GTM-004 | Modelo Conceptual |
| GTM-005 | Modelo Lógico |
| GTM-006 | Roadmap |

---

## Filosofía

El conocimiento del negocio debe residir en el modelo de datos y en la parametrización, no en el código.

La implementación es sustituible.

La arquitectura permanece.

---

**Estado actual:** 🚧 En diseño.
