# Preppy

**Proyectos de Python en segundos**

Un script Bash que automatiza la configuración de proyectos web en Python, encargándose de las tareas tediosas para que puedas concentrarte en lo importante: escribir código.

---

## Características

- ✅ Detección automática de Python (`python` o `python3`)
- ✅ Creación de entorno virtual con activación automática
- ✅ Scaffolding de proyecto con estructura de directorios
- ✅ Selección de patrones de diseño arquitectónico
- ✅ Inicialización de repositorio Git con `.gitignore` optimizado
- ✅ Interfaz interactiva en español

---

## Requisitos Previos

- **Bash** (4.0 o superior)
- **Python** (3.6 o superior)
- **Git** (opcional, para inicializar repositorio)

---

## Instalación

```bash
git clone https://github.com/tu-usuario/preppy.git
cd preppy
chmod +x preppy
```

---

## Uso

```bash
# Ejecutar preppy (debe ser con source, no ./preppy)
source ./preppy

# Con nombre de proyecto personalizado
source ./preppy mi-proyecto
```

### Ejemplo de Sesión

```
$ source ./preppy

Bienvenido a preppy!
¿Qué nombre tiene tu proyecto? [py-project]: mi-app

Seleccione un patrón de diseño:
0) Ninguno
1) MRSC (Modelo-Repositorio-Servicio-Controlador)
Opción: 1

¿Inicializar repositorio Git? (Y/N): Y

✅ Proyecto creado exitosamente!
✅ Entorno virtual activado
```

---

## Patrones de Diseño

Preppy incluye un sistema extensible de patrones arquitectónicos:

| Patrón | Descripción |
|--------|-------------|
| **Ninguno** | Estructura básica sin patrón específico |
| **MRSC** | Modelo-Repositorio-Servicio-Controlador |

### Estructura MRSC

```
mi-proyecto/
├── README.md
└── src/
    ├── main.py
    ├── models/
    ├── repositories/
    ├── services/
    ├── controllers/
    ├── tests/
    └── venv/
```

---

## Estructura del Proyecto

```
preppy/
├── preppy          # Script principal
├── README.md       # Este archivo
└── .gitignore      # Archivos ignorados por Git
```

---

## Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

## Créditos

Creado por **Shandy Almonte** como proyecto de entretenimiento.

---

> **Nota:** Este proyecto está en desarrollo activo. Se aprecian los comentarios y sugerencias.
