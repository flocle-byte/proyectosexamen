# Laboratorio interactivo de Big Data

Este repositorio contiene **tres aplicaciones web ejecutables**. Empieza por el portal principal:

- **Portal:** [index.html](./index.html)
- **RAID Calculator:** [raid-calculator/index.html](./raid-calculator/index.html)
- **Distributed Storage Simulator:** [distributed-storage/index.html](./distributed-storage/index.html)
- **Big Data Cost Optimizer:** [big-data-cost-optimizer/index.html](./big-data-cost-optimizer/index.html)

## Cómo ejecutarlo (importante)

GitHub muestra los archivos HTML como código dentro del repositorio; **no los ejecuta en la vista de archivos**.

### Opción A — En tu ordenador
1. Pulsa el botón verde **Code** y elige **Download ZIP**.
2. Descomprime el ZIP.
3. Abre el archivo `index.html` de la carpeta principal con Chrome, Edge o Firefox.
4. Entra en cada laboratorio desde los botones del portal.

No necesitas Node, Python, extensiones ni conexión a internet para utilizar las calculadoras.

### Opción B — Publicarlo como página web
El repositorio incluye un flujo de GitHub Actions en `.github/workflows/pages.yml`.
1. En GitHub entra en **Settings → Pages**.
2. En **Build and deployment → Source**, selecciona **GitHub Actions**.
3. Entra en la pestaña **Actions** y espera a que termine el flujo **Publicar web en GitHub Pages**.
4. Cuando finalice correctamente, la web estará disponible en:
   https://flocle-byte.github.io/proyectosexamen/

Al hacer nuevos cambios en la rama principal, GitHub Pages volverá a publicar el sitio automáticamente.

## Qué hace cada herramienta

### 1. RAID Calculator
- Capacidad bruta y capacidad útil estimada de RAID 0, 5, 6 y 10.
- Tolerancia teórica a fallos.
- Tiempo ideal de reconstrucción a partir de capacidad y velocidad.
- Comparación de configuraciones.

### 2. Distributed Storage Simulator
- Número de bloques y tamaño del último bloque.
- Espacio total consumido por replicación.
- Condición de quórum `W + R > N`.
- Simulación de nodos apagados y disponibilidad de escritura.

### 3. Big Data Cost Optimizer
- Añadir y eliminar conjuntos de datos.
- Asignar cada conjunto a almacenamiento caliente, templado o frío.
- Editar tarifas por TB/mes.
- Comparar el coste del plan con el de almacenar todo en caliente.

## Tecnologías y límites
HTML, CSS y JavaScript sin dependencias externas. Los cálculos se ejecutan localmente en el navegador. Los resultados son estimaciones didácticas: no sustituyen las especificaciones de un fabricante, el diseño de un sistema distribuido real ni las tarifas contractuales de un proveedor cloud.
