# Entregable — OpenSpec Sandbox

**Micro-tarea:** Validador de CUIL y CUIT

---

## 1. Evidencia — OpenSpec operativo

### Versión instalada

```bash
C:\> openspec --version
1.4.1
```

### Estructura `openspec/`

```powershell
PS> Get-ChildItem -Recurse openspec/

openspec/
├── changes/
│   └── archive/
└── specs/
```

### Estructura del proyecto

```
.
├── .cursor/
│   ├── commands/          # opsx-propose, opsx-apply, opsx-archive, opsx-explore, opsx-sync
│   └── skills/            # openspec-propose, openspec-apply-change, etc.
├── openspec/
│   ├── changes/
│   │   └── archive/
│   └── specs/
├── ENTREGA.md
└── README.md
```

---

## 2. Los 3 Pilares

### Pilar 1 — Herramienta

**¿Cuál eliges?** Cursor

**¿Por qué esta y no otra?**

Estoy utilizando Cursor porque lo tengo pago por la empresa y quiero que, además de escribir la función, me la deje documentada en un archivo para poder utilizarla en mis proyectos; por eso también pido tests de comprobación. Para esta tarea tan acotada también podría bastar el modo autocompletado, dado que la lógica es bastante básica.

---

### Pilar 2 — Contexto

**¿Qué información estás aportando?**

- Lenguaje: C# 12, .NET Core 8
- Objetivo: función que valide números de CUIT/CUIL argentinos
- Formato esperado: 11 dígitos numéricos (pueden incluir guiones)
- Restricción: sin librerías externas; validación implementada manualmente

**¿Hay algo del contexto que has decidido omitir conscientemente?**

- Por el momento no tengo `AGENTS.md`
- No hay archivos de referencia en el repo para que el modelo los revise
- No pedí verificación del dígito verificador según el algoritmo oficial

---

### Pilar 3 — Prompt

**¿Cómo lo estructuras?**

| Sección | Contenido |
|---------|-----------|
| **1. Contexto / rol** | "Estás trabajando en una función .NET Core 8 (C#)." |
| **2. Objetivo / tarea** | "Implementa un validador de números de CUIT/CUIL argentinos." |
| **3. Criterios de éxito** | Sabes que terminaste cuando: (a) pasa los 3 tests de comprobación para CUIL de hombres y mujeres y CUIT de empresas; (b) no introduce nuevas dependencias. |
| **4. Restricciones** | No usar librerías externas. Validación manual. |
| **5. Recursos** | *(sin recursos adicionales)* |
| **6. Formato de salida** | Función que devuelva si el CUIL/CUIT es válido, con un objeto que contenga: `CUIL/CUIT: xx-xxxxxxxx-x`, `Valido: true/false`, `Motivo error:` |
| **7. Clarificación** | "Si tienes dudas sobre el shape del payload, pregunta antes de implementar." |

<details>
<summary>Prompt final</summary>

```
Estás trabajando en una función .NET Core 8 (C#).

Implementa un validador de números de CUIT/CUIL argentinos.

Sabes que terminaste cuando:
- El endpoint pasa los 3 tests de comprobación para CUIL de hombres y mujeres y CUIT de empresas.
- No introduce nuevas dependencias.

Restricciones:
- No se deben utilizar librerías externas.
- La validación debe implementarse manualmente.

Genera una función que en la salida devuelva si el CUIL/CUIT es válido o no, con un objeto que contenga:
- CUIL/CUIT: xx-xxxxxxxx-x
- Valido: true/false
- Motivo error:

Si tienes dudas sobre el shape del payload, pregunta antes de implementar.
```

</details>

---

### Resultado

| Pregunta | Respuesta |
|----------|-----------|
| ¿Funcionó a la primera o tuviste que iterar? | Funcionó a la primera |
| Una mejora si lo volvieras a hacer | Buscaría la función oficial para validar el dígito verificador |

---

## 3. Observaciones de la exploración

> Completa con tus 3 observaciones tras recorrer `openspec/` y la documentación del framework.

1. Al iniciar OpenSpec se genera una carpeta que contiene los comandos en formato .md, project.md no se creó porque OpenSpec ya no lo usa por defecto.
2. Esos comandos vienen desde las SKILLS que contienen el paso a paso de cómo se debe hacer por ej. la exploración.
3. Ya crea la carpeta openspec donde va a archivar los cambios y donde va a contener las spec que se vayan planteando.
