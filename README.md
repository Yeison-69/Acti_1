# Actividad 1: Aplicación Python con Entornos Virtuales

## 📋 Descripción del Proyecto

Aplicación sencilla en Python que demuestra el uso de conceptos fundamentales como variables, funciones y módulos, gestionando sus dependencias mediante un entorno virtual.

## 👥 Equipo de Desarrollo

- **Miembro 1**: Configuración del entorno virtual y gestión de dependencias
- **Miembro 2**: Desarrollo de módulos y funciones principales
- **Miembro 3**: Documentación y control de versiones con Git
- **Miembro 4**: Testing y verificación de la aplicación

## 🎯 Objetivo

Crear una aplicación Python que:
- Utiliza funciones y módulos personalizados
- Gestiona dependencias con entorno virtual
- Implementa buenas prácticas de versionado con Git

## 🚀 Instalación

### Requisitos Previos
- Python 3.8 o superior
- Git instalado en el sistema

### Pasos de Instalación

#### Windows (PowerShell)
```powershell
# 1. Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd "Actividad 1 Aplicación Python con entornos virtuales y fundamentos"

# 2. Crear entorno virtual
python -m venv .venv

# 3. Activar entorno virtual
.\.venv\Scripts\Activate.ps1

# 4. Instalar dependencias
pip install -r requirements.txt
```

#### macOS/Linux
```bash
# 1. Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd "Actividad 1 Aplicación Python con entornos virtuales y fundamentos"

# 2. Crear entorno virtual
python3 -m venv .venv

# 3. Activar entorno virtual
source .venv/bin/activate

# 4. Instalar dependencias
pip install -r requirements.txt
```

## ▶️ Ejecución

Con el entorno virtual activado, ejecutar:

```bash
python src/main.py
```

### Salida Esperada
```
Hola, Equipo!
Hola, Mundo!
Hola, Python!
```

## 📁 Estructura del Proyecto

```
project-root/
├── src/
│   ├── main.py          # Punto de entrada de la aplicación
│   └── utils.py         # Módulo con funciones auxiliares
├── requirements.txt     # Dependencias del proyecto
├── .gitignore          # Archivos excluidos del control de versiones
└── README.md           # Documentación del proyecto
```

## 📦 Dependencias

Las dependencias del proyecto están listadas en `requirements.txt` con sus versiones exactas para garantizar reproducibilidad.

Para agregar nuevas dependencias:
```bash
# Instalar la dependencia
pip install nombre-paquete

# Actualizar requirements.txt
pip freeze > requirements.txt
```

## 🔧 Desarrollo

### Buenas Prácticas Implementadas

1. **Entorno Virtual**: Aislamiento de dependencias del sistema
2. **Control de Versiones**: Uso de Git con commits descriptivos
3. **Type Hints**: Anotaciones de tipo en funciones
4. **Documentación**: Docstrings en funciones y README completo
5. **Organización**: Código estructurado en módulos

### Comandos Git Útiles

```bash
# Ver estado del repositorio
git status

# Agregar cambios
git add .

# Crear commit
git commit -m "feat: descripción del cambio"

# Enviar cambios al repositorio remoto
git push origin main
```

## 📝 Notas Adicionales

- Siempre activar el entorno virtual antes de trabajar en el proyecto
- No instalar dependencias globalmente
- Mantener `requirements.txt` actualizado
- Escribir mensajes de commit descriptivos

## 📅 Información de Entrega

- **Fecha de entrega**: 2025-10-20
- **Tipo de trabajo**: Grupal (2-4 personas)
- **Plataforma**: GitHub

## 📄 Licencia

Este proyecto es parte de una actividad académica.
