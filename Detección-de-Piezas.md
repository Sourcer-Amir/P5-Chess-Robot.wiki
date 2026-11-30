# Detección de piezas – P5 Chess Robot

Todo lo relacionado con la detección de piezas está implementado en MATLAB. Las funciones tipo OpenCV están programadas con ayuda de IA para que MATLAB Coder pueda compilarlas y ejecutarlas en la Raspberry Pi sin necesidad de tener MATLAB instalado.

## 1. Archivos relacionados con la detección de piezas

| Archivo | Qué hace en la detección de piezas |
|---|---|
| **`matlab/piezas.m`** | **El principal.** Clase con todas las funciones de piezas: `analizar` (flujo completo), `separar_pegadas`, `cuello`, `rellenar_huecos`, `rasgos`, `clasificar`, `color`, `contar_esquinas`, `dp_pila`. |
| **`matlab/ocv.m`** | Herramientas tipo OpenCV implementadas manualmente que utiliza `piezas.m`: máscara HSV (`en_rango`, `hsv`), morfología (`morf`), contornos (`contornos`, `primer_pixel`, `trazar_contorno`) y geometría (`aprox_poligono`, `area`, `perimetro`, `centroide`, `envolvente`, `defectos`, `rect_minimo`). |
| **`matlab/parametros_pi.m`** | Guarda los **umbrales** del árbol de clasificación de formas (`relleno_y = 0.66`, `solidez_cruz = 0.955`, etc.) y `azul_dif = 0` (umbral azul automático). |
| **`matlab/procesar_frame.m`** | Llama a `piezas.analizar(plano, umbrales, azul_dif)` con el tablero ya enderezado. También decide si se **reutilizan** las piezas del frame anterior cuando el tablero no cambió. |
| **`matlab/vision_pi.m`** | Convierte cada pieza detectada en una letra (`tablero_simbolos`, `simbolo_pieza`) y envía la línea de 64 casillas a Python. |
| **`matlab/dibujar_vista.m`** | Solo dibuja en la pantalla de la Raspberry Pi los contornos y etiquetas de las piezas. No interviene en la toma de decisiones. |

## 2. Funciones nativas de MATLAB utilizadas

Solo **una** función pertenece a un toolbox de procesamiento de imágenes: `bwlabel`. Todo lo demás corresponde a MATLAB base.

### 2.1 Funciones de toolboxes

| Función | Toolbox | Para qué se usó | Cómo se usa en el código | Entradas |
|---|---|---|---|---|
| **`bwlabel`** | Image Processing Toolbox | Asignar un número a cada mancha separada de la máscara, para tratar cada pieza (o hueco) por separado. | `[L, n] = bwlabel(mask, 8);` (en `ocv.contornos`, `piezas.separar_pegadas`). `[L, n] = bwlabel(~m, 4);` (en `piezas.rellenar_huecos`, para etiquetar el fondo y encontrar huecos). | `BW`: imagen lógica. `conn`: conectividad, `4` (solo arriba, abajo, izquierda y derecha) u `8` (también diagonales). Devuelve `L` (matriz de etiquetas) y `n` (número de manchas). |
| **`coder.varsize`** | MATLAB Coder | Declarar que una variable puede cambiar de tamaño, para que el compilador la acepte. | `coder.varsize('cont_xy', [Inf, 2], [1, 0]);` | Nombre de la variable, tamaño máximo y dimensiones variables (`1` = variable). |

### 2.2 Funciones MATLAB base

