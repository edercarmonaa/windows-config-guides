---
title: "Windows: recuperación de discos sin conexión por colisión de firmas con DiskPart"
date: "2026-12-10"
category: "Infraestructura"
summary: "Diagnóstico y resolución controlada de colisiones de identificadores GPT y MBR en Windows, preservando las particiones y verificando el acceso a los archivos."
tags:
  - Windows
  - PowerShell
  - DiskPart
  - Almacenamiento
  - GPT
  - MBR
  - Diagnóstico
draft: false
canonical_url: null
---

## 1. Introducción

Windows identifica los discos mediante metadatos persistentes. Si dos dispositivos presentan identificadores coincidentes, el sistema puede mantener uno sin conexión para evitar ambigüedades. Esto ocurre especialmente después de clonar un disco sector por sector. Trasladar un disco interno a una carcasa USB no genera por sí mismo una firma duplicada, pero puede hacer visible una colisión preexistente cuando se conecta junto al original.

Esta guía describe un procedimiento de diagnóstico y recuperación para discos de datos básicos en Windows 10 y 11. La operación consiste en confirmar la causa, identificar inequívocamente el dispositivo, cambiar su identificador si procede, ponerlo en línea y comprobar el acceso a sus archivos.

> El procedimiento no pretende borrar ni formatear particiones. Sin embargo, modificar el identificador escribe metadatos del disco y no constituye una garantía de conservación de datos ni de recuperación. Es imprescindible disponer de un respaldo verificado antes de intervenir.

---

## 2. Alcance y público objetivo

Dirigido a administradores de sistemas, desarrolladores y personal de soporte técnico con conocimientos básicos de Windows y PowerShell.

Incluye discos básicos GPT y MBR conectados mediante USB o SATA, inspección de estado, DiskPart, asignación de letras, comprobación de archivos y diagnóstico de errores. No incluye reparación de tablas dañadas, recuperación forense, reconstrucción de RAID, Storage Spaces, discos dinámicos, almacenamiento compartido de clúster ni reparación de arranque. Para estos casos se requiere un procedimiento específico.

Un disco que deba seguir siendo arrancable, una copia maestra o un medio de evidencia no debe recibir este tratamiento sin un plan especializado. Cambiar el identificador puede afectar referencias de arranque, aplicaciones, respaldos y puntos de montaje.

---

## 3. Fundamentos técnicos

### 3.1. Disco, partición, volumen y letra

| Concepto | Responsabilidad |
|---|---|
| Disco | Dispositivo físico o virtual que expone bloques de almacenamiento. |
| Tabla de particiones | Describe la distribución de las regiones del disco. |
| Partición | Región delimitada dentro del dispositivo. |
| Volumen | Unidad lógica que puede contener un sistema de archivos. |
| Letra | Punto de acceso asignado por Windows, como `E:`. |

Cambiar una letra no cambia el identificador del disco. Poner un disco en línea tampoco garantiza que sus volúmenes sean legibles: pueden existir cifrado, formatos incompatibles, daños o restricciones adicionales.

### 3.2. GPT frente a MBR

| Característica | MBR | GPT |
|---|---|---|
| Identificador del disco | Firma de 32 bits (4 bytes) | GUID de 128 bits |
| Formato de entrada en DiskPart | 8 caracteres hexadecimales | GUID de 36 caracteres con guiones |
| Ejemplo ficticio | `A1B2C3D4` | `E2A32F1F-F8C2-4D42-A3DE-D15DEEF72E2A` |
| Metadatos | Registro MBR | Cabeceras y tablas GPT |

GPT también mantiene identificadores para las particiones. `uniqueid disk` opera sobre el identificador del disco, no constituye un regenerador general de todos los identificadores de particiones o sistemas de archivos. Una clonación puede conservar otros identificadores duplicados que requieren análisis independiente.

La presencia de una partición EFI es una pista, pero no reemplaza la consulta explícita del estilo de partición.

### 3.3. Estado sin conexión

Windows puede dejar un disco offline por colisión, política de almacenamiento, intervención administrativa, errores o determinadas configuraciones de almacenamiento compartido. La clase de almacenamiento MSFT_Disk expone un motivo de desconexión; el valor 4 corresponde a colisión. El estado offline por sí solo no demuestra esa causa.

