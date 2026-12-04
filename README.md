# Proyectos del examen de Herramientas de Almacenamiento Big Data

Tres aplicaciones web didácticas derivadas de los contenidos del examen. No requieren instalación ni dependencias: abre el `index.html` de cada carpeta en un navegador moderno.

## Proyectos

### 1. RAID Calculator — `raid-calculator/`
Calcula capacidad útil y tolerancia a fallos de RAID 0, RAID 5, RAID 6 y RAID 10, y estima el tiempo de reconstrucción de un disco.

### 2. Distributed Storage Simulator — `distributed-storage/`
Divide un fichero en bloques, calcula el espacio consumido por réplicas y comprueba la condición de lectura más reciente `W + R > N`. Incluye una simulación sencilla de nodos apagados.

### 3. Big Data Cost Optimizer — `big-data-cost-optimizer/`
Asigna conjuntos de datos a almacenamiento caliente, templado o frío y compara el coste mensual con la alternativa de guardar todo en caliente.

## Cómo ejecutar
1. Descarga o clona este repositorio.
2. Entra en la carpeta del proyecto que quieras probar.
3. Abre `index.html` en el navegador.

## Tecnologías
HTML, CSS y JavaScript vanilla. Los cálculos se realizan localmente en el navegador; no se envían datos a ningún servidor.

## Relación con el examen
- RAID, capacidad, tolerancia a fallos y reconstrucción.
- Bloques, replicación, quórums de lectura/escritura y disponibilidad.
- Capas de almacenamiento y optimización de costes.

> Herramientas educativas. Las estimaciones simplifican algunos detalles de implementaciones RAID, sistemas distribuidos y tarifas reales de proveedores.
