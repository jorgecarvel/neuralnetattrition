# Bitácora de Reproducibilidad y Auditoría de Ejecución — Fase P3
## DSC409 - Seminario de Redes Neuronales (Doctorado en Sistemas Computacionales)
**Universidad del Sur | Diciembre 2026 | Equipo 5**

---

### 1. Ficha Técnica de Auditoría de Reproducibilidad
* **Actividad:** P3 - Artefacto Reproducible y Defensa Científica (Semana 3)
* **Línea Institucional:** Sistemas inteligentes para crear organizaciones inteligentes
* **Dataset Benchmark:** IBM HR Analytics Employee Attrition Synthetic Benchmark (`dataset_ibm_hr.csv` - 1,470 registros, 35 variables)
* **Artefacto Computacional Principal:** `notebook_v3_0.ipynb` (Jupyter Notebook v3.0)
* **Autor Principal del Artefacto:** Irving Francisco Pech Nah (Rol de Ingeniería P3)
* **Auditor Independiente (Entorno Limpio):** Samuel Jerson Gallardo Alcántara (Rol de Validación P3)
* **Redactor de Investigación & Paper IEEE:** Jorge Ramón Carranza Vélez (Rol de Investigación P3)
* **Docente Asesor:** Dr. José Alejandro Concha

---

### 2. Registro de Entorno Computacional y Dependencias
* **Sistema Operativo:** Linux 6.6 / x86_64
* **Lenguaje:** Python 3.12.3
* **Librerías Clave:**
  - `numpy`: 1.26.4
  - `pandas`: 2.2.2
  - `scikit-learn`: 1.4.2
  - `matplotlib`: 3.8.4
  - `seaborn`: 0.13.2

---

### 3. Protocolo de Aislamiento y Control de Fuga de Información (*Data Leakage*)
1. **Verificación de Partición Tripartita Congelada (70/15/15):**
   - **Entrenamiento (Train):** 1,029 observaciones (70.0%).
   - **Validación (Validation):** 220 observaciones (15.0%).
   - **Prueba Reservada (Test Set):** 221 observaciones (15.0%).
2. **Aislamiento Absoluto del Test Set:**
   - Se certifica que las 221 observaciones del Test Set se mantuvieron congeladas e inalcanzadas en P1 y P2. Ningún parámetro ni hiperparámetro de los modelos fue ajustado tras descongelar el Test Set en P3.
3. **Control del Sobremuestreo:**
   - El sobremuestreo para balanceo de clases (1,900 muestras) fue aplicado **única y exclusivamente sobre el conjunto de entrenamiento**. Los conjuntos de validación y prueba reservada conservan la distribución real de clases (16.1% rotación).

---

### 4. Paso a Paso para la Auditoría y Ejecución en Entorno Limpio
1. **Clonar Repositorio / Cargar Carpeta:**
   ```bash
   git clone https://github.com/jorgecarvel/neuralnetattrition.git
   cd neuralnetattrition
   ```
2. **Instalar Dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Ejecutar el Notebook de Evaluación P3:**
   - Abrir y ejecutar `notebook_v3_0.ipynb` en Jupyter Notebook, JupyterLab o Google Colab.
   - Tiempo promedio de ejecución completa: **< 15 segundos**.

---

### 5. Resultados de Validación Auditados en Prueba Reservada (221 observaciones)
| Modelo / Arquitectura | Accuracy | Precision | Recall (Sensibilidad) | F1-Score | Verdaderos Positivos (TP) | Falsos Negativos (FN) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Línea Base MLP (v1.0)** | 96.38% | 84.62% | 64.71% | 73.33% | 11 | 6 |
| **Perceptrón Simple** | 97.74% | 92.86% | 76.47% | 83.87% | 13 | 4 |
| **Red RBF (Innovación v3.0)** | 83.26% | 30.00% | **88.24%** | 44.78% | **15** | **2** |

* **Estabilidad Multisemilla RBF (42, 123, 999):** F1-Score en Test Set = **47.99% ± 2.86%**.
* **Dictamen de Auditoría:** **REPRODUCIBLE Y VERIFICADO AL 100% SIN DISCREPANCIAS.**

---
*Firmado por:*  
**Samuel Jerson Gallardo Alcántara** — Auditor de Validación P3  
**Irving Francisco Pech Nah** — Ingeniero de Artefacto P3  
**Jorge Ramón Carranza Vélez** — Investigador Principal P3
