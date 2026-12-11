---
title: "Inventario de infraestructura Windows con PowerShell y CIM"
date: "2026-12-10"
category: "Infraestructura"
summary: "Diagnóstico reproducible de Windows, CPU, memoria, almacenamiento y virtualización para planificar laboratorios empresariales."
tags:
  - Windows
  - PowerShell
  - CIM
  - WildFly
  - Virtualización
draft: false
canonical_url: null
---

## Introducción

Antes de instalar Java, WildFly o un hipervisor es necesario establecer una línea base de los recursos disponibles. Este laboratorio de WildFly Enterprise Mastery identifica las características del Host 02 Windows sin instalar software ni cambiar configuraciones. La información permite seleccionar arquitecturas compatibles, dimensionar máquinas virtuales y detectar restricciones antes del despliegue.

El identificador Host 02 se conserva del procedimiento de origen; no implica que este equipo sea el mismo Host 02 Linux de otras guías. Es una etiqueta lógica del laboratorio.

---

## Alcance

Dirigido a desarrolladores, administradores e ingenieros con conocimientos básicos de terminal y nivel intermedio de infraestructura. Se enfoca en Windows cliente o servidor con Windows PowerShell 5.1 y proveedores CIM disponibles. PowerShell 7 puede utilizarse si los módulos y proveedores requeridos funcionan en la instalación concreta. No configura Hyper-V, BIOS/UEFI, discos, red, Java ni WildFly. No certifica rendimiento, compatibilidad de hipervisores ni salud integral de hardware.

Los comandos se ejecutan inicialmente con una cuenta estándar. Los permisos de proveedores WMI y Storage pueden variar por políticas y versión; una consulta denegada se documenta, no se elude. El inventario describe el entorno visible para Windows, que puede ser físico o virtual.

---

## Fundamentos técnicos

CIM (Common Information Model) proporciona un modelo de clases, propiedades e instancias para representar recursos administrables. WMI (Windows Management Instrumentation) implementa servicios y proveedores de administración en Windows. `Get-CimInstance` consulta instancias y devuelve objetos, no simplemente texto. Las clases Win32 habituales pertenecen al espacio `root/cimv2`; el módulo Storage utiliza sus propios proveedores.

Una clase define propiedades; una instancia representa un recurso concreto. Por ejemplo, `Win32_Processor` puede devolver varias instancias cuando existen varios procesadores visibles. PowerShell transmite objetos a través de `|`; `Select-Object` proyecta propiedades y puede calcular nuevas columnas. `Format-Table` y `Format-List` producen instrucciones de presentación: deben quedar al final de la cadena y no antes de exportar datos.

| Plataforma | Herramientas típicas | Modelo |
|---|---|---|
| macOS | sysctl, sw_vers, df | Consultas del kernel y utilidades |
| Linux | lscpu, free, lsblk | procfs, sysfs y utilidades |
| Windows | Get-CimInstance, Get-PhysicalDisk | Objetos CIM y proveedores |

---

## Arquitectura de la solución

```mermaid
flowchart TD
    A[Windows PowerShell] --> B[Cmdlets CIM]
    A --> C[Modulo Storage]
    B --> D[Proveedores WMI locales]
    C --> E[Proveedores de almacenamiento]
    D --> F[Objetos de inventario]
    E --> F
    F --> G[Seleccion y calculo de propiedades]
    G --> H[Presentacion en consola]
    G --> I[Exportacion JSON opcional]
```

La consulta ocurre localmente con los permisos del usuario. La salida de consola y la exportación son caminos independientes: los objetos originales deben conservarse antes de formatear. No se requiere conexión remota.

---

## Requisitos técnicos

| Componente | Versión o condición | Propósito | Requerido |
|---|---|---|---|
| Windows | Edición con proveedores compatibles; verificar compilación | Sistema objetivo | Sí |
| Windows PowerShell | 5.1 como referencia | Shell y objetos | Sí |
| CimCmdlets | Disponible en la sesión | Consultas de clases | Sí |
| Storage | Compatible con el sistema | Inventario físico | Para esa sección |
| Cuenta local o corporativa | Permisos de lectura autorizados | Ejecutar consultas | Sí |
| PowerShell 7 | Compatibilidad por verificar | Alternativa | No |

---

## M00 — Preparación del entorno

### Objetivo

Confirmar que la sesión dispone de los componentes requeridos sin realizar instalaciones.