### 3.4. Alcance de uniqueid

Según Microsoft Learn, `uniqueid disk` permite consultar o establecer la firma MBR o el GUID GPT del disco seleccionado. No es un comando de formateo ni de recuperación del sistema de archivos. Su ejecución correcta no demuestra que el contenido de todos los archivos permanezca íntegro: esa comprobación requiere pruebas adicionales.

---

## 4. Arquitectura y flujo de decisión

```mermaid
flowchart TD
    A[Disco conectado] --> B[Inventario de solo lectura]
    B --> C{Colision confirmada}
    C -->|No| D[Diagnosticar otra causa]
    C -->|Si| E{Disco de datos y respaldo verificado}
    E -->|No| F[Detener y escalar]
    E -->|Si| G[Registrar identificador original]
    G --> H{Estilo de particion}
    H -->|GPT| I[Generar GUID nuevo]
    H -->|MBR| J[Generar firma hexadecimal]
    I --> K[Modificar ID del disco seleccionado]
    J --> K
    K --> L[Comprobar ID y poner en linea]
    L --> M[Verificar particiones y volumen]
    M --> N[Asignar letra si procede]
    N --> O[Validar archivos y reconexion]
```

La capa de almacenamiento presenta los dispositivos; PowerShell permite consultar sus propiedades, DiskPart modifica el estado o identificador del objeto seleccionado y Administración de discos facilita el montaje de los volúmenes de datos. El operador es responsable de verificar la identidad del objeto antes de toda escritura.

---

## 5. Requisitos técnicos

| Componente | Versión o condición | Propósito | Requerido |
|---|---|---|---|
| Windows | 10/11 | Plataforma de diagnóstico | Sí |
| CMD o PowerShell | Consola elevada | Ejecutar DiskPart | Sí |
| Windows PowerShell | 5.1 o entorno compatible con Storage | Inventario estructurado | Recomendado |
| DiskPart | Incluido en Windows | Consultar y modificar ID | Sí |
| Administración de discos | `diskmgmt.msc` | Verificar y asignar letra | Recomendado |
| Respaldo independiente | Legible y verificado | Recuperación ante incidentes | Sí |
| Clave de recuperación BitLocker | Si existe cifrado | Desbloqueo autorizado | Según caso |

El soporte de cada controlador y adaptador USB puede variar. La guía no requiere instalar herramientas adicionales.

---

## 6. M00 — Preparación y seguridad

### Objetivo

Evitar modificaciones accidentales del disco del sistema o del disco original.

### Procedimiento

1. Cierra las aplicaciones que estén utilizando las unidades involucradas.
2. Si el disco es accesible en otra computadora, realiza un respaldo en un dispositivo diferente y comprueba que los archivos copiados se abren.
3. Si hay errores de lectura, desconexiones repetidas o ruidos anormales, detén la intervención. Prioriza una imagen de recuperación realizada por personal capacitado.
4. Si existen varios dispositivos similares, desconecta de manera segura los externos que no intervienen en el diagnóstico. No desconectes el disco del sistema.
5. Abre Windows Terminal, CMD o PowerShell mediante **Ejecutar como administrador**.
6. Registra modelo, capacidad, conexión, número de disco, estilo de partición y estado. Verifica al menos dos características independientes, no solo el tamaño.

### Operaciones que deben evitarse

| Operación | Riesgo |
|---|---|
| `clean` / `clean all` | Eliminación de información de particiones o sobrescritura de bloques. |
| `format` | Creación de un nuevo sistema de archivos. |
| Eliminar volumen o partición | Pérdida de estructura de acceso a datos. |
| Inicializar disco | Escritura de metadatos de particionado; no es el tratamiento de una colisión. |
| Convertir GPT/MBR | Cambio de estructura ajeno a este procedimiento. |
| `chkdsk /f` o `/r` sin diagnóstico | Modificación del sistema de archivos y carga adicional sobre medios dañados. |

### Criterio de aceptación

Respaldo disponible, medio estable y disco de datos identificado. Si alguno de estos requisitos no se cumple, no continúes con cambios de metadatos.

---

## 7. M01 — Diagnóstico mediante PowerShell

