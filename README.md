# Sistema de Venta — descargas

Aquí se publican los instaladores del **Sistema de Venta** (punto de venta para Honduras). Este repositorio solo tiene las versiones listas para instalar. El código está en [sistema-venta](https://github.com/AugustoMelara-Dev/sistema-venta).

## Instalar

1. Entre a **[la última versión](../../releases/latest)** y descargue `SistemaDeVenta-Setup-x.y.z.exe`.
2. Ábralo y siga los pasos (se puede instalar sin permisos de administrador).

Requisitos: Windows 10 u 11 con .NET Framework 4.8.1, y MariaDB 10.3+ o MySQL 5.7+ (por ejemplo, el de XAMPP).

## Actualizar

El programa busca aquí las versiones nuevas (**F1 → Buscar actualizaciones…**): baja el instalador, comprueba su suma SHA-256 (el archivo `.sha256` de cada versión) e instala sin tocar la base de datos ni la configuración.

Para comprobar a mano un instalador descargado, en PowerShell:

```powershell
Get-FileHash .\SistemaDeVenta-Setup-1.4.0.exe -Algorithm SHA256
```

El resultado debe ser igual al del archivo `.sha256` de esa versión.

## Privacidad

Qué se conecta a internet y cómo apagarlo: [privacidad.txt](privacidad.txt).

## Licencia

Código abierto con licencia MIT. Copyright (c) 2026 Augusto Melara. Vea [LICENSE](LICENSE).
