---
name: openspec-beads-implement
description: Integra OpenSpec y Beads durante implementación. Trabaja issues de Beads y actualiza tareas de OpenSpec automáticamente. Activa cuando el usuario quiere implementar un cambio usando beads como tracker.
---

# OpenSpec + Beads Implementation Skill

Esta skill integra ambos sistemas durante la implementación: usa Beads para tracking de trabajo y actualiza OpenSpec automáticamente.

## Cuándo Activar

- Usuario ejecuta `openspec apply <change>` Y hay beads inicializado
- Usuario dice "implementa esto con beads", "trabaja en <change>"
- Usuario pregunta cómo trabajar con ambos sistemas

## Flujo Principal

### 1. Seleccionar Change

```bash
openspec status --change "<name>" --json
```

Igual que openspec-apply-change.

### 2. Vincular con Beads

```bash
bd list --labels "spec:<change>" --json
```

**Si no existen issues**:

- Ejecutar openspec-to-beads primero: `Skill: openspec-to-beads`
- O avisar al usuario que no hay beads para este change

### 3. Loop de Implementación

Para cada task de OpenSpec:

1. **Encontrar bead equivalente**
   - Buscar por título que contenga el texto de la task
   - Usar label `spec:<change>` para filtrar

2. **Actualizar estado en Beads**

   ```bash
   bd update <bead-id> --status in_progress
   ```

3. **Implementar** el cambio

4. **Cerrar bead**

   ```bash
   bd close <bead-id> --reason "Completed: <task-text>"
   ```

5. **Actualizar OpenSpec**
   - En tasks.md: `- [ ]` → `- [x]`

### 4. Mostrar Progreso

```
## Implementando: <change>

Beads: <in_progress>/<total> | OpenSpec: <complete>/<total>
```

## Comandos Clave

### Buscar Issues por Spec

```bash
bd list --labels "spec:<change>" --json
```

### Ver Detalles de Issue

```bash
bd show <id> --json
```

### Actualizar Estado

```bash
bd update <id> --status in_progress
bd update <id> --status open
```

### Cerrar Issue

```bash
bd close <id> --reason "Completed: <desc>"
```

## Errores Comunes

**No hay beads para este change:**

```
⚠️  No se encontraron beads con label spec:<change>
Ejecuta primero: Skill openspec-to-beads
```

**Beads no inicializado:**

```
⚠️  Beads no está inicializado
Ejecuta: bd init --prefix <project>
```

**Issue bloqueado:**

```
⚠️  Issue <id> está bloqueado por: <blocking-id>
Usa: bd show <id> para ver detalles
```

## Sincronización

Al completar todas las tasks:

- Beads issues deben estar "closed"
- OpenSpec tasks.md debe tener `- [x]` en todas

Recomendar al usuario:

```bash
bd sync  # Sincronizar beads con git
```

## Integración con Otras Skills

- **openspec-to-beads**: Crea los beads desde specs (pre-implementación)
- **openspec-apply-change**: Flujo sin beads (fallback)
- **openspec-archive-change**: Archiva cambio completado

## Ejemplo de Output

```
## Implementando: add-auth

Beads: 2/5 | OpenSpec: 2/5

▶ Trabajando en: bead-123 "add-auth: Implementar login API"
✓ Completado

▶ Trabajando en: bead-124 "add-auth: Crear componente Login"
✓ Completado

Quedan 3 tasks...
```
