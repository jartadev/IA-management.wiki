# Programación Concurrente

## Definición
La **programación concurrente** es un paradigma que permite la ejecución de múltiples tareas de forma solapada en el tiempo.
No implica necesariamente que las tareas se ejecuten en paralelo (simultáneamente en varios procesadores), sino que pueden compartir el mismo recurso de cómputo y alternar su ejecución.

Su objetivo principal es **optimizar el uso de recursos** y **responder mejor a múltiples eventos** de manera eficiente.

---

## Conceptos clave

- **Proceso**: Programa en ejecución con su propio espacio de memoria.
- **Hilo (thread)**: Unidad de ejecución dentro de un proceso. Comparte memoria con otros hilos del mismo proceso.  
- **Condiciones de carrera**: Errores que ocurren cuando varios hilos acceden y modifican datos compartidos sin coordinación.  
- **Sección crítica**: Bloque de código donde se accede a recursos compartidos y que debe protegerse.  
- **Sincronización**: Conjunto de mecanismos para coordinar la ejecución de hilos, evitando inconsistencias.  

---

## Técnicas y mecanismos

1. **Bloqueos (Locks/Mutex)**
   Impiden que más de un hilo acceda a la vez a un recurso compartido.  

2. **Semáforos**
   Contadores que controlan el acceso a un número limitado de recursos.  

3. **Monitores**
   Abstracción que combina bloqueo y condición para simplificar la sincronización.  

4. **Variables atómicas**
   Ofrecen operaciones indivisibles sobre valores numéricos o referencias.  

5. **Inmutabilidad**
   Objetos inmutables no cambian estado, lo que los hace naturalmente seguros para múltiples hilos.  

---

## Ventajas

- Mejor aprovechamiento de procesadores multinúcleo.
- Respuesta más rápida a eventos externos (I/O, usuarios, red).
- Modelado más natural de sistemas distribuidos o reactivos.

---

## Desventajas y desafíos

- **Complejidad**: Más difícil de razonar y depurar que la programación secuencial.
- **Condiciones de carrera** y **deadlocks**: errores frecuentes y difíciles de reproducir.
- **Sobrecoste de sincronización**: el uso excesivo de locks puede degradar el rendimiento.

---

## Relación con *Thread-safe*
Un componente es **thread-safe** cuando puede usarse de forma segura en un contexto concurrente, sin riesgo de corrupción de datos ni resultados inconsistentes.  
La programación concurrente suele exigir el diseño de estructuras thread-safe o el uso de sincronización explícita.
