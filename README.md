# openspec-beads-implement

Skill para integrar OpenSpec y Beads durante la implementación de cambios.

## Qué hace

Esta skill permite trabajar con ambos sistemas simultáneamente:

- **Beads**: Tracking del progreso de implementación
- **OpenSpec**: Mantiene las tasks actualizadas automáticamente

## Requisitos

- OpenSpec CLI instalado
- Beads inicializado en el proyecto (`bd init`)
- Skill `openspec-to-beads` (para crear los beads desde specs)

## Uso

### 1. Pre-requisito: Crear beads desde specs

Primero, asegúrate de tener los beads creados desde OpenSpec:

```bash
# Ejecutar la skill openspec-to-beads
```

Esto crea issues en Beads con labels `spec:<change-name>`.

### 2. Iniciar implementación

```bash
openspec apply <change-name>
```

La skill detectará que hay beads y ofrecerá usarlos para tracking.

### 3. Durante la implementación

La skill automáticamente:

1. Busca beads con label `spec:<change>`
2. Actualiza el issue a `in_progress`
3. Implementa el cambio
4. Cierra el issue en Beads
5. Marca la task como completada en OpenSpec

### 4. Al finalizar

```bash
bd sync  # Sincronizar beads con git
```

## Workflow Completo

```
┌─────────────────────┐
│  1. openspec-to-beads  │  (crear beads desde specs)
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  2. openspec-apply  │  (iniciar implementación)
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  3. Beads + OpenSpec │  (trabajo simultáneo)
│     se sincronizan   │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  4. openspec-archive │  (archivar cambio)
└─────────────────────┘
```

## Instalación

Copia esta skill en tu directorio de skills:

```bash
# En tu proyecto opencode
cp -r /path/to/openspec-beads-implement .agents/skills/
```

O clona directamente en `.agents/skills/`:

```bash
git clone git@github.com:ricbermo/openspec-beads-implement.git .agents/skills/openspec-beads-implement
```

## Vinculación

Los beads se vinculan con OpenSpec mediante:

- **Label**: `spec:<change-name>`
- **Prefijo en título**: `[<change-name>]`

Ejemplo:

```bash
bd create "[add-auth] Implementar login API" --labels "spec:add-auth"
```

## Errores Comunes

### "No se encontraron beads"

```bash
⚠️  No se encontraron beads con label spec:<change>
Ejecuta primero: Skill openspec-to-beads
```

### "Beads no inicializado"

```bash
⚠️  Beads no está inicializado
Ejecuta: bd init --prefix <project>
```

## Ver También

- [openspec-to-beads](https://github.com/ricbermo/openspec-to-beads) - Crear beads desde specs
- [openspec-apply-change](https://github.com/ricbermo/openspec-apply-change) - Implementación sin beads
