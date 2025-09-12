# Thread-safe

## Definición
Un componente o bloque de código es **thread-safe** cuando puede ser ejecutado de forma segura por múltiples hilos (*threads*) al mismo tiempo sin producir errores, resultados inconsistentes o corrupción de datos.  

En otras palabras, garantiza que el acceso concurrente a un recurso compartido se gestione de manera controlada y predecible.

---

## Contexto
El concepto de *thread-safe* se enmarca dentro de la **programación concurrente y paralela**, donde varios hilos o procesos acceden de forma simultánea a datos y recursos compartidos.  
Si no se toman medidas adecuadas, pueden aparecer problemas como:
- **Condiciones de carrera** (*race conditions*).  
- **Deadlocks** (bloqueos mutuos).  
- **Inconsistencias de datos**.  

---

## Técnicas comunes para lograr *thread-safety*

1. **Sincronización explícita**  
   Uso de mecanismos como *mutex*, *locks*, y *semaphores* para controlar el acceso a secciones críticas.

2. **Estructuras concurrentes**  
   Librerías o colecciones diseñadas para el acceso concurrente (ejemplo: `ConcurrentHashMap` en Java).

3. **Inmutabilidad**  
   Objetos cuyo estado no cambia, por lo que pueden ser compartidos entre hilos sin riesgo.

4. **Operaciones atómicas**  
   Uso de primitivas que garantizan que una operación se ejecute de manera indivisible (ejemplo: `AtomicInteger`).

---

## Ejemplos

- **No thread-safe**:  
  `ArrayList` en Java, si varios hilos lo modifican a la vez sin sincronización.  

- **Thread-safe**:  
  `ConcurrentLinkedQueue` en Java, que permite inserciones y extracciones concurrentes sin intervención adicional del programador.  

---

## Ventajas

- Garantiza **consistencia de datos** en entornos concurrentes.  
- Simplifica el diseño de aplicaciones que aprovechan múltiples hilos.  
- Reduce errores difíciles de detectar relacionados con concurrencia.  

---

## Desventajas

- Puede implicar **sobrecoste de rendimiento** debido a bloqueos y sincronización.  
- El diseño de componentes thread-safe suele ser más **complejo**.  

---

## Relación con Programación Concurrente
La noción de *thread-safe* es fundamental dentro de la programación concurrente:  
permite construir sistemas que aprovechen la ejecución paralela sin sacrificar la integridad de los datos ni la estabilidad de la aplicación.
