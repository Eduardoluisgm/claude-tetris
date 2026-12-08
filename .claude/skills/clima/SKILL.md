---
name: clima
description: Consulta el clima actual y el pronóstico de Lima, Perú (por defecto) o de una ciudad dada. Úsala cuando el usuario pregunte por el clima, la temperatura o si va a llover, o cuando invoque /clima.
argument-hint: "[ciudad]"
allowed-tools: Bash(curl:*), PowerShell(curl.exe:*)
---

# Clima

Ciudad solicitada: `$ARGUMENTS`

Usa [wttr.in](https://wttr.in), que no requiere API key.

## Pasos

1. Si hay una ciudad, ponla en la URL cambiando los espacios por `+` (ej. `Buenos+Aires`). Si no hay, usa siempre `Lima,Peru`; no dejes la ruta vacía ni detectes la ubicación por IP.

2. Clima actual:

   ```bash
   curl -s --max-time 20 "https://wttr.in/<ciudad>?format=%l:+%C,+%t+(ST+%f),+humedad+%h,+viento+%w,+precipitacion+%p&lang=es&m"
   ```

3. Pronóstico de 3 días:

   ```bash
   curl -s --max-time 20 "https://wttr.in/<ciudad>?format=j1&lang=es&m"
   ```

   Del JSON usa `weather[]`: `date`, `maxtempC`, `mintempC` y el valor más alto de `hourly[].chanceofrain`. La zona que wttr.in usó está en `nearest_area[0]`.

En PowerShell usa `curl.exe` en lugar de `curl` (que es un alias de `Invoke-WebRequest`).

## Respuesta

Responde en español y de forma breve: ubicación, condición, temperatura, sensación térmica, humedad, viento y una línea por cada día del pronóstico.

Si `curl` falla o la respuesta no trae datos del clima, dilo claramente y no inventes valores.
