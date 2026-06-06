# ⚡ HexDraft Setup & Launcher

¡Bienvenido al instalador oficial de **HexDraft**! Esta aplicación es un asistente y compañero táctico en tiempo real para League of Legends que se integra con la API del cliente de juego (LCU) y sincroniza builds y estadísticas de matchups de forma automatizada.

Este repositorio público está dedicado exclusivamente a la distribución y mantenimiento del instalador y de las guías de inicio rápido.

---

## 🚀 Descarga e Instalación

Para instalar HexDraft en tu sistema, sigue estos sencillos pasos:

1. **Descarga la última versión:**
   Dirígete a la sección de [Releases (Lanzamientos)](../../releases) en este repositorio y descarga el instalador ejecutable más reciente: `HexDraft_Setup.exe`.

2. **Ejecuta el instalador:**
   Haz doble clic sobre el archivo descargado. 
   > ⚠️ **Nota sobre Windows Defender / SmartScreen:** Dado que el instalador es nuevo y no cuenta con una firma digital de pago (código firmado), es probable que Windows SmartScreen muestre una advertencia. Puedes continuar haciendo clic en **"Más información"** y luego en **"Ejecutar de todas formas"**. El código de este instalador y la aplicación es 100% seguro.

3. **Configuración de inicio:**
   Durante la instalación, puedes activar la casilla para iniciar HexDraft automáticamente al encender tu PC, así como crear un acceso directo en tu escritorio.

---

## 🛠️ Requisitos del Sistema

* **Sistema Operativo:** Windows 10 o Windows 11 (64-bit).
* **Dependencias:** League of Legends instalado.
* **Privilegios:** Ejecución normal (no requiere permisos de Administrador para su uso diario).

---

## ⚙️ ¿Cómo funciona HexDraft?

HexDraft opera en segundo plano y se conecta de forma dinámica con el cliente oficial de League of Legends a través del **League Client Update (LCU)**. Sus funciones clave incluyen:

* **Conexión en Tiempo Real:** Detecta automáticamente cuándo abres League of Legends, identifica el puerto y la clave de seguridad (lockfile) para sincronizarse.
* **Lectura de Fase de Selección (Draft):** Durante la selección de campeones, lee en tiempo real quiénes están siendo baneados y elegidos.
* **Auto-Runas y Hechizos:** Configura las runas recomendadas y hechizos de invocador de forma automática al presionar un botón.
* **Directivas e Importación:** Genera e importa bloques de objetos recomendados (item sets) directamente en tu inventario dentro del juego.

---

## 🔍 Solución de Problemas (Troubleshooting)

### 1. El instalador da un error indicando que los archivos están bloqueados
Si intentas actualizar la aplicación y obtienes un error de instalación porque los archivos `HexDraft.exe` o `node.exe` están en uso:
* El instalador moderno detendrá automáticamente los procesos anteriores al ejecutarse.
* Si el problema persiste, ejecuta el script `Detener HexDraft.bat` ubicado en el menú de inicio o dentro del directorio de instalación (`C:\Program Files (x86)\HexDraft\Detener-HexDraft.bat`). Esto forzará el cierre de los procesos en segundo plano.

### 2. HexDraft no detecta mi cliente de League of Legends (LCU Offline)
* Asegúrate de que el juego esté abierto y hayas iniciado sesión.
* Asegúrate de que no tienes un firewall bloqueando la comunicación local (puertos del cliente de LoL). HexDraft se comunica únicamente de forma local en tu máquina (`localhost`), no comparte tus credenciales en internet.

### 3. Error al ejecutar scrapings masivos de datos
* Si al actualizar los metadatos o matchups la sincronización falla con errores de bloqueo del navegador, asegúrate de que no haya instancias de Puppeteer colgadas de ejecuciones anteriores. Reiniciar HexDraft limpiará estas instancias de forma segura.

---

## 💻 Notas para el Desarrollador (Cómo publicar una versión)

Para ti (el administrador del proyecto), el flujo de actualización de este instalador es:

1. **Compilar en el repositorio de desarrollo:**
   Ejecuta el script de compilación automatizado en tu repositorio privado:
   ```powershell
   python launcher/compilar-hexdraft.py
   ```
   Esto generará el paquete compilado en `release/HexDraft/` y ejecutará la herramienta de Inno Setup para compilar el instalador final en `dist-installer/HexDraft_Setup.exe`.

2. **Publicar en este repositorio:**
   * Entra a la página de este repositorio público en GitHub.
   * Haz clic en **Releases** -> **Draft a new release**.
   * Escribe la versión correspondiente (ej. `v1.0.0`) y adjunta el archivo `HexDraft_Setup.exe` generado.
   * ¡Publica el release para que todos los usuarios puedan descargarlo desde este repositorio!