### Procedimiento

Abre Windows PowerShell desde Inicio, sin elegir Ejecutar como administrador. Ejecuta:

```powershell
$PSVersionTable
Get-Command Get-CimInstance, Get-PhysicalDisk, hostname.exe -ErrorAction SilentlyContinue
Get-CimClass -Namespace root/cimv2 -ClassName Win32_OperatingSystem
```

`$PSVersionTable` describe el motor activo; `Get-Command` permite descubrir los comandos existentes y `Get-CimClass` verifica el esquema accesible. La ausencia de Get-PhysicalDisk no invalida las demás consultas. No cambies la política de ejecución ni el servicio WMI para completar este paso.

### Resultado esperado y aceptación

La versión del shell aparece y la clase de sistema operativo se consulta sin errores. Registra las herramientas ausentes como limitaciones. No se modifican archivos ni se necesita reversión.

---

## M01 — Sistema operativo, identidad y modelo

### Procedimiento

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
hostname
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, SystemType
```

| Propiedad | Interpretación |
|---|---|
| Caption | Nombre comercial y edición reportados |
| Version | Versión numérica del sistema |
| BuildNumber | Compilación; útil para contrastar requisitos |
| OSArchitecture | Arquitectura del sistema operativo |
| Manufacturer, Model | Identificación reportada por firmware o hipervisor |
| SystemType | Tipo de sistema reportado; no sustituye todas las comprobaciones de arquitectura |

`hostname` devuelve el nombre del equipo; debe anonimizarse al publicar. Un modelo genérico o virtual no demuestra por sí solo el tipo de hipervisor. Una versión de Windows tampoco determina la arquitectura de cada proceso.

### Verificación

```powershell
[Environment]::Is64BitOperatingSystem
[Environment]::Is64BitProcess
```

Estas propiedades distinguen un sistema de 64 bits de un proceso de 64 bits, pero no distinguen por sí solas x64 de ARM64. Revisa la arquitectura del JDK y la compatibilidad de las imágenes de máquinas virtuales antes de instalarlas.

### Criterios de aceptación

Edición, compilación y arquitectura identificadas o marcadas como desconocidas; hostname preservado solo en inventarios autorizados. No se cambia el nombre del equipo.

---

## M02 — Procesador y topología

### Procedimiento

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed |
    Format-List
```

`Name` identifica el procesador; `NumberOfCores` y `NumberOfLogicalProcessors` representan núcleos e hilos visibles de cada instancia. `MaxClockSpeed` se expresa en MHz y no representa una medición sostenida de carga. En una máquina virtual la topología puede ser sintética. En equipos híbridos los núcleos pueden tener capacidades distintas.

```powershell
Get-CimInstance Win32_Processor | Measure-Object NumberOfLogicalProcessors -Sum
```

La suma permite obtener el total de procesadores lógicos reportados por las instancias. No equivale al número óptimo de máquinas virtuales ni de hilos de una JVM. Contrasta con Administrador de tareas, Rendimiento, CPU.

### Criterios de aceptación

Se registran todas las instancias visibles y se distingue capacidad nominal de rendimiento observado. Si faltan propiedades, no se sustituyen por cero sin indicarlo.

---

## M03 — Memoria física y capacidad disponible

### Procedimiento

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object @{Name='RAM_GiB'; Expression={
        [math]::Round($_.TotalPhysicalMemory / 1GB, 2)
    }}
```

`@{}` crea una propiedad calculada; `$_` representa el objeto actual de la canalización. `Round` redondea para presentación. El literal `1GB` en PowerShell equivale a 2^30 bytes; por tanto, el resultado es GiB, no GB decimales. El bloque original utiliza etiquetas GB, conservadas únicamente por fidelidad histórica.

| Unidad | Bytes |
|---|---:|
| GB | 1 000 000 000 |
| GiB | 1 073 741 824 |

La memoria reportada por ComputerSystem puede diferir de la suma de módulos por reservas de firmware y hardware. En invitados refleja la memoria presentada a Windows, no toda la del host.

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object @{Name='Visible_GiB'; Expression={
        [math]::Round($_.TotalVisibleMemorySize / 1MB, 2)
    }}, @{Name='Free_GiB'; Expression={
        [math]::Round($_.FreePhysicalMemory / 1MB, 2)
    }}
```

