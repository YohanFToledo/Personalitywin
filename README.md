# 🪟 Personalizador Win 10 + 11

Personaliza Windows 10 y Windows 11 desde una sola ventana, **sin software de terceros**: la app solo toca el registro oficial de Windows.

## 📥 Descargar

**[⬇️ Descargar PersonalizadorWin.exe — v1.0.0](https://github.com/YohanFToledo/Personalitywin/releases/download/v1.0.0/PersonalizadorWin.exe)**

Otras descargas: [página de la Release v1.0.0](https://github.com/YohanFToledo/Personalitywin/releases/tag/v1.0.0) · [todas las Releases](https://github.com/YohanFToledo/Personalitywin/releases)

## ✨ Qué hace

La aplicación tiene dos pestañas, una por sistema:

### 🪟 Windows 10
- Modo claro / oscuro (aplicaciones y sistema: barra e Inicio)
- Efectos de transparencia
- Color de acento personalizado (con selector de color)
- Mostrar el color en Inicio y en la barra de tareas
- Cambiar el fondo de pantalla

### 🚀 Windows 11
Todo lo anterior, más:
- Alinear los iconos de la barra de tareas (centro o izquierda)
- Mostrar u ocultar Widgets, Chat (Teams), Vista de tareas y Búsqueda
- Efecto Mica / transparencia
- Color de acento también en las barras de título y bordes de ventana
- Mostrar archivos usados recientemente en el menú Inicio

Botones comunes: **Aplicar pestaña actual** y **Restablecer**.

## 📋 Requisitos

### Ejecutable (.exe)
- Windows 10 o Windows 11 (64 bits)
- No requiere instalación ni permisos de administrador (solo modifica claves `HKCU` del registro)

### Ejecutar desde el código
- Windows 10 / 11
- Python 3.11 (solo biblioteca estándar: `tkinter`, `winreg`, `ctypes`)

## ▶️ Uso

### Con el ejecutable
1. Descarga `PersonalizadorWin.exe` desde el enlace de arriba.
2. Ejecútalo con doble clic (sin instalar nada).
3. Elige la pestaña de tu sistema (Windows 10 u 11).
4. Ajusta tema, color, barra y fondo a tu gusto.
5. Pulsa **Aplicar pestaña actual**.

> 💡 Si la barra de tareas no cambia al instante, cierra sesión y vuelve a entrar. En Windows 11 la app reinicia automáticamente el Explorador para aplicar la alineación al momento.

### Desde Python

```powershell
git clone https://github.com/YohanFToledo/Personalitywin.git
cd Personalitywin
python personalizador_win.py
```

### Compilar tu propio .exe

```powershell
pip install "pyinstaller==6.*"
pyinstaller --onefile --windowed --name "PersonalizadorWin" personalizador_win.py
```

El ejecutable quedará en la carpeta `dist\`.

## 🔄 Compilación automática (GitHub Actions)

El workflow [`.github/workflows/build-exe.yml`](.github/workflows/build-exe.yml) compila el `.exe` en un runner de Windows:

- Al modificar `personalizador_win.py` → sube el artefacto `PersonalizadorWin` a la ejecución.
- Al subir una etiqueta `v*` (p. ej. `v1.0.0`) → además publica `PersonalizadorWin.exe` como asset en la Release correspondiente.
- También se puede lanzar manualmente desde la pestaña **Actions**.

## 🗂️ Estructura

```
Personalitywin/
├── personalizador_win.py        # Aplicación (Python + Tkinter)
├── README.md                    # Este documento
└── .github/workflows/
    └── build-exe.yml            # Compilación automática del .exe
```

## 📝 Notas

- Sin software de terceros: todo se hace mediante el registro oficial de Windows.
- Si lo ejecutas fuera de Windows, entra en "modo vista previa" (no aplica cambios).
- Proyecto personal sin licencia definida; úsalo bajo tu responsabilidad.
