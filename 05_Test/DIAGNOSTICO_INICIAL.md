# Diagnóstico inicial TAI

Cuestionario generado para esta sesión. Reserva **35–45 minutos**, sin consultar apuntes. Elige una opción por pregunta o marca `-` si la dejas en blanco. Junto a cada respuesta puedes anotar confianza alta, media o baja (`A/M/B`). Indica el tiempo total, tus horas semanales y los días disponibles.

Formato de entrega `1B/M, 2-/B, 3D/A… | 37 min | 8 h/semana | lunes, miércoles y sábado`. Añade el razonamiento en los dos minicasos, aunque tengas dudas. Comunicaré las soluciones y las explicaciones después de recibir tus respuestas.

## I. Organización del Estado y Administración electrónica

1. ¿Qué órgano resuelve un recurso de inconstitucionalidad contra una ley estatal?
   - A. El Consejo de Estado
   - B. El Tribunal Supremo
   - C. El Tribunal Constitucional
   - D. El Defensor del Pueblo
2. ¿Ante qué cámara responde solidariamente el Gobierno en su gestión política?
   - A. El Congreso de los Diputados
   - B. El Senado
   - C. Las Cortes Generales reunidas en sesión conjunta
   - D. El Tribunal de Cuentas
3. Con carácter general, ¿quién está obligado a relacionarse electrónicamente con las Administraciones Públicas conforme al artículo 14.2 de la Ley 39/2015?
   - A. Toda persona física mayor de edad
   - B. Toda persona que comparezca como interesada, sin excepciones
   - C. Solo los empleados públicos, en cualquier trámite personal
   - D. Las personas jurídicas
4. ¿Qué principio del RGPD exige limitar los datos a lo necesario en relación con los fines del tratamiento?
   - A. Exactitud
   - B. Minimización de datos
   - C. Limitación del plazo de conservación
   - D. Integridad y confidencialidad
5. ¿Qué esquema regula la política de seguridad en la utilización de medios electrónicos dentro de su ámbito de aplicación?
   - A. Esquema Nacional de Interoperabilidad
   - B. Sistema de Información Administrativa
   - C. Esquema Nacional de Seguridad
   - D. Red SARA

## II. Tecnología básica

6. ¿Qué componente pierde su contenido de trabajo ordinario al interrumpirse la alimentación?
   - A. Memoria RAM
   - B. SSD
   - C. Disco magnético
   - D. Memoria flash USB
7. ¿Qué estructura resulta natural para procesar solicitudes estrictamente en orden de llegada?
   - A. Pila
   - B. Cola FIFO
   - C. Conjunto sin orden
   - D. Cola de prioridad ordenada exclusivamente por urgencia
8. ¿Qué mecanismo permite que parte del espacio de direcciones virtual de un proceso se respalde en almacenamiento secundario?
   - A. RAID
   - B. DMA
   - C. NAT
   - D. Paginación de memoria virtual con respaldo en disco
9. ¿Qué restricción garantiza que el valor no nulo de una referencia corresponda a una fila de la tabla referenciada?
   - A. Clave primaria de la tabla que contiene la referencia
   - B. Restricción NOT NULL sobre la referencia
   - C. Clave foránea
   - D. Índice no único
10. ¿Qué carga es más propia de OLAP?
    - A. Agregar ventas por trimestre, región y producto
    - B. Registrar el cobro de una venta individual
    - C. Actualizar el domicilio de un cliente
    - D. Reservar un asiento en una transacción

## III. Desarrollo de sistemas

11. Una tabla tiene clave primaria compuesta por pedido y producto. El nombre del producto depende solo del identificador de producto. ¿Qué problema expresa esa dependencia?
    - A. Dependencia multivaluada
    - B. Dependencia parcial de la clave compuesta
    - C. Dependencia completa de la clave compuesta
    - D. Dependencia circular entre tablas
12. En una consulta agrupada por departamento, ¿qué cláusula filtra grupos con `COUNT(*) > 5`?
    - A. WHERE
    - B. ORDER BY
    - C. DISTINCT
    - D. HAVING