Las propiedades de memoria de esta clase están expresadas en kilobytes según Microsoft; la conversión binaria anterior divide por 2^20 para expresar GiB. La memoria libre es una instantánea, no una medición completa de presión de memoria ni un presupuesto garantizado para la JVM.

### Criterios de aceptación

Unidades inequívocas, memoria total y libre diferenciadas y datos contrastados con Administrador de tareas cuando esté disponible. Para producción, dimensionar heap y memoria nativa mediante pruebas de carga.

---

## M04 — Almacenamiento físico

### Procedimiento

```powershell
Get-PhysicalDisk |
    Select-Object FriendlyName, MediaType, BusType, HealthStatus,
        @{Name='Size_GiB'; Expression={[math]::Round($_.Size / 1GB, 2)}} |
    Format-Table -AutoSize
```

| Propiedad | Interpretación |
|---|---|
| FriendlyName | Etiqueta o modelo presentado por el proveedor |
| MediaType | SSD, HDD u otro valor, posiblemente Unspecified |
| BusType | Bus visible: SATA, NVMe, virtual u otros |
| HealthStatus | Estado resumido del proveedor, no diagnóstico exhaustivo |
| Size_GiB | Capacidad binaria del dispositivo presentado |

Storage Spaces, RAID, controladoras y virtualización pueden ocultar dispositivos individuales. `Healthy` no descarta fallos futuros y no sustituye telemetría SMART ni respaldo. No se deben sumar discos físicos y virtuales para estimar espacio utilizable.

### Verificación y alternativa

```powershell
Get-CimInstance Win32_DiskDrive |
    Select-Object Model, InterfaceType, Size
```

Esta consulta puede ayudar si el módulo Storage no existe, aunque no es equivalente y no proporciona las mismas garantías ni el mismo estado de salud. Si el proveedor rechaza el acceso, registra el error y solicita autorización solo si el inventario es imprescindible.

### Criterios de aceptación

Dispositivos visibles identificados con capacidad y estado cuando estén disponibles. Sin inicializar discos, crear particiones ni modificar Storage Spaces.

---

## M05 — Unidades lógicas y espacio disponible

### Procedimiento

```powershell
Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' |
    Select-Object DeviceID, FileSystem,
        @{Name='Total_GiB'; Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name='Free_GiB'; Expression={[math]::Round($_.FreeSpace / 1GB, 2)}},
        @{Name='FreePercent'; Expression={
            if ($_.Size -gt 0 -and $null -ne $_.FreeSpace) {
                [math]::Round(100 * $_.FreeSpace / $_.Size, 2)
            }
        }} | Format-Table -AutoSize
```

`-Filter` aplica una expresión WQL al proveedor; `DriveType=3` selecciona discos lógicos locales fijos. No es un inventario completo de particiones, volúmenes sin letra, unidades de red o discos extraíbles. `DeviceID` suele ser una letra de unidad. `FileSystem` permite distinguir NTFS, ReFS u otros sistemas reportados. Los valores nulos requieren revisión; las conversiones directas del bloque original pueden aparentar cero cuando falta un dato.

```mermaid
flowchart TD
    A[Dispositivo de almacenamiento] --> B[Particion o capa virtual]
    B --> C[Volumen]
    C --> D[Sistema de archivos]
    D --> E[Unidad o punto de montaje]
```

El diagrama es conceptual: en RAID, Storage Spaces y discos virtuales las relaciones pueden ser múltiples. Para ampliar la inspección, si están disponibles, `Get-Disk`, `Get-Partition` y `Get-Volume` permiten estudiar capas diferentes sin modificarlas.

### Criterios de aceptación

Identificar la unidad prevista para JDK, WildFly, registros y máquinas virtuales, con espacio libre suficiente según el diseño concreto. No asumir una capacidad fija mínima universal.

---

## M06 — Virtualización y presencia de hipervisor

### Procedimiento

```powershell
Get-CimInstance Win32_Processor |
    Select-Object VirtualizationFirmwareEnabled, VMMonitorModeExtensions,
        SecondLevelAddressTranslationExtensions | Format-List
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
```

| Indicador | Significado | Limitación |
|---|---|---|
| VirtualizationFirmwareEnabled | Virtualización de hardware habilitada según el proveedor | Puede no estar expuesta al invitado |
| VMMonitorModeExtensions | Extensiones de modo monitor visibles | No prueba disponibilidad para cualquier producto |
| SecondLevelAddressTranslationExtensions | Traducción de direcciones de segundo nivel, como EPT/NPT | No determina rendimiento ni capacidad total |
| HypervisorPresent | Se reporta presencia de un hipervisor | No identifica el producto ni demuestra virtualización anidada |

