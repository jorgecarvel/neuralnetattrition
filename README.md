# DSC409 - Seminario de Redes Neuronales
## Actividad 1 (P1): Protocolo de Investigación y Línea Base Experimental v1.0

### Información General
* **Institución:** Universidad del Sur
* **Programa:** Doctorado en Sistemas Computacionales (DSC409)
* **Docente:** Dr. Alejandro Concha
* **Línea de Investigación Institucional:** Sistemas inteligentes para crear organizaciones inteligentes
* **Título del Reto:** Predicción de Rotación de Personal (*Employee Attrition*) Mediante Modelos Conexionistas para la Optimización del Talento Organizacional
* **Versión del Protocolo:** v1.0 (Congelada para P1)

---

### Estructura del Repositorio de la Actividad 1
```text
DSC409_P1_EquipoXX/
├── DSC409_P1_EquipoXX.pdf       # Informe principal en PDF (4-6 págs de cuerpo)
├── notebook_v1_0.ipynb          # Notebook ejecutable con preprocesamiento y línea base
├── dataset_ibm_hr.csv           # Conjunto de datos público estructurado (1,470 registros)
├── requirements.txt             # Dependencias del entorno de ejecución Python
└── README.md                    # Bitácora de reproducibilidad e instrucciones de ejecución
```

---

### Instrucciones para la Reproducción del Artefacto
1. **Crear entorno virtual:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Linux/Mac
   venv\Scripts\activate     # En Windows
   ```
2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Ejecutar el Notebook:**
   ```bash
   jupyter notebook notebook_v1_0.ipynb
   ```
4. **Resultados Obtenidos en Validación (Semana 1):**
   * **Accuracy:** 96.82%
   * **Precision:** 85.71%
   * **Recall:** 70.59%
   * **F1-Score:** 77.42%
   * **Partición Estricta:** 70% Entrenado (1,029 obs), 15% Validación (221 obs), 15% Prueba Reservada (220 obs - intacta para P3).
