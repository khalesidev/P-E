# Probabilidad y Estadística · Guía interactiva para el segundo parcial

Guía de estudio interactiva para el segundo parcial de Probabilidad y Estadística en la **UTN-FRBA**. Corre completamente en el navegador, sin servidor ni dependencias locales.

![alt text](image.png)

---

## Contenido

### Unidad 4 · Estimación puntual e intervalos de confianza
![alt text](image-1.png)
- Combinación lineal de normales y teorema central del límite
- Propiedades de los estimadores (insesgamiento, eficiencia, ECM, consistencia)
- Métodos de obtención: momentos y máxima verosimilitud
- Tabla completa de intervalos de confianza para todos los casos evaluados en UTN-FRBA (media, proporción, varianza, diferencias y muestras apareadas)
- **Simulador de cobertura frecuentista:** genera 25 muestras y visualiza cuántos intervalos capturan a µ, con controles de confianza, n, σ y estadístico pivote (Z vs. t)
- Ejercicio resuelto: temperaturas de unión de O-rings (Práctica 4 · Ejercicio 1)

### Unidad 5 · Pruebas de hipótesis paramétricas
![alt text](image-2.png)
- Reglas para plantear H₀ y H₁, y matriz de decisión con errores tipo I y II
- Criterio del p-valor y fórmula de tamaño de muestra para controlar α y β
- **Laboratorio de potencia:** visualiza las distribuciones bajo H₀ y H₁, el valor crítico, β y la potencia 1−β con sliders de µ₁, n, α y σ
- Ejercicio resuelto con interpretación de salida de R: test t para la altura de espuma en shampoo (Práctica 5 · Ejercicio 11)

### Unidad 6 · Regresión lineal simple y correlación
![alt text](image-3.png)
- Supuestos del modelo lineal Normal (linealidad, homocedasticidad, independencia, normalidad de residuos)
- Estimadores MCO: pendiente, ordenada, varianza residual, R² y test de significación de la pendiente
- Tabla ANOVA de regresión
- Intervalos de confianza para la media de Y e intervalo de predicción para un valor nuevo
- Ejercicio resuelto con salida de R/Infostat

### Calculadora estadística
![alt text](image-4.png)
Calcula cuantiles Z, t, χ² y F directamente en el navegador.

### Simulacro de segundo parcial
![alt text](image-5.png)
Ejercicios tipo parcial con corrección automática e indicación del criterio de aprobación de UTN-FRBA (4 ejercicios prácticos con mínimo 2 correctos + 2 preguntas teóricas con mínimo 1 correcta).

---

## Tecnologías utilizadas

| Librería | Propósito |
|---|---|
| [Tailwind CSS](https://tailwindcss.com/) | Estilos y layout responsivo |
| [KaTeX](https://katex.org/) | Renderizado de fórmulas matemáticas |
| [Chart.js](https://www.chartjs.org/) | Gráficos interactivos (curvas de densidad, intervalos) |
| [Lucide Icons](https://lucide.dev/) | Iconografía |
| [Plus Jakarta Sans / JetBrains Mono](https://fonts.google.com/) | Tipografía |

Todas las dependencias se cargan desde CDN. No requiere Node.js ni ningún paso de build.

---

## Uso

1. Abrir `index.html` directamente en el navegador (doble clic o `Ctrl+O`).
2. Navegar entre las unidades usando la barra superior.
3. Interactuar con los sliders de cada laboratorio para explorar el comportamiento de los estadísticos en tiempo real.

---

## Materiales de estudio incluidos

Los archivos PDF de la carpeta son el material de cátedra de referencia:

- `Guía de Trabajos Prácticos de Probabilidad y Estadística.pdf`
- `Clase7_descr_Estipuntu.pdf` / `Clase8_IC_v3.pdf` — apuntes de clase
- `Ej. Resueltos_Unidad_4.pdf` — ejercicios resueltos de estimación
- `Resumen Intervalos de Confianza.docx`
- `ej 24-25.pdf`, `Parc B 1er cuat 2026.pdf`, `_Parc B 2do cuat 2026.pdf`, `segparc_luTM1c.pdf` — parciales y recuperatorios de referencia

---

## Criterio de aprobación (UTN-FRBA)

- 4 ejercicios prácticos → mínimo **2 correctos**
- 2 preguntas teóricas → mínimo **1 correcta**
- Justificación completa de supuestos en cada ejercicio
