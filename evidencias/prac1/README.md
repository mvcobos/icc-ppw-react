# Práctica 1 — Instalación y Configuración del Entorno React

## Propósito

Crear y configurar el proyecto base `react-store` que se usará durante todos los módulos del curso. Al finalizar esta práctica el proyecto Vite + React + TypeScript corre localmente, tiene el boilerplate limpio y el alias `@` configurado para importaciones absolutas.

El proyecto será una tienda de productos construida progresivamente usando la API pública [DummyJSON](https://dummyjson.com/products).

---

## Tecnologías utilizadas

| Herramienta | Versión mínima |
|-------------|---------------|
| Node.js     | 18.x o superior |
| pnpm        | 9.x o superior |
| Vite        | última estable |
| React       | 18+ |
| TypeScript  | incluido en template |

---

## Estructura del proyecto

```
react-store/
├── index.html
├── vite.config.ts
├── tsconfig.app.json
└── src/
    ├── main.tsx
    ├── index.css
    ├── App.tsx
    └── App.css
```

---

## Evidencias — Práctica 1: Instalación y Configuración

### 1. Creación del proyecto con Vite

![Creación del proyecto](assets/01-create.png)

Terminal mostrando el proceso de `pnpm create vite react-store` con el menú interactivo donde se seleccionó React como framework y TypeScript como variante.

---

### 2. Página de bienvenida original de Vite + React

![Página inicial de Vite](assets/01-page.png)

Navegador en `http://localhost:5173` mostrando la página de bienvenida por defecto generada por Vite antes de limpiar el boilerplate.

---

### 3. Proyecto limpio corriendo en el navegador

![ReactStore limpio](assets/02-store-page.png)

Navegador en `http://localhost:5173` mostrando el resultado final tras reemplazar el boilerplate: fondo gris, título "ReactStore" y texto "Proyecto en construccion...".

---

### 4. Alias `@` configurado en Vite y TypeScript

![Configuración alias](assets/02-alias-config.png)

VS Code mostrando el `tsconfig.app.json` con `baseUrl` y `paths` configurados, y el `vite.config.ts` con el alias `@` apuntando a `./src`.

---

### 5. Commits realizados

![Commits](assets/02-commit.png)

Terminal mostrando los commits iniciales del proyecto con los mensajes `chore: inicializar`, `chore: configurar alias` y `chore: limpiar boilerplate`.

---

## Autor

**Nombre:** Verónica Cobos  
**Materia:** Programación y Plataformas Web  
**Práctica:** 01 — Instalación y Configuración del Entorno React