13. ¿Qué describe la sobrecarga de métodos en C#?
    - A. Una subclase reemplaza un método virtual con la misma firma.
    - B. Un método se ejecuta en más de un hilo.
    - C. Hay métodos del mismo nombre diferenciados por sus listas de parámetros.
    - D. Un método cambia de visibilidad durante la ejecución.
14. Al integrar un cambio en el repositorio, ¿qué acción encaja con la integración continua?
    - A. Ejecutar automáticamente compilación y pruebas ante cambios integrados.
    - B. Ejecutar pruebas solo de forma manual al final del proyecto.
    - C. Empaquetar código anualmente sin revisar sus dependencias.
    - D. Mantener ramas indefinidamente aisladas y fusionarlas al publicar.
15. ¿Qué elemento HTML resulta apropiado para un control que ejecuta una acción y debe recibir foco y activación desde teclado de forma nativa?
    - A. Un `div` con un evento de clic
    - B. Un `button`
    - C. Un `span` con estilo de botón
    - D. Un encabezado `h2`

## IV. Sistemas y comunicaciones

16. Para restaurar un sistema a partir de una copia completa semanal seguida de copias incrementales diarias, ¿qué conjunto necesitas?
    - A. Solo la copia incremental más reciente
    - B. La completa más reciente y exclusivamente el último incremental
    - C. Solo la copia completa
    - D. La última completa anterior al punto de recuperación y toda la cadena de incrementales hasta ese punto
17. ¿Qué protocolo permite a un cliente sincronizar y consultar carpetas almacenadas en un servidor de correo?
    - A. SMTP
    - B. SNMP
    - C. IMAP
    - D. NTP
18. ¿Qué protocolo de transporte ofrece un flujo de bytes ordenado y fiable, con control de conexión?
    - A. TCP
    - B. UDP
    - C. IP
    - D. ARP
19. ¿Qué representa un registro DNS AAAA?
    - A. Una dirección IPv4
    - B. Una dirección IPv6
    - C. Un servidor de correo
    - D. Un alias
20. ¿Qué protege TLS al usar HTTPS con validación correcta del certificado del servidor?
    - A. La disponibilidad del servidor frente a cualquier interrupción
    - B. Los archivos que guarda el servidor en disco
    - C. La integridad del código fuente antes de publicarlo
    - D. La confidencialidad e integridad del tráfico y la autenticación del servidor ante el cliente

## Minicasos

- **P1 · II + III.** Un sistema guarda `Pedido(id, cliente_id)` y `Linea(pedido_id, producto_id, cantidad)`. Escribe una consulta para obtener los pedidos con tres o más líneas. Explica qué restricción impide asociar una línea a un pedido inexistente.
- **P2 · II + IV.** Un puesto Windows puede abrir un servicio interno por su IP mediante la prueba aprobada por el equipo de sistemas, pero el nombre interno no resuelve. Propón dos comprobaciones de diagnóstico, explica qué resultado esperarías en cada una e indica cómo verificarías la resolución tras corregir la causa.

## Cómo se evaluará

- Registra aciertos, errores, blancos y puntuación directa por bloque. Como orientación interna, cuatro o cinco aciertos requieren confirmar las dudas, tres indican refuerzo dirigido y dos o menos indican prioridad inicial. Contrasta los aciertos con la confianza declarada.
- Cada minicaso se valora de 0 a 4 en dos criterios de 0 a 2. Para P1, consulta y razonamiento sobre integridad. Para P2, comprobaciones justificadas y verificación final. En cada criterio, 0 corresponde a resultado ausente o incorrecto, 1 a parcial y 2 a correcto y explicado.
- Tras responder, recibirás explicación de cada opción, un perfil por bloques, un registro de errores y un ajuste del plan. La comparación entre minicasos orienta la práctica de ambos itinerarios. La elección principal se confirmará más adelante con supuestos completos.
