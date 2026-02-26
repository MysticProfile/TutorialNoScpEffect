# TutorialNoScpEffect

Plugin para **SCP: Secret Laboratory** (EXILED/LabAPI) que previene que el rol Tutorial reciba efectos de SCP.

## Funcionalidad

- Bloquea efectos de SCP-173 (observers) en Tutorial.
- Previene que SCP-096 tenga targets en Tutorial.
- Evita que el Tutorial sea afectado por mecánicas de SCPs.
- Compatible con EXILED y LabAPI.

## Configuración

| Opción | Descripción | Default |
|--------|-------------|---------|
| `IsEnabled` | Activa/desactiva el plugin | `true` |
| `Debug` | Muestra logs de depuración | `false` |

## Compilación

```bash
dotnet build .\TutorialNoScpEffect\TutorialNoScpEffect.csproj -c EXILED
```

## Instalación

Copiar `TutorialNoScpEffect-EXILED.dll` a `EXILED/Plugins/` y reiniciar el servidor.
