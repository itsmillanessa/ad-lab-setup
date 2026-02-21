# Analisis del servidor OpenClaw en nova.itsmillan.com

Fecha del analisis: 2026-02-21

## Que es OpenClaw

OpenClaw (https://openclaw.ai/) es un asistente de IA autonomo open-source desarrollado por
Peter Steinberger. Funciona como un agente que se conecta a modelos de lenguaje (Claude, GPT,
DeepSeek, Ollama, etc.) y se opera a traves de plataformas de mensajeria como Telegram,
Discord, WhatsApp, Signal, Slack y mas.

## Infraestructura detectada

| Componente         | Detalle                                           |
|--------------------|---------------------------------------------------|
| Web Server         | nginx/1.24.0 (Ubuntu)                             |
| Reverse Proxy      | Envoy (~117-120ms upstream service time)           |
| TLS                | TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519        |
| Certificado SSL    | Wildcard *.itsmillan.com + SAN nova.itsmillan.com |
| Puerto gateway     | 18789 (default), expuesto via nginx en 443        |
| Protocolo          | HTTPS + WebSocket (wss://)                        |

## OpenClaw Control UI

La interfaz web es una SPA (Single Page Application) construida con Lit Web Components:

- Custom element: `<openclaw-app>`
- Bundle JS: ~568KB minificado (assets/index-DxcZKedA.js)
- CSS: assets/index-C3ge7plv.css
- Temas: dark / light / system
- Layout: Panel dividido configurable (ratio 40-70%)
- Chat: Modo focus, visualizacion de "thinking" del modelo
- Soporte i18n (internacionalizacion)

## Conexion Gateway

El Control UI se conecta al gateway OpenClaw por WebSocket:

```
wss://nova.itsmillan.com
```

Protocolo personalizado con:
- Handshake `hello` con autenticacion (Bearer token / password)
- Event streaming con deteccion de gaps en secuencia
- Reconexion automatica
- Client name: `openclaw-control-ui`
- Modo: `webchat`

## Headers de seguridad

```
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'; script-src 'self';
  connect-src 'self' ws: wss:; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Cache-Control: no-cache
```

Configuracion solida: CSP restrictivo, sin iframes, sin content-type sniffing,
sin referrer leaks.

## Canales de mensajeria soportados

El bundle JS muestra integraciones con:
- Telegram
- Discord
- Slack
- WhatsApp
- Signal
- Nostr (con perfiles y gestion de cuentas)
- Y otros (LINE, Matrix, IRC, iMessage, Google Chat, etc.)

## Funcionalidades detectadas

- **Agents**: Gestion de multiples agentes con modelos, identidades y workspaces configurables
- **Skills/Plugins**: Sistema de habilidades instalables con permisos y auto-allow
- **Memory**: Archivos de memoria persistente en formato Markdown
- **Browser automation**: Control de navegador web integrado
- **Cron/Scheduling**: Wakeups programados y ejecuciones recurrentes de agentes
- **Model providers**: Soporte multi-proveedor (Anthropic, OpenAI, OpenRouter, Bedrock, Ollama, etc.)
- **Usage tracking**: Monitoreo de tokens consumidos, costos por sesion/mensaje, uso de herramientas
- **Sessions**: Gestion de multiples sesiones con filtros avanzados
- **Tool usage**: Tracking de llamadas a herramientas y herramientas unicas utilizadas

## Recomendaciones de seguridad

1. **Autenticacion**: Verificar que AUTH_PASSWORD este configurado en el gateway.
2. **Bind mode**: Usar modo `loopback` (127.0.0.1) + nginx como reverse proxy.
   Si esta en modo `lan` (0.0.0.0), cualquier dispositivo en la red puede acceder.
3. **Security Groups AWS**: Solo exponer puertos 80/443 al publico. El puerto 18789
   no debe estar abierto directamente al internet.
4. **API Keys**: Las claves de proveedores de IA se almacenan en la config del gateway.
   Restringir acceso SSH a la EC2.
5. **Actualizaciones**: Mantener OpenClaw actualizado para parches de seguridad.
6. **Logs**: Monitorear los logs del gateway (`openclaw gateway logs`) para actividad
   sospechosa.
