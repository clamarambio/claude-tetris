---
name: clima-talagante
description: Obtiene el clima de hoy en Talagante, Chile (temperatura actual, máxima, mínima, lluvia, viento, índice UV). Úsala siempre que el usuario pregunte por el clima, el tiempo, la temperatura, si va a llover o si necesita abrigo hoy, y mencione Talagante o no indique otra ciudad.
---

# Clima del día en Talagante

Consulta Open-Meteo (gratis, sin API key) con la herramienta Bash:

```bash
curl -sS --fail --max-time 15 "https://api.open-meteo.com/v1/forecast?latitude=-33.6647&longitude=-70.9309&current=temperature_2m,apparent_temperature,relative_humidity_2m,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,precipitation_sum,wind_speed_10m_max,uv_index_max&timezone=America%2FSantiago&forecast_days=1"
```

## Códigos `weather_code` (WMO)

0 despejado · 1 mayormente despejado · 2 parcialmente nublado · 3 nublado · 45/48 niebla · 51-57 llovizna · 61-67 lluvia · 71-77 nieve · 80-82 chubascos · 85/86 chubascos de nieve · 95-99 tormenta

## Respuesta

Responde en español, breve, con este formato:

**Talagante, <fecha>** — <condición del día>
- Ahora: X °C (sensación Y °C), humedad Z %, viento V km/h
- Mín / Máx: A °C / B °C
- Lluvia: P % (N mm)
- Viento máx: W km/h · UV máx: U

Cierra con una sola línea de recomendación práctica (abrigo, paraguas, protector solar) según los datos.

Si la consulta falla, informa el error. No inventes ni estimes datos del clima.