| Función | Para qué se usó | Cómo se usa en el código | Entradas |
|---|---|---|---|
| **`accumarray`** | Contar cuántos píxeles tiene cada mancha y construir el histograma de azulidad para el umbral automático. | `cnt = accumarray(double(La(La > 0)), 1, [na, 1]);` y `cnt_a = accumarray(double(pa(:)) + 256, 1, [511, 1]);` | Índices (a qué casilla del resultado va cada dato), valor a sumar (`1` = contar) y tamaño del resultado. |
| **`cumsum`** | Suma acumulada: encontrar el valor que alcanza el 0.2 % más azul. También acelera la morfología con elemento rectangular. | `acum = cumsum(cnt_a(end:-1:1));` | Vector o matriz, y opcionalmente la dimensión (`1` = filas, `2` = columnas). |
| **`find`** | Encontrar posiciones donde se cumple una condición: el primer valor del histograma que pasa el 0.2 % o los píxeles de una pieza. | `ia = find(acum >= ceil(0.002*numel(pa)), 1);` y `[yy, xx] = find(L == k);` | Condición lógica; opcionalmente cuántos resultados (`1` = el primero). Con dos salidas devuelve fila y columna. |
| **`median`** | Obtener el color representativo de la pieza. La mediana es más robusta que el promedio ante bordes y reflejos. | `med(c) = floor(median(double(canal(dentro))));` | Vector de valores (los píxeles del canal dentro de la pieza). |
| **`max` / `min`** | Obtener el canal máximo de cada píxel (para `B − max(R,G)` y HSV), límites de las cajas y límites del umbral. | `pa = int16(b) - max(int16(r), int16(g));` y `ua = min(130, max(60, ...));` | Dos matrices (máximo elemento a elemento) o un vector (máximo total). Con 2 salidas `[m, i]` también devuelve la posición. |
| **`sum`** | Contar entrantes, calcular áreas mediante fórmulas del contorno y sumar distancias. | `r.entrantes = sum(prof > 0.06*max(w,h));` | Vector o matriz; opcionalmente la dimensión. |
| **`sqrt`, `abs`, `acos`, `pi`** | Calcular distancias, perímetro, distancia punto-línea y ángulos de esquinas. | `p = sum(sqrt(sum(D.^2, 2)));` | Números o matrices. |
| **`floor`, `fix`, `round`, `ceil`** | Redondear valores: obtener la casilla de una pieza (`cy ÷ 100`) e igualar el redondeo de OpenCV. | `fila = floor(fix(cy) / ch);` | Número o matriz. |
| **`mod`** | Recorrer el contorno de forma circular (el último punto conecta con el primero). | `pos = mod(pos + 1, count);` | Número y divisor. |
| **`sortrows`, `sort`** | Ordenar puntos de izquierda a derecha para calcular la envolvente convexa. | `[~, ord] = sortrows([P, (1:n)']);` | Matriz; ordena por la primera columna y desempata con las siguientes. |
| **`diff`** | Calcular diferencias entre puntos consecutivos (lados del contorno). | `D = diff([P; P(1,:)]);` | Vector o matriz. |
| **`reshape`, `cat`** | Cambiar la forma de matrices: construir la imagen HSV de 3 canales y convertir un color RGB en una imagen de 1×1. | `hsv = ocv.hsv(reshape(uint8(rgb), 1, 1, 3));` y `out = uint8(cat(3, h, s, v));` | Matriz y nuevo tamaño / dimensión y matrices a unir. |
| **`int16`, `int32`, `uint8`, `uint16`, `double`, `single`, `logical`** | Cambiar el tipo de dato. `int16` evita que `B − max(R,G)` se limite a 0 (con `uint8` no hay negativos) y `logical` crea máscaras. | `pa = int16(plano(:,:,3)) - ...;` | Número o matriz. |
| **`zeros`, `false`, `true`, `repmat`** | Crear matrices vacías de tamaño fijo (necesario para MATLAB Coder). | `datos = zeros(MAXP, 13);` y `s = repmat('.', 1, 64);` | Tamaño (filas, columnas, etc.). |
| **`size`, `numel`, `isempty`, `isnan`, `any`, `all`** | Obtener tamaños y realizar validaciones: si el centroide es `NaN`, la figura se ignora; si el elemento es rectangular, se utiliza la versión rápida. | `if isnan(cx), continue; end` | Matriz o variable. |

## 3. Pasos de la detección de piezas (simplificado)

**Entrada:** tablero enderezado de 800×800 px, donde cada casilla mide 100×100 px.

### 3.1 Máscara de color

1. Marcar los píxeles **rojos, naranjas y amarillos** utilizando rangos HSV (`ocv.en_rango`).
2. Calcular qué tan azul es cada píxel: `B − max(R, G)`.
3. Calcular el **umbral azul según la iluminación**: el 60 % del valor que alcanza el 0.2 % más azul, limitado entre 60 y 130.
4. Marcar los píxeles **azules** que superan ese umbral.
5. Eliminar las manchas azules de **más de 2 casillas** (casillas negras que se detectan como azuladas).
6. **Unir** la máscara cálida y la azul.

### 3.2 Limpieza de la máscara

7. **Rellenar huecos** dentro de las figuras.
8. Eliminar manchas de **menos de 200 px**.
9. Aplicar una **apertura morfológica de 5×5** (erosión seguida de dilatación) para eliminar ruido y puentes finos.
10. **Separar piezas pegadas:** si una mancha mide más de 115 px, cortarla por su parte más angosta cerca de la línea entre casillas.

### 3.3 Procesamiento de cada figura

11. Etiquetar las figuras y trazar el **contorno** de cada una.
12. Descartar la figura si su área es **mayor a 0.8 casillas** (8 000 px²).
13. Obtener su **color** mediante la mediana RGB y convertirlo a una categoría (rojo, naranja, amarillo, azul, etc.).
14. Descartar la figura si **no corresponde a un color de pieza**.
15. Medir sus **rasgos geométricos**: área, relleno, solidez, vértices y entrantes.
16. **Clasificar la forma** mediante un árbol de decisión (cruz, triángulo, cuadrado, círculo, pentágono o Y).

17. **Guardar** la pieza: fila, columna, forma, color y rasgos (máximo 32 piezas).

### 3.4 Salida (`vision_pi.m`)

19. Convertir cada pieza en una **letra**: la forma determina la letra (`K B P N Q R`) y el color determina el bando (azul = mayúscula/blancas; cálido = minúscula/negras).
20. Construir una cadena con las **64 casillas** del tablero y enviarla a Python.

---
# 4 Diagramas de Flujo: Detección y Clasificación de Piezas

<img width="836" height="1134" alt="Captura de pantalla 2026-11-30 133455" src="https://github.com/user-attachments/assets/9c6fe203-b719-4c5a-9462-723e305e8e92" />

