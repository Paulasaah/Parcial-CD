RESPUESTAS A LAS 5 PREGUNTAS REQUERIDAS

1. ¿Cómo detecta MediaPipe los landmarks corporales? Describe qué devuelve y qué tipo de confianza/visibilidad trae.
-------------------------------------------------------------------------------------------------------------------

MediaPipe detecta landmarks corporales mediante una red neuronal convolucional entrenada en millones de imágenes.
Primero ejecuta un detector de personas para localizar el cuerpo, luego una red de regresión predice 33 landmarks 
3D (x, y, z) normalizados entre 0 y 1. Cada landmark incluye:

- x, y: Coordenadas normalizadas (0-1) relativas al tamaño de la imagen
- z: Profundidad relativa (valores negativos = más cerca de la cámara)
- visibility: Probabilidad (0-1) de que el landmark sea visible (no ocluido)
- presence: Probabilidad (0-1) de que el landmark esté presente dentro del frame

Los resultados se devuelven en `results.pose_landmarks.landmark` como una lista de objetos NormalizedLandmark.
La confianza global de detección (`min_detection_confidence`) determina si se procesó exitosamente una persona.


2. Matemáticamente: ¿Cómo calculaste el ángulo de codo y por qué es correcto usar productos punto / arccos para ello?
----------------------------------------------------------------------------------------------------------------------

El ángulo de codo se calcula en el punto del codo entre los vectores hombro→codo y muñeca→codo usando:

1. Crear vectores: ba = shoulder - elbow, bc = wrist - elbow
2. Producto punto: ba · bc = ||ba|| ||bc|| cos(θ)
3. Despejar: cos(θ) = (ba · bc) / (||ba|| ||bc||)
4. Aplicar: θ = arccos(cos(θ))

Esto es correcto porque el producto punto de dos vectores es igual al producto de sus magnitudes por el coseno del 
ángulo entre ellos. El arccos invierte esta relación para obtener el ángulo. Usamos clip(-1,1) antes del arccos 
para evitar errores numéricos cuando el coseno está ligeramente fuera del rango válido por aproximaciones flotantes.

Este método es robusto porque:
- Es independiente del sistema de coordenadas
- No sufre ambigüedades de cuadrante como atan2
- Siempre retorna ángulos positivos entre 0° y 180°


3. ¿Qué es la "ratio horizontal normalizada" y por qué ayuda a distinguir brazo extendido de brazo pegado al cuerpo?
--------------------------------------------------------------------------------------------------------------------

La ratio horizontal normalizada es:
  ratio = |muñeca_x - hombro_x| / longitud_total_brazo

Donde longitud_total_brazo = dist(hombro,codo) + dist(codo,muñeca)

Esta métrica mide qué tanto el brazo se extiende horizontalmente respecto a su longitud total. Un brazo extendido 
horizontalmente tiene ratio > 0.55, mientras que un brazo pegado al cuerpo tiene ratio < 0.3.

Es útil porque:
- El ángulo de codo solo mide flexión, no dirección. Un brazo puede estar extendido (180°) verticalmente u horizontalmente.
- La ratio normalizada captura la componente horizontal independiente de la longitud del brazo del usuario.
- Distingue entre "brazo arriba extendido" (ratio baja, muñeca sobre hombro) y "brazo horizontal" (ratio alta).
- Normalizar por la longitud total hace el sistema invariante a diferentes estaturas o distancias a la cámara.


4. ¿Qué técnicas implementaste para reducir ruido y parpadeos (explica smoothing y/o histeresis) y por qué funcionan?
----------------------------------------------------------------------------------------------------------------------

Implementé dos técnicas complementarias:

A) SMOOTHING (Suavizado con Mediana):
   - Mantengo una ventana deslizante de los últimos 5 valores de ángulos y ratios
   - Uso la mediana (no promedio) para reducir outliers
   - Funciona porque: la mediana es robusta ante valores atípicos momentáneos. Si un frame da una lectura errónea,
     la mediana de la ventana se mantiene estable. Es mejor que el promedio porque un solo valor extremo no 
     desplaza significativamente el resultado.

B) HISTERESIS (Confirmación por Frames):
   - Requiero que un nuevo estado se detecte consistentemente por CONFIRM_FRAMES=4 frames antes de cambiar
   - Si el estado candidato cambia antes de confirmarse, reseteo el contador
   - Funciona porque: evita transiciones espurias causadas por frames individuales ruidosos. Solo cambio de 
     estado cuando hay evidencia sostenida, creando una "inercia" que previene parpadeos pero responde a 
     cambios genuinos. Es el mismo principio que un filtro pasa-bajos en señales.

Estas técnicas funcionan porque atacan ruido en diferentes dominios: smoothing en el espacio de mediciones 
(ángulos/ratios), histeresis en el espacio de estados (decisiones discretas).


5. Menciona dos limitaciones del enfoque (ej.: oclusión, iluminación, ángulo de cámara) y propone una mejora concreta para cada una.
-------------------------------------------------------------------------------------------------------------------------------------

LIMITACIÓN 1: OCLUSIÓN PARCIAL
Cuando un brazo se oculta parcialmente (ej: detrás del cuerpo, fuera del frame), MediaPipe puede predecir 
landmarks erróneos o con baja visibilidad, causando detecciones incorrectas.

Mejora propuesta: 
  - Filtrar landmarks por visibility y presence scores (> 0.5)
  - Si los scores son bajos, mantener el último estado válido conocido (modo "hold")
  - Implementar detección de oclusión: si la distancia hombro-codo excede 2× la media histórica, 
    asumir oclusión y suspender actualizaciones
  - Usar interpolación temporal: si se pierden <5 frames, interpolar linealmente las posiciones

LIMITACIÓN 2: ÁNGULO DE CÁMARA LATERAL
Cuando el usuario está de perfil a la cámara, los landmarks de ambos brazos se superponen en 2D, y es 
imposible distinguir cuál brazo está adelante/atrás o si están extendidos hacia la cámara vs alejándose.

Mejora propuesta:
  - Usar el valor z (profundidad) de MediaPipe Pose para desambiguar: si |z_left - z_right| > umbral, 
    uno está más cerca y puede inferirse la orientación
  - Implementar detección de orientación del torso: calcular el ángulo del vector hombro_izq→hombro_der 
    respecto a la horizontal. Si es < 20°, el usuario está frontal; si > 70°, está de perfil.
  - En modo perfil, cambiar a un modelo de estados simplificado (ej: solo up/down) o requerir al usuario 
    girarse (mostrar advertencia en pantalla)
  - Alternativamente, usar múltiples cámaras o una cámara de profundidad (Kinect, RealSense) para 
    obtener información 3D real.