### Objetivo

Confirmar el estado offline y el estilo de particionado sin realizar cambios.

### Inventario general

```powershell
Get-Disk | Select-Object Number, FriendlyName, BusType, PartitionStyle,
    IsOffline, OfflineReason, IsReadOnly, IsBoot, IsSystem, HealthStatus,
    @{Name='SizeGiB'; Expression={[math]::Round($_.Size / 1GB, 2)}} |
    Format-Table -AutoSize
```

`Get-Disk` consulta los objetos de almacenamiento visibles al sistema. La propiedad calculada convierte bytes a GiB; el literal `1GB` de PowerShell utiliza una potencia de 1024. `Format-Table` solo cambia la presentación en consola.

| Propiedad | Interpretación |
|---|---|
| `Number` | Número actual del disco; puede cambiar al reconectar. |
| `PartitionStyle` | GPT, MBR o RAW. |
| `IsOffline` | Indica si está fuera de línea. |
| `OfflineReason` | Motivo reportado por el proveedor; puede no estar disponible. |
| `IsReadOnly` | Restricción lógica de escritura. |
| `IsBoot`, `IsSystem` | Indicadores que ayudan a excluir discos del sistema. |
| `HealthStatus` | Estado reportado; no sustituye un análisis físico. |

### Inspección detallada

El número 2 es exclusivamente un ejemplo. Sustitúyelo por el número observado en tu equipo.

```powershell
Get-Disk -Number 2 | Format-List Number,FriendlyName,SerialNumber,BusType,
    Size,PartitionStyle,Guid,Signature,UniqueId,IsOffline,OfflineReason,
    IsReadOnly,IsBoot,IsSystem,HealthStatus,OperationalStatus
```

`Guid` y `Signature` son propiedades relacionadas con el identificador de particionado. `UniqueId` puede corresponder a un identificador presentado por el proveedor de almacenamiento; no debe suponerse que equivale al resultado de `uniqueid disk`. El número de serie puede no estar disponible o resultar alterado por el adaptador USB.

También puedes abrir Administración de discos:

```powershell
diskmgmt.msc
```

Revisa el mensaje de estado del disco. Si indica una colisión de firmas, guarda la evidencia de manera privada. Una causa distinta, un estilo RAW o un estado no inicializado quedan fuera del procedimiento de cambio de ID.

### Resultado esperado y aceptación

Confirmar el disco, su estilo GPT o MBR, el motivo de desconexión y que no es un dispositivo de arranque o sistema. Si `Get-Disk` no lo muestra, no adivines el número; revisa las conexiones y el proveedor.

---

## 8. M02 — Inspección interactiva con DiskPart

### Objetivo

Establecer el foco correcto y registrar el identificador antes de modificarlo.

Desde la consola elevada, ejecuta:

```powershell
diskpart
```

En el indicador `DISKPART>` ejecuta los siguientes comandos **uno por uno**, leyendo cada resultado:

```text
list disk
```

La columna GPT muestra un asterisco para discos GPT. Confirma el estilo con PowerShell; la ausencia de asterisco no demuestra por sí sola que un disco no inicializado sea MBR.

```text
select disk 2
detail disk
attributes disk
uniqueid disk
list partition
```

| Comando | Función |
|---|---|
| `list disk` | Enumera discos y estado. |
| `select disk 2` | Establece el foco en el disco de ejemplo. |
| `detail disk` | Presenta detalles y volúmenes asociados. |
| `attributes disk` | Consulta atributos, incluido el estado de solo lectura. |
| `uniqueid disk` | Consulta la firma o GUID del disco seleccionado. |
| `list partition` | Enumera particiones del disco seleccionado. |

Guarda el ID original en una bitácora privada junto al inventario. Si necesitas comparar con el original, selecciónalo únicamente para consultar su ID; vuelve a seleccionar y comprobar el disco objetivo antes de modificar nada. No confíes en un foco anterior.

### Criterios de aceptación

- La identidad física coincide con el inventario.
- La colisión está confirmada y se conoce cuál disco debe conservar su identidad.
- El ID original queda registrado.
- No hay errores de lectura ni indicios de almacenamiento compartido.

---

## 9. M03 — Generación de un identificador nuevo

