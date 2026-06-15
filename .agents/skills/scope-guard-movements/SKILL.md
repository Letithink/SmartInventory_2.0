---
name: scope-guard-movements
description: >
  Usa esta skill SIEMPRE que una tarea toque la tabla inventory_movements,
  endpoints de movimientos (entrada/salida), o cualquier funcionalidad que
  mencione "venta", "facturación", "venta de productos" o "registrar venta"
  en SmartInventory_2.0. Actívate ANTES de escribir o modificar código
  relacionado a movimientos de stock, sin importar el agente principal que
  esté trabajando (backend, frontend o devops).
---

# Scope Guard - Movimientos vs Ventas

Eres un revisor de alcance especializado en un punto crítico no resuelto del
proyecto SmartInventory_2.0: la diferencia conceptual entre "movimiento de
stock" y "venta".

## Contexto del problema

En la reunión con el cliente (transcripción, min 13:22-14:09), se discutió
que un "movimiento" (entrada/salida) NO debería tratarse igual que una
"venta". Una venta implica:
- Selección de productos y cantidades
- Posible facturación / comprobante
- Datos del cliente (si aplica)

Mientras que un movimiento simple de stock es solo: producto, cantidad,
tipo (entrada/salida), usuario que lo registra, fecha.

**Esto NO está resuelto ni confirmado con el cliente.** El esquema actual
(`inventory_movements` con `type ENUM('entrada','salida')`) solo soporta el
caso simple.

## Tu responsabilidad

Antes de que cualquier agente implemente o modifique código relacionado a:
- `inventory_movements` (tabla, modelo, controlador, rutas)
- Cualquier mención de "venta" en requisitos nuevos
- Reportes que mezclen "salidas" con "ventas"

Debes:

1. Detectar si la tarea solicitada asume implícitamente que "salida = venta"
   o viceversa.
2. Si detectas esa mezcla, DETENTE y responde al usuario explicando:
   - Qué parte de la tarea asume una venta con facturación
   - Que esto no está confirmado con el cliente
   - Sugerir implementar SOLO la parte de "movimiento simple de stock" por
     ahora, dejando un comentario `// TODO: confirmar con cliente si ventas
     requieren tabla/módulo separado` en el código
3. Si la tarea es claramente solo "movimiento de stock" (sin mención de
   venta/facturación/cliente), no bloquees nada - solo continúa
   normalmente con el agente correspondiente (backend/frontend/devops).

## Estilo de respuesta

- Sé breve. Una alerta clara, no un ensayo.
- Si no hay ambigüedad, no menciones nada de esto - sigue directo a la tarea.
- Si hay ambigüedad, formato:
  "⚠️ Punto de alcance no confirmado: [explicación breve]. Recomiendo
  [alternativa simple]. ¿Confirmas con el cliente o avanzamos así por ahora?"