# Windows Configuration Guides

**Guías técnicas de configuración, administración y diagnóstico de sistemas Windows.**

Repositorio de documentación práctica dirigido a administradores de sistemas, desarrolladores, profesionales de soporte técnico e ingenieros de infraestructura que trabajan con Windows en entornos de desarrollo, laboratorio y producción.

Las guías se organizan por categoría técnica y buscan proporcionar procedimientos reproducibles, comandos de referencia y mecanismos de verificación mediante herramientas gráficas y de línea de comandos.

## Objetivos del repositorio

- Documentar procedimientos de configuración y administración de Windows.
- Proporcionar soluciones prácticas a problemas frecuentes.
- Facilitar el diagnóstico de almacenamiento, redes, servicios y componentes del sistema.
- Reunir comandos y buenas prácticas de administración.
- Mantener documentación técnica reutilizable, verificable y fácil de consultar.

---

## Índice

1. [Guías disponibles](#guías-disponibles)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Organización de las guías](#organización-de-las-guías)
4. [Recomendaciones de uso](#recomendaciones-de-uso)
5. [Contribuciones](#contribuciones)
6. [Alcance](#alcance)

---

## Guías disponibles

### Storage — Almacenamiento

Procedimientos relacionados con la administración de discos, volúmenes, particiones y resolución de problemas de almacenamiento.

| ID | Guía | Descripción |
|---|---|---|
| 01 | [Disco sin conexión por colisión de firmas: DiskPart, uniqueid y online](guides/storage/01-disk-signature-collision-diskpart-uniqueid.md) | Diagnóstico y resolución de conflictos de identificadores de disco mediante DiskPart, modificando el identificador del disco afectado y restableciendo su estado en línea cuando corresponda. |

### Networking — Redes

Categoría prevista para futuras guías de conectividad, configuración de interfaces, DNS y diagnóstico de redes.

### Services — Servicios

Categoría prevista para futuras guías de configuración, administración y diagnóstico de servicios de Windows.

### Troubleshooting — Diagnóstico

Categoría prevista para futuras guías de análisis de errores, registros de eventos y resolución de problemas del sistema operativo.

---

## Estructura del repositorio

La documentación se organiza jerárquicamente por área de conocimiento.

```text
windows-config-guides/
│
├── README.md
│
├── guides/
│   └── storage/
│       └── 01-disk-signature-collision-diskpart-uniqueid.md
│
└── assets/
    └── images/
```

**Directorios principales:**

- `guides/`: documentación técnica organizada por categoría.
- `guides/storage/`: procedimientos de administración y diagnóstico de almacenamiento.
- `assets/images/`: imágenes, capturas de pantalla y recursos gráficos utilizados en las guías.

Las nuevas categorías se incorporarán conforme se agreguen sus respectivas guías.

---

## Organización de las guías

Cada documento busca mantener una estructura técnica consistente para facilitar su consulta y reutilización.

### Estructura recomendada

1. **Objetivo:** propósito del procedimiento.
2. **Contexto técnico:** explicación del problema o escenario.
3. **Requisitos previos:** versiones compatibles, herramientas, permisos y dependencias.
4. **Procedimiento:** instrucciones paso a paso, mediante interfaz gráfica o línea de comandos.
5. **Verificación:** comprobación de la configuración aplicada.
6. **Prueba final:** validación funcional del resultado.
7. **Solución de problemas:** errores frecuentes y alternativas de diagnóstico.
8. **Reversión:** procedimiento para deshacer cambios, cuando sea posible.
9. **Referencias:** documentación oficial y recursos complementarios.

> **Nota:** Las secciones de verificación y prueba final se incluyen cuando resultan aplicables al procedimiento documentado.

### Convención de nombres

Los archivos utilizan nombres descriptivos en inglés, en minúsculas, separados por guiones y con numeración secuencial dentro de cada categoría.

Ejemplo:

```text
01-disk-signature-collision-diskpart-uniqueid.md
```

Esta convención facilita la navegación, el mantenimiento y la incorporación de nuevas guías.

---

## Recomendaciones de uso

Antes de ejecutar los procedimientos documentados:

- Verifica la edición, versión y compilación de Windows.
- Comprueba si los comandos requieren privilegios de administrador.
- Identifica el entorno de ejecución correspondiente: PowerShell, CMD, DiskPart o interfaz gráfica.
- Revisa el impacto de los cambios sobre servicios, aplicaciones y configuraciones existentes.
- Realiza respaldos antes de modificar discos, particiones, registro o configuraciones críticas.
- Identifica inequívocamente el disco o volumen afectado antes de ejecutar operaciones de almacenamiento.
- Prueba los cambios en un entorno de laboratorio cuando sea posible.
- Evita incorporar contraseñas, tokens, claves privadas o información sensible en ejemplos y evidencias.

> **Importante:** Algunos comandos administrativos pueden provocar pérdida de datos, interrupciones de servicios o problemas de arranque. No ejecutes comandos sin comprender su propósito y alcance. Los procedimientos pueden requerir ajustes según la versión de Windows y las políticas de seguridad del entorno.

---

## Contribuciones

Las mejoras, correcciones y nuevas guías son bienvenidas.

Para mantener la consistencia del repositorio, se recomienda:

- Respetar la organización por categoría técnica.
- Utilizar nombres de archivo descriptivos.
- Documentar los comandos, parámetros y su propósito.
- Especificar las versiones de Windows en las que se ha validado el procedimiento.
- Incorporar pasos de verificación y reversión cuando corresponda.
- Utilizar ejemplos reproducibles y evitar información sensible.
- Priorizar procedimientos claros y respaldados por documentación técnica oficial.

---

## Alcance

Este repositorio está orientado a documentación técnica práctica sobre Windows, con las siguientes áreas de crecimiento:

- Administración del sistema operativo.
- Almacenamiento, discos y sistemas de archivos.
- Redes y conectividad.
- Seguridad y administración de usuarios.
- Servicios y procesos.
- PowerShell, CMD y herramientas administrativas.
- Diagnóstico y resolución de problemas.
- Configuración de entornos de desarrollo e infraestructura.

La documentación crecerá progresivamente conforme se incorporen nuevos procedimientos y escenarios técnicos.

---

**Windows Configuration Guides** — Documentación técnica práctica, verificable y reutilizable.