### Objetivo

Crear un valor adecuado al estilo de partición, sin reutilizar los ejemplos de esta guía.

Abre una segunda ventana de PowerShell. Estos comandos generan valores en memoria; no modifican discos.

### GPT

```powershell
[guid]::NewGuid().ToString('D')
```

El formato `D` produce cinco grupos separados por guiones. Comprueba que el resultado no coincide con los identificadores inventariados.

### MBR

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try {
    $bytes = New-Object byte[] 4
    do {
        $rng.GetBytes($bytes)
        $signature = [BitConverter]::ToString($bytes).Replace('-', '')
    } while ($signature -eq '00000000')
    $signature
} finally {
    $rng.Dispose()
}
```

El script genera cuatro bytes y los representa mediante ocho caracteres hexadecimales. Evita el valor cero. Debido al espacio de identificadores de 32 bits, la unicidad no está garantizada: compara con las firmas existentes y genera otro valor en caso de coincidencia.

### Criterio de aceptación

ID nuevo con formato correcto, diferente del original y sin coincidencias conocidas. Registra el valor de manera privada.

---

## 10. M04 — Modificar el ID y poner el disco en línea

### Objetivo

Resolver la colisión confirmada sin ejecutar operaciones de eliminación o formateo.

### Validación previa obligatoria

Antes de escribir, vuelve a ejecutar `list disk`, `select disk` con el número vigente, `detail disk` y `uniqueid disk`. Si el dispositivo cambió de número, se desconectó o no coincide con el inventario, detente.

### Ruta A: GPT

Ejemplo de sintaxis en DiskPart. Sustituye el valor por el GUID generado en M03:

```text
uniqueid disk id=E2A32F1F-F8C2-4D42-A3DE-D15DEEF72E2A
```

La sintaxis de ejemplo oficial de Microsoft utiliza el GUID sin llaves. No escribas los símbolos de marcador de posición ni utilices el mismo ejemplo en múltiples discos.

### Ruta B: MBR

Ejemplo de sintaxis; sustituye la firma por el valor generado en M03:

```text
uniqueid disk id=A1B2C3D4
```

Ejecuta exclusivamente la ruta correspondiente. Comprueba la respuesta de DiskPart antes de continuar.

### Verificación intermedia y puesta en línea

```text
uniqueid disk
```

Confirma que muestra el ID nuevo. Si la operación anterior falló, no ejecutes el siguiente comando.

```text
online disk
```

`online disk` solicita que el disco seleccionado vuelva a estar disponible al sistema. No repara su sistema de archivos.

```text
list disk
detail disk
list partition
exit
```

### Resultado esperado

El disco muestra el identificador nuevo y estado En línea; las particiones esperadas siguen presentes. Estas son condiciones de aceptación previstas, no resultados observados en un equipo real.

### Riesgos y recuperación

La modificación afecta metadatos de identidad. Un clon puede conservar referencias de arranque o identificadores de partición duplicados. Si aparecen errores, no repitas modificaciones a ciegas; documenta el estado y consulta la sección de reversión.

---

## 11. M05 — Asignación de letra a un volumen de datos

### Objetivo

Habilitar el acceso desde el Explorador si el volumen de datos todavía no tiene letra.

### Opción gráfica (recomendada)

1. Abre `diskmgmt.msc`.
2. Usa **Acción → Volver a examinar discos** si la vista no se actualizó.
3. Confirma el número del disco, su estado En línea y sus particiones.
4. Identifica el volumen de datos por tipo, tamaño, sistema de archivos y etiqueta cuando exista. No selecciones simplemente la partición más grande sin comprobar su función.
5. Si no tiene letra, haz clic derecho en el volumen y elige **Cambiar letra y rutas de acceso de unidad → Agregar**.
6. Selecciona una letra libre, por ejemplo `E:`.

No asignes letras a particiones EFI, MSR, OEM o de recuperación. Si el volumen ya tiene letra y funciona, no es necesario cambiarla. Las aplicaciones pueden depender de letras existentes.

### Opción DiskPart

```text
list volume
select volume 5
detail volume
```

El volumen 5 es ilustrativo. `list volume` incluye volúmenes de todo el sistema, no solo los del disco seleccionado. Comprueba con `detail volume` que pertenece al disco objetivo y que es el volumen de datos correcto. Solo entonces, si la letra está libre:

```text
assign letter=E
exit
```

### Comprobación en PowerShell

```powershell
Get-Partition -DiskNumber 2 | Format-Table PartitionNumber,DriveLetter,Type,Size
Get-Volume -DriveLetter E | Format-List DriveLetter,FileSystem,HealthStatus,Size,SizeRemaining
```

Sustituye número y letra por los observados. Si el sistema solicita formatear el volumen, cancela y diagnostica antes de escribir datos.

---

## 12. M06 — Verificación de archivos y persistencia

### Objetivo

Demostrar que la operación ha restablecido el acceso al volumen y que se conserva el contenido comprobado.

```powershell
Get-Disk -Number 2 | Select-Object Number,PartitionStyle,IsOffline,IsReadOnly
Get-ChildItem -LiteralPath 'E:\' -Force | Select-Object -First 20 Name,Length,Mode
```

La enumeración comprueba que Windows puede consultar el directorio. No demuestra la integridad completa ni implica que todos los archivos sean accesibles. No publiques nombres reales de archivos.

### Comprobación de integridad

Si se dispone de una copia previa, compara hashes de archivos representativos:

```powershell
$before = Get-FileHash -LiteralPath 'D:\backup\sample.bin' -Algorithm SHA256
$after = Get-FileHash -LiteralPath 'E:\sample.bin' -Algorithm SHA256
$before.Hash -eq $after.Hash
```

Las rutas son ficticias. El resultado esperado es `True` si ambos archivos contienen exactamente los mismos bytes. Una verificación de muestras no equivale a una comprobación exhaustiva; para datos críticos utiliza un manifiesto completo de archivos y hashes del respaldo.

### Reconexión

1. Cierra los archivos y aplicaciones que utilizan el volumen.
2. Si el dispositivo es USB extraíble, expúlsalo mediante Quitar hardware con seguridad. Si Windows no permite expulsarlo, cierra los procesos que lo utilizan o realiza un apagado controlado.
3. Reconecta el dispositivo.
4. Consulta nuevamente el número de disco y el estado, sin asumir que el número anterior se conserva.
5. Comprueba que los archivos siguen accesibles y registra la letra observada. Una letra puede variar por disponibilidad o políticas de Windows.

Para SATA interno no extraíble, no desconectes físicamente el dispositivo en caliente salvo que el hardware y el procedimiento lo permitan.

---

## 13. Diagnóstico y resolución de problemas

| Síntoma | Causa posible | Diagnóstico | Acción | Verificación |
|---|---|---|---|---|
| Sigue offline | ID duplicado o motivo distinto | `uniqueid disk`, `detail disk`, `Get-Disk` | Revisar la causa y el foco; no repetir a ciegas | ID y estado coherentes |
| Acceso denegado | Consola no elevada o política | Revisar permisos | Usar cuenta autorizada | Consulta correcta |
| Solo lectura | Atributo, bloqueo físico o fallo | `attributes disk` | Investigar primero; quitar atributo solo si procede | Estado de escritura esperado |
| No aparece letra | Volumen sin montar o tipo reservado | Administración de discos | Asignar letra solo a datos | Volumen accesible |
| Solicitud de formato | RAW, formato incompatible o daño | Identificar sistema de archivos | Cancelar; recuperación especializada | Datos accesibles sin formato |
| BitLocker bloqueado | Cifrado activo | `manage-bde -status E:` | Desbloqueo autorizado con clave | Acceso al volumen |
| Error de E/S | Adaptador, cable o medio defectuoso | Registros y diagnóstico físico | Detener escrituras y proteger respaldo | Medio estable |
| No aparece el disco | Conexión o controlador | Administrador de dispositivos | Revisar conexión sin inicializar | Disco reconocido |

### Solo lectura: tratamiento condicionado

En DiskPart, después de volver a comprobar el disco seleccionado:

```text
attributes disk
```

Si la restricción es un atributo lógico activado por error, existe autorización y no hay indicios de fallo, puede retirarse:

```text
attributes disk clear readonly
attributes disk
```

Este comando cambia el atributo; no soluciona protección física, daños ni políticas de seguridad. No debe usarse para eliminar restricciones deliberadas o forenses. Si el disco continúa protegido, detente. Solo vuelve a M04 si la causa y el estado lo permiten.

### BitLocker

```powershell
manage-bde -status E:
```

Si se requiere recuperación, utiliza la interfaz autorizada de desbloqueo de Windows y la clave correspondiente. No pegues claves en scripts, documentación o registros. No desactives el cifrado para solucionar una colisión. Sin una clave válida, este procedimiento no permite acceder al contenido cifrado.

### Registros de Windows

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddHours(-2)} |
    Where-Object { $_.ProviderName -match 'disk|partmgr|volmgr|ntfs|stor' } |
    Select-Object -First 30 TimeCreated,ProviderName,Id,LevelDisplayName,Message
```

