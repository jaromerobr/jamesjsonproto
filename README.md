Análisis de Resultados
Completa esta tabla después de ejecutar npm test:

| Formato | Tamaño Promedio | Observaciones |
|---------|-----------------|---------------|
| JSON    |  66.00 bytes       | [Fácil de leer y usar, ideal para compartir datos entre sistemas.] |
| Protobuf|  35.00 bytes       | [Más rápido y ligero, pero necesita herramientas para usarse.] |
Preguntas
¿Cuál formato es más compacto? ¿Por cuánto?

Protobuf es 46.97% mas compacto


¿Por qué Protobuf es más pequeño que JSON?

Porque usa un formato binario estructurado, en lugar de texto plano. Esto elimina etiquetas redundantes y reduce el tamaño de los datos.


¿Cuándo usarías JSON?

Cuando se necesite simplicidad y facilidad de lectura


¿Cuándo usarías Protobuf?

Cuando se requiera alto rendimiento, menor consumo de ancho de banda o comunicación entre servicios distribuidos