Hyper-V, seguridad basada en virtualización (VBS) y otras configuraciones pueden activar un hipervisor incluso en un equipo físico. Con un hipervisor activo, indicadores de CPU y requisitos de `systeminfo` pueden presentarse de forma diferente. Un resultado False o nulo no establece por sí solo que el hardware sea incompatible.

```powershell
systeminfo.exe
```

Revisa la sección de requisitos de Hyper-V o el aviso de hipervisor detectado. El resultado completo incluye identificadores del equipo y detalles de configuración, por lo que no debe publicarse sin revisión. Confirma también edición de Windows, requisitos del fabricante y compatibilidad del hipervisor elegido. La prueba funcional de crear y arrancar un invitado queda fuera del alcance.

### Criterios de aceptación

Distinguir soporte de CPU, habilitación por firmware, presencia de hipervisor y disponibilidad efectiva. No desactivar VBS, integridad de memoria, Hyper-V o controles de seguridad como solución genérica. No cambiar UEFI ni reiniciar el equipo.

---

## M07 — Ejecución consolidada del inventario

### Bloque original

El siguiente código conserva las consultas y nombres de campos proporcionados. Las etiquetas GB corresponden realmente a GiB; se recomienda la versión automatizada posterior para nuevos registros.

```powershell
Write-Host "=== WILDFLY ENTERPRISE MASTERY ==="
Write-Host "=== HOST 02 - INFRASTRUCTURE INVENTORY ==="
Write-Host "`n=== SISTEMA OPERATIVO ==="
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
Write-Host "`n=== HOSTNAME ==="
hostname
Write-Host "`n=== MODELO DEL EQUIPO ==="
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, SystemType
Write-Host "`n=== PROCESADOR ==="
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores,
        NumberOfLogicalProcessors, MaxClockSpeed | Format-List
Write-Host "`n=== MEMORIA RAM ==="
Get-CimInstance Win32_ComputerSystem |
    Select-Object @{Name='RAM_GB'; Expression={
        [math]::Round($_.TotalPhysicalMemory / 1GB, 2)
    }}
Write-Host "`n=== ALMACENAMIENTO FISICO ==="
Get-PhysicalDisk |
    Select-Object FriendlyName, MediaType, BusType, HealthStatus,
        @{Name='Size_GB'; Expression={[math]::Round($_.Size / 1GB, 2)}} |
    Format-Table -AutoSize
Write-Host "`n=== ESPACIO DISPONIBLE ==="
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID, FileSystem,
        @{Name='Total_GB'; Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name='Free_GB'; Expression={[math]::Round($_.FreeSpace / 1GB, 2)}} |
    Format-Table -AutoSize
Write-Host "`n=== VIRTUALIZACION ==="
Get-CimInstance Win32_Processor |
    Select-Object VirtualizationFirmwareEnabled, VMMonitorModeExtensions,
        SecondLevelAddressTranslationExtensions | Format-List
Write-Host "`n=== HIPERVISOR ==="
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
Write-Host "`n=== FIN DEL DIAGNOSTICO ==="
```

Pega el bloque completo en la consola. Las consultas son de lectura. `Write-Host` presenta rótulos y `` `n `` introduce un salto de línea. El fin del diagnóstico no garantiza que todas las consultas hayan sido exitosas: revisa los mensajes de error intermedios. Para aislar problemas ejecuta la sección correspondiente de forma individual.

---

## M08 — Automatización y exportación estructurada

### Objetivo y requisitos

Crear un script local de PowerShell 5.1 que conserve objetos, distinga valores nulos y errores, y permita guardar JSON sin sobrescribir archivos. No instala dependencias, no requiere acceso remoto y omite el hostname real salvo solicitud expresa. El modelo y otras propiedades pueden seguir siendo identificadores indirectos: revisar antes de publicar.

Guarda el siguiente código como `Get-InfrastructureInventory.ps1`. Para Windows PowerShell 5.1, guarda scripts con caracteres no ASCII en UTF-8 con BOM; el código de abajo es ASCII.