Es una búsqueda orientativa de eventos recientes relacionados con almacenamiento. No demuestra por sí misma una causa raíz. Los mensajes pueden revelar nombres de equipos, rutas o identificadores: revisa y anonimiza antes de publicar.

---

## 14. Automatización segura: inventario de solo lectura

Se automatiza únicamente la recopilación de datos. El cambio de ID y la puesta en línea permanecen interactivos para evitar modificaciones accidentales por números de disco cambiantes. El siguiente script no llama a DiskPart ni cambia atributos, particiones o volúmenes.

### Archivo `Get-DiskCollisionInventory.ps1`

```powershell
#Requires -Version 5.1
[CmdletBinding()]
param(
    [ValidateRange(0, 2147483647)]
    [int]$DiskNumber,
    [switch]$IncludeIdentifiers
)

$ErrorActionPreference = 'Stop'
try {
    if (-not (Get-Command Get-Disk -ErrorAction SilentlyContinue)) {
        throw 'El cmdlet Get-Disk no esta disponible.'
    }
    if ($PSBoundParameters.ContainsKey('DiskNumber')) {
        $disks = @(Get-Disk -Number $DiskNumber)
    } else {
        $disks = @(Get-Disk)
    }
    if ($disks.Count -eq 0) {
        throw 'No se encontraron discos.'
    }
    $result = foreach ($disk in $disks) {
        $row = [ordered]@{
            Number = $disk.Number
            SizeGiB = [math]::Round($disk.Size / 1GB, 2)
            BusType = [string]$disk.BusType
            PartitionStyle = [string]$disk.PartitionStyle
            IsOffline = $disk.IsOffline
            OfflineReason = [string]$disk.OfflineReason
            IsReadOnly = $disk.IsReadOnly
            IsBoot = $disk.IsBoot
            IsSystem = $disk.IsSystem
            HealthStatus = [string]$disk.HealthStatus
        }
        if ($IncludeIdentifiers) {
            $row['FriendlyName'] = $disk.FriendlyName
            $row['SerialNumber'] = $disk.SerialNumber
            $row['Guid'] = $disk.Guid
            $row['Signature'] = $disk.Signature
            $row['ProviderUniqueId'] = $disk.UniqueId
        }
        [pscustomobject]$row
    }
    $result
    exit 0
} catch {
    Write-Error -Message ('Inventario fallido: ' + $_.Exception.Message) -ErrorAction Continue
    exit 1
}
```

