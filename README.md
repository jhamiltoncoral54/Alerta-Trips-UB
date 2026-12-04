# Alerta de trips por placa — finca UB

Aplicativo web (un solo archivo `index.html`) de semáforo y alerta de riesgo de trips en clavel para la finca UB.

## Qué hace
- Se ingresa el número de individuos por **placa externa**, **placa interna** o ambas.
- Muestra un semáforo de riesgo:
  - Placa externa: verde ≤ 5 · amarillo > 5 a 6 · rojo > 6 ind/placa
  - Placa interna: verde ≤ 2,5 · amarillo > 2,5 a 3 · rojo > 3 ind/placa
- Busca las 12 semanas más parecidas del histórico 2025–2026 y muestra el trips en brote y en flor 1, 2, 3 y 4 semanas después, con la probabilidad de presión alta (sobre el percentil 75 de UB).

## Datos
Datos semanales 2025 (sem 1–52) y 2026 (sem 1–47). Las semanas sin lectura de placa (incluidos los ceros de placa externa) se estimaron con interpolación + MICE; en la tabla aparecen con `*`.

## Uso
Abrir `index.html` en cualquier navegador. Para publicarlo en línea: Settings → Pages → Deploy from branch `main` / root.