```powershell
[CmdletBinding()]
param(
    [string]$OutputPath,
    [switch]$IncludeHostname
)

$ErrorActionPreference = 'Stop'
$issues = New-Object 'System.Collections.Generic.List[string]'

function ConvertTo-GiB {
    param($Bytes)
    if ($null -ne $Bytes) { [math]::Round($Bytes / 1GB, 2) }
}

function Read-Section {
    param([string]$Name, [scriptblock]$Query)
    try {
        $items = @(& $Query)
        if ($items.Count -eq 0) {
            $issues.Add($Name)
            return [pscustomobject]@{ Status='Empty'; Data=@() }
        }
        return [pscustomobject]@{ Status='OK'; Data=$items }
    } catch {
        $issues.Add($Name)
        # Avoid emitting machine-specific error messages in exported reports.
        return [pscustomobject]@{
            Status='Error'; Data=@(); ErrorType=$_.Exception.GetType().Name
        }
    }
}

$report = [ordered]@{
    SchemaVersion = 1
    HostLabel = 'HOST-02'
    CollectedUtc = [DateTime]::UtcNow.ToString('o')
    Hostname = $(if ($IncludeHostname) { $env:COMPUTERNAME } else { 'REDACTED' })
}
$report.OS = Read-Section 'OS' {
    Get-CimInstance Win32_OperatingSystem |
        Select-Object Caption, Version, BuildNumber, OSArchitecture
}
$report.System = Read-Section 'System' {
    Get-CimInstance Win32_ComputerSystem |
        Select-Object Manufacturer, Model, SystemType, HypervisorPresent,
            @{Name='RAM_GiB'; Expression={ConvertTo-GiB $_.TotalPhysicalMemory}}
}
$report.CPU = Read-Section 'CPU' {
    Get-CimInstance Win32_Processor |
        Select-Object Name, NumberOfCores, NumberOfLogicalProcessors,
            MaxClockSpeed, VirtualizationFirmwareEnabled,
            VMMonitorModeExtensions, SecondLevelAddressTranslationExtensions
}
$report.PhysicalDisks = Read-Section 'PhysicalDisks' {
    Get-PhysicalDisk | Select-Object FriendlyName,
        @{Name='MediaType'; Expression={[string]$_.MediaType}},
        @{Name='BusType'; Expression={[string]$_.BusType}},
        @{Name='HealthStatus'; Expression={[string]$_.HealthStatus}},
        @{Name='Size_GiB'; Expression={ConvertTo-GiB $_.Size}}
}
$report.LogicalDisks = Read-Section 'LogicalDisks' {
    Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' |
        Select-Object DeviceID, FileSystem,
            @{Name='Total_GiB'; Expression={ConvertTo-GiB $_.Size}},
            @{Name='Free_GiB'; Expression={ConvertTo-GiB $_.FreeSpace}}
}
$report.Issues = @($issues.ToArray())
$report.Status = if ($issues.Count -eq 0) { 'Complete' } else { 'Partial' }
$json = [pscustomobject]$report | ConvertTo-Json -Depth 8

if ($OutputPath) {
    try {
        $fullPath = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($OutputPath)
        if (Test-Path -LiteralPath $fullPath) { throw 'Output already exists' }
        $encoding = New-Object System.Text.UTF8Encoding($false)
        $stream = [System.IO.File]::Open($fullPath, [System.IO.FileMode]::CreateNew,
            [System.IO.FileAccess]::Write, [System.IO.FileShare]::None)
        try {
            $bytes = $encoding.GetBytes($json)
            $stream.Write($bytes, 0, $bytes.Length)
        } finally { $stream.Dispose() }
    } catch {
        Write-Error 'Could not write inventory; check path and permissions.' -ErrorAction Continue
        exit 2
    }
} else {
    Write-Output $json
}
if ($issues.Count -gt 0) { exit 1 }
exit 0
```

### Ejecución

```powershell
# Run in a child process so exit codes do not close the current shell.
powershell.exe -NoProfile -File .\Get-InfrastructureInventory.ps1
powershell.exe -NoProfile -File .\Get-InfrastructureInventory.ps1 -OutputPath .\inventory-host02.json
$LASTEXITCODE
Get-Content -LiteralPath .\inventory-host02.json -Raw -Encoding UTF8 | ConvertFrom-Json
```