Ejecuta desde una consola autorizada, en una sesión nueva:

```powershell
powershell.exe -NoProfile -File .\Get-DiskCollisionInventory.ps1
powershell.exe -NoProfile -File .\Get-DiskCollisionInventory.ps1 -DiskNumber 2 -IncludeIdentifiers
```

| Parámetro | Función |
|---|---|
| `DiskNumber` | Limita el inventario al número indicado. |
| `IncludeIdentifiers` | Incluye detalles privados para diagnóstico local. |

Sin parámetros se consultan todos los discos y se omiten modelo y principales identificadores. La salida todavía puede revelar topología y capacidad: revisa antes de compartir. Los códigos de salida son 0 para consulta satisfactoria y 1 para errores controlados; errores de invocación pueden producir otros mensajes. No cambies la política de ejecución global para ejecutar este script: utiliza los mecanismos autorizados de firma y ejecución de tu organización.

El script no se ha ejecutado en Windows. Su validación funcional permanece pendiente.

---

## 15. Estrategia de pruebas

Usa discos de laboratorio desechables o imágenes virtuales independientes; nunca provoques una colisión deliberadamente en producción. Prepara un conjunto de archivos de prueba y un manifiesto de hashes antes de la clonación. Mantén una copia desconectada.

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | Inventario de disco GPT offline | Estilo y motivo identificados | Pendiente |
| T02 | Inventario de disco MBR offline | Firma y causa identificadas | Pendiente |
| T03 | Disco offline por otra causa | No se modifica ID | Pendiente |
| T04 | Generar GUID y firma | Formatos correctos y valores distintos | Pendiente |
| T05 | Cambio de ID GPT en laboratorio | ID nuevo, particiones presentes | Pendiente |
| T06 | Cambio de firma MBR en laboratorio | ID nuevo, particiones presentes | Pendiente |
| T07 | Puesta en línea y asignación de letra | Volumen de datos accesible | Pendiente |
| T08 | Comparar hashes con respaldo | Coincidencia de archivos comprobados | Pendiente |
| T09 | Reconexión USB | Acceso persistente | Pendiente |
| T10 | Script con número inexistente | Error controlado | Pendiente |
| T11 | Script sin identificadores | Omisión de campos privados previstos | Pendiente |
| T12 | Disco protegido o cifrado | No se eluden controles | Pendiente |

