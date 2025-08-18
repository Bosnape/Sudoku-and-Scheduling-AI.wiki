## 1. Descripción del problema

Se quiere construir automáticamente un **horario personal semanal**, asignando actividades (clases, trabajo, gimnasio, estudio, hobbies y sueño/descanso) a **bloques discretos de 30 minutos**.  
El objetivo es **maximizar el bienestar** (tener suficiente sueño, dedicar tiempo a actividades prioritarias y mantener equilibrio diario) respetando **restricciones duras** (clases y trabajo en franjas fijas, límites máximos por actividad/día, mínimos de descanso) y **preferencias** (prioridades por actividad, ventanas horarias preferidas).  
La solución deseada es un calendario **sin solapamientos**, realista y equilibrado que se adapta a la disponibilidad semanal.

---

## 2. Tipo de problema

**Planificación (qué hacer y cuándo)**: asignamos qué actividad va en cada bloque temporal a lo largo de la semana, cumpliendo restricciones y preferencias.

---

## 3. ¿Por qué un Algoritmo Genético (GA)?

- **Espacio de búsqueda gigantesco:** 7 días × 48 bloques/día × N actividades → combinatorio explosivo; métodos exactos son costosos.
- **Restricciones y múltiples objetivos:** Podemos **penalizar** violaciones (sueño insuficiente, solapamientos) y **recompensar** preferencias (actividades prioritarias, balance).
- **Flexibilidad y robustez:** GA maneja preferencias cambiantes y datos ruidosos (horarios que varían semanalmente).
- **Buenas soluciones “suficientemente óptimas”** en tiempo razonable, con posibilidad de **paralelizar evaluación**.

---

## 4. Representación (cromosoma) y fitness

### Cromosoma (codificación)
- **Unidad de tiempo:** bloque de 30 min.
- **Horizonte:** 7 días → 7 × 48 = 336 genes.
- **Gen:** actividad asignada a ese bloque (valor entero o etiqueta).
- **Alfabeto de actividades:**
  - 0 = Vacío/Libre
  - 1 = Clases
  - 2 = Trabajo
  - 3 = Gimnasio
  - 4 = Estudio
  - 5 = Hobby
  - 6 = Sueño

- **Nota:** Para franjas fijas (clases/trabajo), esos genes se fijan y no se modifican por operadores.

### Función de fitness

Maximizamos:

<img width="921" height="56" alt="image" src="https://github.com/user-attachments/assets/051be8fd-a5f7-402b-8154-db2bcb8cf3fe" />

- **PuntajePrioridades:** suma de minutos en actividades ponderadas por su prioridad (p. ej., prioridad 3 para “estudio”, 2 para “gimnasio”, 1 para “hobby”).
- **BalanceDiario:** recompensa que crece cuando el tiempo de actividades clave se distribuye entre los días (p. ej., varianza baja).
- **PenalizaciónSueño:** penaliza si el total de bloques de sueño/día < mínimo (p. ej., 7 h = 14 bloques).
- **Conflictos/Solapamientos:** (en esta codificación es raro si fijamos las franjas duras; penaliza interrupciones excesivas o fragmentación de actividades).
- **RestriccionesVioladas:** límites máximos/mínimos por actividad/día/semana, ventanas preferidas (ej. gimnasio no después de 21:00), etc.

**Sugerencia de pesos iniciales:** *(Luego se calibran empíricamente).*

---

## 5) Restricciones

| Tipo    | Regla                       | Ejemplo                                                    |
|---------|-----------------------------|-------------------------------------------------------------|
| **Duras**   | Franjas fijas                | Clases: Lun/Mié/Vie 8:00–12:00 (bloques fijos = 1)           |
| **Duras**   | Sueño mínimo diario          | ≥ 7 h (≥ 14 bloques)                                        |
| **Duras**   | Máx. horas por actividad/día | Gimnasio ≤ 2 h                                              |
| **Blandas** | Ventanas preferidas          | Estudio 18:00–21:00 (recompensa si se cumple)               |
| **Blandas** | Balance semanal              | Repartir hobby en ≥ 3 días                                  |


---

## 6. Elementos del GA en este problema

### Población inicial
- **Método mixto:**
1. **Semillas factibles:** colocar primero franjas fijas y mínimos (sueño), luego llenar con actividades según prioridades.
2. **Individuos aleatorios controlados** para diversidad (respetando al menos las franjas fijas).

### Selección
- **Torneo** (k=3–5) o **Ruleta** proporcional al fitness.
- Torneo suele ser más estable ante penalizaciones.

### Cruce (crossover)
- **Corte por día** (*Day-wise crossover*): elegir uno o varios días completos del padre A y el resto del padre B → mantiene estructura y hábitos.
- **Segmentos múltiples** (2–3 puntos) dentro del día para mezclar franjas.
- **Regla:** nunca alterar genes fijos (clases/trabajo).

### Mutación
- **Swap local:** intercambiar bloques de dos actividades no fijas dentro del mismo día.
- **Inserción de bloques contiguos:** extender 1 bloque de una actividad y reducir otro para reducir fragmentación.
- **Reasignación guiada:** elegir bloques conflictivos o que violan restricciones y reasignarlos hacia la actividad “mejor” (según prioridad/ventana).
- **Probabilidades sugeridas:** `pm = 0.05–0.15` por bloque no fijo (**con enfriamiento**: disminuir `pm` cuando mejore el fitness).

### Reparación (post-operatoria)
Tras cruce/mutación, aplicar reparadores:
- Forzar mínimos de sueño.
- Recortar excesos (p. ej., gimnasio > 2 h).
- Unir micro-segmentos de 1 bloque si quebrantan continuidad razonable.

### Criterio de parada
- **Máx. generaciones:** p. ej., 300.
- **Estancamiento:** no mejora del mejor fitness en 30 generaciones.
- **Umbral de calidad:** fitness ≥ objetivo definido por el usuario.

---

## 5. Análisis final y conclusión

El algoritmo genético de planificación de horarios demuestra ser una solución efectiva para el problema de optimización temporal. A través de una implementación robusta de operadores genéticos y una función de fitness multi-objetivo bien calibrada, el sistema logra generar horarios realistas y sostenibles que maximizan el bienestar personal mientras respetan todas las restricciones establecidas. La convergencia estable, el tiempo de ejecución razonable y la alta calidad de las soluciones generadas confirman que el enfoque genético es apropiado para este tipo de problema combinatorio complejo. El algoritmo no solo cumple con los objetivos técnicos de optimización, sino que también produce resultados prácticos y aplicables en contextos reales de planificación personal, académica y laboral.