La ruta de salida debe apuntar a un directorio existente y autorizado. Utiliza un nombre nuevo para cada ejecución. El script no cambia políticas de ejecución; si la política institucional lo bloquea, sigue el proceso de firma o aprobación correspondiente. No ejecutarlo mediante dot-sourcing, porque `exit` puede terminar la sesión que lo invoca.

| Código | Interpretación |
|---|---|
| 0 | Todas las secciones devolvieron objetos; no certifica cada propiedad |
| 1 | Inventario parcial por secciones vacías o fallidas |
| 2 | Fallo de escritura de la salida solicitada |

`CreateNew` evita sobrescribir archivos incluso si otra ejecución crea la ruta simultáneamente. Una interrupción durante la escritura puede dejar un archivo incompleto; valida JSON y elimina únicamente ese archivo si procede y está autorizado. No se realiza escritura atómica ni firma del informe. El script no se ha ejecutado en Windows.

### Verificación y aceptación

El JSON debe convertirse nuevamente a objetos, contener cinco secciones con estado individual y no mostrar hostname real por defecto. Probar también un archivo existente y un proveedor ausente. La ausencia de propiedades individuales no se considera una sección fallida automáticamente; inspeccionar valores nulos antes de aceptar el inventario.

---

## Diagnóstico y resolución de problemas

| Síntoma | Causa posible | Diagnóstico | Acción segura | Verificación |
|---|---|---|---|---|
| Get-CimInstance no reconocido | Motor o módulo ausente | Get-Command | Usar shell compatible autorizado | Clase OS consultable |
| Access denied | ACL o política | Repetir consulta individual | Solicitar permiso específico | Consulta autorizada |
| Invalid class | Proveedor o esquema no disponible | Get-CimClass | Revisar compatibilidad y proveedor | Clase visible |
| Get-PhysicalDisk ausente | Módulo Storage no disponible | Get-Module -ListAvailable Storage | Usar alternativa DiskDrive y registrar límite | Datos parciales identificados |
| MediaType Unspecified | Controladora no informa tipo | Revisar proveedor y documentación | Registrar desconocido | Sin inferir SSD/HDD |
| RAM aparentemente menor | Reservas o unidades distintas | Contrastar memoria visible y módulos | Registrar unidades y reservas | Comparación coherente |
| HypervisorPresent True | Hipervisor activo o entorno virtual | systeminfo y documentación | Validar producto sin desactivar seguridad | Compatibilidad revisada |
| JSON ilegible | Escritura incompleta o encoding | ConvertFrom-Json | Generar archivo nuevo | JSON válido |
| Script bloqueado | Política de ejecución | Get-ExecutionPolicy -List | Seguir política autorizada | Ejecución aprobada |

No se atribuye una causa raíz sin evidencias. Las consultas de WMI pueden tardar si un proveedor tiene problemas; interrumpir con Ctrl+C si es necesario y diagnosticar de forma independiente.

---

## Estrategia de pruebas y evidencias

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | Ejecutar bloque con usuario estándar | Consultas autorizadas sin elevación | Pendiente |
| T02 | Comparar compilación con winver | Coincidencia | Pendiente |
| T03 | Contrastar CPU y RAM con Administrador de tareas | Datos coherentes según ámbito | Pendiente |
| T04 | Contrastar discos y espacio libre | Diferencias justificadas | Pendiente |
| T05 | Revisar virtualización con systeminfo | Interpretación documentada | Pendiente |
| T06 | Ejecutar script y parsear JSON | Objeto válido y código 0 o 1 justificado | Pendiente |
| T07 | Intentar exportar a archivo existente | Código 2, archivo intacto | Pendiente |
| T08 | Simular sección vacía o fallida en entorno de pruebas | Estado Partial y código 1 | Pendiente |
| T09 | Revisar privacidad del JSON | Hostname omitido por defecto | Pendiente |

No hay resultados observados del Host 02. Todas las expectativas son criterios de prueba, no evidencias de ejecución. Registrar fecha, versión del shell, sección, resultado y error anonimizado cuando se realicen las pruebas.

---

## Operación, mantenimiento y dimensionamiento

El inventario constituye una línea base; repetir tras actualizar firmware, sistema operativo, memoria, almacenamiento o hipervisor. Registrar fechas y comparar unidades coherentes. Mantener inventarios privados separados de ejemplos públicos.

