# Heretic Stars Bot

Bot de Discord para manejar el sistema de estrellas de Heretic Corporation.

## Sistema incluido

- Scrims regulares de lunes a viernes.
- Cada participación = 1 estrella.
- 5 estrellas semanales = apto para Scrim de Paga del sábado.
- Las 5 estrellas semanales no se descuentan.
- Los beneficios mensuales sí descuentan estrellas.
- Ruleta Heretic limitada a 2 equipos por mes.
- Reset semanal y mensual.

## Requisitos

- Node.js reciente.
- Un bot creado en Discord Developer Portal.
- Permiso para invitar el bot al servidor.

## Instalación

```bash
npm install
```

Copia el archivo `.env.example` y renómbralo a `.env`.

```bash
cp .env.example .env
```

Completa estos valores:

```env
DISCORD_TOKEN=token_del_bot
CLIENT_ID=id_de_la_aplicacion
GUILD_ID=id_del_servidor
STAFF_ROLE_ID=id_del_rol_staff_opcional
TABLE_CHANNEL_ID=id_del_canal_tabla_opcional
LOG_CHANNEL_ID=id_del_canal_logs_opcional
```

## Registrar comandos

```bash
npm run deploy
```

## Encender el bot

```bash
npm start
```

## Comandos

### Staff

```txt
/registrar-equipo nombre logo representante
/agregar-estrellas equipo cantidad motivo
/restar-estrellas equipo cantidad motivo
/canjear equipo beneficio
/reset-semanal
/reset-mensual
```

### Público

```txt
/tabla-estrellas
/equipo nombre
```

## Beneficios configurados

| Estrellas | Beneficio |
|---:|---|
| 8 | Prioridad de cupo en Scrims Regulares por 1 semana |
| 12 | Rol exclusivo en Discord por 15 días |
| 15 | Prioridad de cupo para la próxima Scrim de Paga |
| 25 | Cupo directo a torneo con premio de +100 USD |
| 35 | Acceso a la Ruleta Heretic |

## Nota sobre los logos en tabla

Discord no permite poner un logo diferente en cada fila de un embed normal. Esta versión guarda el logo y lo muestra en `/equipo`.

La fase 2 puede generar una imagen tipo leaderboard con logos de todos los equipos y publicarla automáticamente en el canal de tabla.
"# LOGI_BOT" 
"# LOGI_BOT" 
