# Programacion Skeleton

Este es un esqueleto de proyecto para desarrollo web con Vite.

## Estructura del proyecto

```
programacion-skeleton/
├── dist/                # Archivos compilados (generados por Vite)
├── node_modules/        # Dependencias del proyecto
├── public/              # Archivos estáticos
├── src/                 # Código fuente
│   ├── application/     # Lógica de la aplicación
│   ├── presentation/    # Enlace de las funciones de typescript con la interfaz HTML
│   ├── repository/      # Capa de acceso a base de datos
│   ├── types/           # Tipos de datos
├── index.html           # Punto de entrada de la aplicación
├── package.json         # Dependencias y scripts
├── vite.config.js       # Configuración de Vite
```

## Instalación

1. Clona el repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd programacion-skeleton
   ```

2. Instala las dependencias:
   ```bash
   bun install
   ```

## Comandos

- **Iniciar el servidor de desarrollo**:
  ```bash
  bun run dev
  ```

- **Compilar para producción**:
  ```bash
  bun run build
  ```

## Configuración

La configuración de Vite se encuentra en `vite.config.js`. Puedes personalizar las siguientes opciones:

- `root`: Directorio raíz del proyecto
- `build.outDir`: Directorio de salida para la compilación
- `plugins`: Plugins de Vite a utilizar
- `resolve.alias`: Alias de rutas
- `server`: Configuración del servidor de desarrollo

## Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo `LICENSE` para más detalles.