| Recurso | Decisión posterior para WildFly |
|---|---|
| Arquitectura | Seleccionar JDK, binarios e imágenes compatibles |
| CPU | Dimensionar vCPU según carga y concurrencia medidas |
| RAM | Reservar memoria del host, invitados, heap y memoria nativa |
| Disco | Considerar imágenes, snapshots, logs, temporales y crecimiento |
| Hipervisor | Verificar requisitos y coexistencia con controles de seguridad |

No asignar toda la RAM ni todos los procesadores lógicos a las máquinas virtuales. Una consulta de inventario no reemplaza pruebas de carga ni evaluación de I/O. Para proyectos con DEV, TEST, QA y PROD, mantener inventarios independientes y validar cambios en ambientes no productivos. Este procedimiento no despliega componentes ni exige respaldo de configuración; el único archivo creado opcionalmente es el informe JSON. Su reversión consiste en eliminar el informe autorizado, no alterar el sistema.

### Estructura de archivos propuesta

```text
inventory/
  Get-InfrastructureInventory.ps1
  inventory-host02.json
  README.md
```

El script contiene el procedimiento; el JSON es evidencia privada; el README documenta uso y limitaciones. No se crean estos archivos adicionales automáticamente desde la guía.

---

## Seguridad y anonimización

No incluir nombres reales de equipos, usuarios, dominios, números de serie, IP, credenciales ni datos internos en publicaciones. Usar `HOST-02` como ejemplo ficticio. Revisar también modelos de equipo, etiquetas de disco, fecha de captura y salidas de systeminfo antes de compartir. No solicitar propiedades completas de clases cuando solo se requieren campos concretos. Almacenar evidencias en directorios con permisos apropiados y no subir informes crudos a Git.

Las operaciones son de lectura, excepto la exportación explícita del script. No modificar servicios WMI, políticas, discos o firmware para completar un inventario. Evitar sesiones elevadas salvo necesidad comprobada y autorización.

---

## Referencia rápida de comandos

| Actividad | Comando | Propósito |
|---|---|---|
| Versión PowerShell | `$PSVersionTable` | Identificar motor |
| Sistema operativo | `Get-CimInstance Win32_OperatingSystem` | Edición y compilación |
| Hostname | `hostname` | Identidad local |
| Sistema | `Get-CimInstance Win32_ComputerSystem` | Modelo, RAM e hipervisor |
| CPU | `Get-CimInstance Win32_Processor` | Topología y extensiones |
| Discos | `Get-PhysicalDisk` | Dispositivos visibles |
| Unidades | `Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3'` | Capacidad lógica |
| Hipervisor | `systeminfo.exe` | Contraste de requisitos |
| JSON | `ConvertFrom-Json` | Validar estructura |

---

## Checklist operativo

- [ ] Shell y proveedores verificados.
- [ ] Sistema operativo, compilación y arquitectura identificados.
- [ ] CPU y topología documentadas.
- [ ] Memoria registrada con unidades correctas.
- [ ] Discos y unidades lógicas diferenciados.
- [ ] Espacio disponible evaluado.
- [ ] Virtualización interpretada sin inferencias injustificadas.
- [ ] Errores y propiedades desconocidas registrados.
- [ ] JSON validado si se utiliza la automatización.
- [ ] Información sensible anonimizada antes de publicar.
- [ ] Compatibilidad de Java, WildFly e hipervisor evaluada posteriormente.

---

## Conclusiones

PowerShell y CIM permiten construir un inventario estructurado y repetible sin modificar la configuración de Windows. La distinción entre objetos y formato de consola facilita la automatización; el uso correcto de GiB evita inconsistencias de capacidad. Las propiedades de virtualización sirven como señales iniciales, no como certificación de que un hipervisor puede ejecutar invitados. La validación en el Host 02 y las pruebas de capacidad permanecen pendientes.

---

## Referencias técnicas

Documentación oficial de Microsoft consultada para contrastar los conceptos y propiedades:

- [Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance?view=powershell-5.1)
- [Recopilación de información de equipos](https://learn.microsoft.com/en-us/powershell/scripting/samples/collecting-information-about-computers)
- [Win32_OperatingSystem](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-operatingsystem)
- [Win32_ComputerSystem](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-computersystem)
- [Win32_Processor](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor)
- [Win32_LogicalDisk](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-logicaldisk)
- [Get-PhysicalDisk](https://learn.microsoft.com/en-us/powershell/module/storage/get-physicaldisk)
- [Literales numéricos de PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_numeric_literals?view=powershell-5.1)
