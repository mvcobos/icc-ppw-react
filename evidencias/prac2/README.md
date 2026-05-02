# Práctica 2 — Fundamentos de React

## Propósito

Explorar JSX, crear los primeros componentes funcionales, entender cómo se componen entre sí y aplicar expresiones JavaScript dentro del JSX del proyecto `react-store`. Se trabaja con fragmentos, expresiones condicionales y composición de componentes.

---

## Conceptos practicados

| Concepto | Descripción |
|----------|-------------|
| Componente funcional | Función que retorna JSX y empieza con mayúscula |
| Expresiones `{}` | Permiten insertar JavaScript dentro del JSX |
| Fragmentos `<>` | Agrupan elementos sin agregar nodos extra al DOM |
| Operador ternario | Renderizado condicional simple dentro de JSX |
| Composición | Usar un componente dentro de otro |
| Alias `@` | Importaciones absolutas desde `src/` |

---

## Archivos creados o modificados

```
src/
├── App.tsx                         (modificado)
└── components/
    ├── HelloWorld.tsx               (nuevo)
    └── StatusBanner.tsx             (nuevo)
```

---

## Evidencias — Práctica 2: Fundamentos de React

### 1. Componente HelloWorld en el navegador

![HelloWorld](assets/02-helloworld.png)

Navegador en `http://localhost:5173` mostrando el componente `HelloWorld` con el header negro, el título "ReactStore", la descripción, la fecha actual y el mensaje "Inicia sesion para continuar" usando el operador ternario con `estaAutenticado = false`.

---

### 2. HelloWorld con usuario autenticado

![HelloWorld autenticado](assets/02-helloworld-auth.png)

La misma vista tras cambiar `estaAutenticado = true` en el código, mostrando el mensaje "Bienvenido de nuevo" en color verde. Demuestra cómo el operador ternario cambia el renderizado reactivamente.

---

### 3. DevTools — Fragment sin div extra

![DevTools Fragment](assets/02-devtools-fragment.png)

DevTools abierto (`F12` → Elements) mostrando que el `header` y `main` aparecen directamente en el DOM sin un `div` contenedor adicional, resultado del uso correcto del Fragmento `<>...</>`.

---

### 4. Ambos componentes compuestos en App

![Status Banner](assets/02-status-banner.png)

Navegador mostrando `HelloWorld` y `StatusBanner` renderizados juntos: el header y sección de bienvenida arriba, y el banner del catálogo con los 150 productos y las categorías abajo.

---

### 5. Estructura de componentes en VS Code

![Components code](assets/02-components-code.png)

VS Code con el explorador mostrando la carpeta `src/components/` con los archivos `HelloWorld.tsx` y `StatusBanner.tsx` creados, y `App.tsx` importando y usando ambos componentes.

---

## Autor

**Nombre:** Verónica Cobos
**Materia:** Programación y Plataformas Web
**Práctica:** 02 — Fundamentos de React