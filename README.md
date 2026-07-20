<p align="center">
  <img src="https://raw.githubusercontent.com/JqSilva/HexDraft/master/public/app-icon.png" alt="HexDraft Logo" width="128" />
</p>

<h1 align="center">HexDraft Launcher & Instalador</h1>

<p align="center">
  <b>Distribución Oficial e Instalador para Windows de HexDraft</b>
</p>

<p align="center">
  Este repositorio está dedicado a la distribución pública, actualización y guías de instalación de HexDraft: el asistente táctico en tiempo real para League of Legends.
</p>

---

## Descarga e Instalación

Para instalar HexDraft en tu equipo:

1. **Descargar Instalador**:
   Accede a la sección de Releases de este repositorio y descarga la versión más reciente: `HexDraft-Setup-X.X.X.exe` (o la versión Administrador `HexDraft-Setup-Admin-X.X.X.exe`).

2. **Ejecutar Instalador**:
   Haz doble clic sobre el ejecutable descargado y sigue las instrucciones en pantalla.

3. **Nota sobre Windows SmartScreen**:
   Al tratarse de un ejecutable no firmado digitalmente por un certificado comercial de pago, Windows SmartScreen podría mostrar una advertencia. Haz clic en **Más información** y luego en **Ejecutar de todas formas**.

---

## Requisitos del Sistema

- **Sistema Operativo**: Windows 10 / Windows 11 (64-bit).
- **Dependencias**: Cliente oficial de League of Legends.
- **Privilegios**: Usuario estándar (o Administrador según la versión del instalador elegida).

---

## Funcionalidades Principales

- **Conexión Automática con LCU**: Se vincula con el cliente de League de forma local sin requerir credenciales ni configuraciones manuales.
- **Análisis de Selección de Campeón (Draft)**: Procesa picks, bans y sinergias en tiempo real durante la fase de selección.
- **Configuración Táctica en Cliente**: Aplicación automática de runas, hechizos e importación de bloques de ítems directo al juego.
- **Gestión de Actualizaciones**: Alertas integradas para notificar la disponibilidad de nuevas versiones del ejecutable.

---

## Solución de Problemas

### Archivos bloqueados durante la actualización
Si la actualización indica que los procesos `HexDraft.exe` o `node.exe` están ocupados:
- Cierra la aplicación desde el icono de la bandeja del sistema o ejecuta la utilidad `Detener-HexDraft.bat` ubicada en el directorio de instalación (`C:\Program Files (x86)\HexDraft\Detener-HexDraft.bat`).

### El cliente de League of Legends no es detectado
- Comprueba que el cliente de juego esté abierto antes o durante el uso de HexDraft.
- HexDraft opera estrictamente mediante la API local HTTPS del cliente de juego (`127.0.0.1`).

---

## Licencia y Soporte

HexDraft es un software complementario independiente desarrollado bajo las normativas de uso de API locales del cliente de League of Legends. Todos los derechos reservados.