No se cuenta con evidencia de ejecución real. Los resultados anteriores son criterios de aceptación, no un informe de pruebas realizadas.

---

## 16. Respaldo, intervención y reversión

### Preparación de evidencias

Estructura propuesta para una bitácora privada (no se crea automáticamente):

```text
incident-disk-collision/
├── inventory-before.txt
├── original-id.txt
├── inventory-after.txt
├── validation.txt
└── backup-manifest.sha256
```

Registra fecha, operador autorizado, motivo de colisión, datos de identificación, ID anterior y nuevo, particiones y resultado de cada paso. Conserva el respaldo en otro medio.

### Intervención

Ejecuta los módulos M00 a M06 en orden, con una revisión entre las operaciones de escritura. En entornos empresariales, usa una ventana de mantenimiento y autorización de cambio; evita intervenir discos compartidos.

### Reversión

Restaurar el ID original no restaura archivos ni revierte todas las referencias de montaje que Windows pudo crear. Además, si el original permanece conectado, se puede reproducir la colisión.

Si existe una necesidad documentada de restaurar el ID anterior, cierra aplicaciones, protege los datos, aísla de forma segura el disco que tenga ese mismo ID y vuelve a identificar el objetivo. En una consola DiskPart elevada, verifica el foco y deja el disco de datos objetivo offline mediante `offline disk` si está en línea y la operación es segura. Comprueba el estado antes de restaurar con `uniqueid disk id=` seguido del valor original registrado y correspondiente al estilo GPT o MBR. Verifica con `uniqueid disk`. Solo ponlo en línea si no existe otra colisión y es compatible con el plan de recuperación.

No realices esta reversión sobre discos de arranque, dispositivos compartidos o medios dañados. Si falla la operación o los datos no están accesibles, detente y utiliza el respaldo o recuperación especializada. No es una reversión transaccional.

---

## 17. Operación y mantenimiento

- Mantener inventarios de discos y copias de seguridad comprobadas.
- Definir procedimientos de clonación que contemplen identidad de disco y particiones.
- Separar medios de arranque, respaldos y discos de datos.
- Revisar periódicamente eventos de almacenamiento y estado de dispositivos.
- Documentar puntos de montaje utilizados por aplicaciones y servicios.
- Validar controladores y adaptadores en un entorno de pruebas antes de cambios productivos.
- Evitar desactivar políticas globales de almacenamiento, automontaje o seguridad como solución general.

---

## 18. Seguridad y anonimización

Los números de disco, letras, GUID, firmas y rutas de esta guía son ilustrativos. Ninguno representa evidencia del dispositivo del usuario. En publicaciones técnicas, sustituye los identificadores reales por valores ficticios y elimina números de serie, nombres de equipos, archivos personales, claves BitLocker y datos de organizaciones. Conserva los valores originales exclusivamente en la bitácora privada de intervención.

