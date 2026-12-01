# COSTASUR RAIL — Arquitectura online

## Objetivo

Convertir el prototipo Málaga–Fuengirola 3D en un mundo compartido, accesible desde navegador móvil y ordenador, sin exigir la descarga completa de Andalucía.

## Principio técnico

El dispositivo renderiza los gráficos localmente. Los servidores sincronizan el estado del mundo y los jugadores. Los escenarios, modelos, texturas y sonidos se descargan por paquetes desde un CDN y pueden conservarse en caché.

Esto evita transmitir vídeo continuamente y reduce la dependencia de una conexión de baja latencia extrema.

## Componentes

1. **Cliente 3D (Three.js):** cámara, controles, físicas locales, interfaz, audio y representación gráfica.
2. **API de cuentas:** registro, inicio de sesión, perfiles, permisos y recuperación de cuenta.
3. **Servidor de simulación en tiempo real:** salas/instancias por zona, posiciones, estados de jugadores, vehículos y eventos. El servidor valida las acciones importantes.
4. **Base de datos persistente:** perfiles, progreso, inventario, trabajos y estado persistente permitido.
5. **CDN de contenido:** paquetes versionados de mapas, modelos, texturas, sonidos y datos de sectores.
6. **Servicio de presencia y chat:** amigos, grupos, mensajes y estado online.

## Carga por sectores

- El cliente descarga primero el paquete mínimo de inicio.
- Al acercarse al límite de una zona, solicita el siguiente sector.
- Los sectores cercanos se mantienen cargados; los lejanos se liberan de memoria.
- Cada paquete tiene versión, tamaño y hash para verificar integridad y permitir actualizaciones incrementales.
- El cliente conserva una caché local y vuelve a descargar solo los paquetes que hayan cambiado.

La descarga progresiva no significa que el servidor envíe cada polígono en tiempo real: el contenido gráfico se entrega como archivos optimizados; por la conexión de juego viajan principalmente datos de estado.

## Mundo multijugador

- Separar el mundo en zonas y salas con capacidad limitada, ampliable según pruebas.
- Sincronizar solo entidades cercanas o relevantes para cada jugador (*interest management*).
- El servidor es autoridad para dinero, inventario, propiedad, horarios y resultados de actividades.
- Para movimiento, usar interpolación y predicción local con corrección del servidor.
- Los trenes y autobuses tienen estado compartido: ruta, posición, velocidad, puertas, ocupación y horario.
- Una transición entre sectores conserva la sesión y evita cargar el mundo entero.

## Orden de desarrollo

### Fase 1 — Cliente preparado
- Pantalla de inicio y estado de conexión honesto.
- Configuración de red desacoplada de la escena 3D.
- Identificador de sesión y manejo de desconexión/reintento (cuando exista backend).
- Optimización móvil y carga de recursos.

### Fase 2 — Prueba online pequeña
- API y autenticación.
- Una sala de prueba con pocos jugadores.
- Sincronización de posición y orientación.
- Indicador de latencia y reconexión.

### Fase 3 — Primer sector persistente
- Estación/entorno inicial.
- Descarga de paquetes por sector.
- Jugadores visibles entre sí.
- Persistencia básica de perfil.

### Fase 4 — Transporte
- Tren C-1 como entidad sincronizada.
- Subir, bajar y viajar como pasajero.
- Después, conducción y operación de autobuses y otros vehículos.

### Fase 5 — Mundo Costa del Sol
- Ampliación geográfica por sectores.
- Actividades, trabajos, economía, viviendas y eventos.

## Requisitos antes de producción

- Servidor dedicado o servicio gestionado; GitHub Pages solo aloja los archivos estáticos del cliente.
- HTTPS y WebSocket seguro (WSS).
- Validación del lado del servidor y protección contra manipulación del cliente.
- Límites de frecuencia, moderación y herramientas de reporte.
- Pruebas reales de consumo de datos, memoria, batería y rendimiento en iPhone y Android.

## Estado actual

El repositorio contiene un prototipo 3D local. La pantalla de entrada informa que el multijugador está en desarrollo. Todavía no hay cuentas, backend, servidor de partidas, sincronización de jugadores ni streaming de sectores implementados.