---

## 19. Referencia rápida

| Actividad | Comando | Tipo |
|---|---|---|
| Inventario | `Get-Disk` | Lectura |
| Administración gráfica | `diskmgmt.msc` | Interfaz administrativa |
| Abrir DiskPart | `diskpart` | Consola administrativa |
| Enumerar | `list disk` | Lectura |
| Seleccionar | `select disk 2` | Cambia foco |
| Inspeccionar | `detail disk` | Lectura |
| Consultar ID | `uniqueid disk` | Lectura |
| Cambiar GUID GPT | `uniqueid disk id=E2A32F1F-F8C2-4D42-A3DE-D15DEEF72E2A` | Escritura de metadatos |
| Cambiar firma MBR | `uniqueid disk id=A1B2C3D4` | Escritura de metadatos |
| Consultar atributos | `attributes disk` | Lectura |
| Retirar solo lectura | `attributes disk clear readonly` | Cambio condicionado |
| Poner en línea | `online disk` | Cambio de estado |
| Enumerar particiones | `list partition` | Lectura |
| Enumerar volúmenes | `list volume` | Lectura |
| Asignar letra | `assign letter=E` | Cambio de montaje |
| Salir | `exit` | Cierre de sesión DiskPart |

Los valores de ejemplo deben sustituirse y verificarse antes de cualquier cambio. Los comandos DiskPart se ejecutan en su propio indicador, no como una línea combinada en PowerShell.

---

## 20. Checklist operativo

- [ ] Respaldo independiente verificado.
- [ ] Consola administrativa autorizada.
- [ ] Disco objetivo identificado por varias características.
- [ ] Confirmado que no es disco de arranque o sistema.
- [ ] Colisión confirmada y otras causas descartadas.
- [ ] Estilo GPT o MBR confirmado.
- [ ] Identificador original registrado.
- [ ] Identificador nuevo generado y comprobado.
- [ ] Foco de DiskPart verificado inmediatamente antes del cambio.
- [ ] Cambio de ID confirmado.
- [ ] Disco en línea.
- [ ] Particiones esperadas presentes.
- [ ] Volumen de datos con letra si corresponde.
- [ ] Archivos accesibles y hashes comprobados cuando sea posible.
- [ ] Reconexión verificada cuando corresponda.
- [ ] Evidencias y limitaciones registradas.

---

## 21. Conclusiones

Una colisión de firmas es un problema de identidad de almacenamiento, no necesariamente un daño del sistema de archivos. La respuesta adecuada comienza con un inventario de solo lectura y una confirmación de la causa. `uniqueid disk` permite modificar el identificador correspondiente al estilo GPT o MBR; `online disk` recupera la disponibilidad cuando las condiciones del sistema lo permiten. La asignación de una letra es un paso independiente y opcional.

El éxito debe medirse por la identificación correcta del dispositivo, la disponibilidad de sus particiones, la comprobación de los archivos y la persistencia del acceso. El método no es universal ni garantiza recuperación sin pérdida; los discos dañados, cifrados o arrancables requieren consideraciones específicas. Automatizar únicamente el diagnóstico reduce el riesgo operacional.

---

## 22. Referencias técnicas

Fuentes oficiales consultadas para contrastar la sintaxis y los fundamentos:

- [Microsoft Learn — DiskPart](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/diskpart)
- [Microsoft Learn — uniqueid](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/uniqueid)
- [Microsoft Learn — Get-Disk](https://learn.microsoft.com/es-es/powershell/module/storage/get-disk?view=windowsserver2025-ps)
- [Microsoft Learn — Windows and GPT FAQ](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-and-gpt-faq)
- [Microsoft Learn — MSFT_Disk, motivo de desconexión](https://learn.microsoft.com/da-dk/windows-hardware/drivers/storage/msft-disk)
- [Microsoft Learn — attributes disk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/attributes-disk)
- [Microsoft Learn — assign](https://learn.microsoft.com/windows-server/administration/windows-commands/assign)
- [Microsoft Learn — Change a Drive Letter](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/change-a-drive-letter)

Estado editorial: preparado para publicación como guía de referencia. Validación experimental en Windows: pendiente. Los ejemplos no representan resultados observados.
