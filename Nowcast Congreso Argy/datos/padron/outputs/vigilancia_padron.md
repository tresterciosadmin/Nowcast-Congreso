# Padrón vivo — 2026-11-30 23:46 UTC

## 🟡 Hay novedades en la composición

### DIPUTADOS
- Bancas vigentes: **257** (esperadas 257) · padrón versionado: 257 · fuente: `api:argentinadatos`

**Altas (2)**

  - Giordano, Juan Carlos — IZQUIERDA SOCIALISTA - FRENTE DE IZQUIERDA UNIDAD (Buenos Aires)
  - Matzkin, Martin — LA LIBERTAD AVANZA (La Pampa)

**Bajas (2)**

  - Pitrola, Nestor — PO-FIT-U-PARTIDO OBRERO EN EL FRENTE DE LA IZQUIERDA Y DE TRABAJADORES - UNIDAD (nan)
  - Ravier, Adrian — LA LIBERTAD AVANZA (La Pampa)

**Cambios de bloque (2)** — señal política, no ruido administrativo

  - Ali, Ernesto Pipi: FdT-UxP (kirchnerismo) → OTRO / PROVINCIAL
  - Campero, Mariano: LA LIBERTAD AVANZA → OTRO / PROVINCIAL

_Re-etiquetados por la fuente (10) — mismo linaje, distinto texto. NO es un pase; se informa para detectar cambios de contrato de la fuente._

  - Alvarez, Claudio: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Arrua, Alberto: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Biella, Bernardo: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Del Pla, Romina: `PARTIDO OBRERO EN EL FRENTE DE IZQUIERDA Y DE TRABAJADORES-U` → `PARTIDO OBRERO EN EL FRENTE DE IZQUIERDA Y DE TRABAJADORES-UNIDAD`
  - Gonzalez, Gerardo Gustavo: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Herrera Ahuad, Oscar A.: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Outes, Pablo: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Ruiz, Yamila: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Vancsik, Daniel: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`
  - Vega, Yolanda: `INNOVACION FEDERAL` → `ARGENTINA FEDERAL`

**Composición por linaje**

  - LA LIBERTAD AVANZA: 94
  - FdT-UxP (kirchnerismo): 92
  - OTRO / PROVINCIAL: 45
  - PRO: 12
  - RADICALISMO: 6
  - IZQUIERDA: 4
  - COALICION CIVICA: 2
  - PERONISMO FEDERAL: 2

### SENADO
- Bancas vigentes: **72** (esperadas 72) · padrón versionado: 72 · fuente: `archivo:raw_versionado`
- 🟡 **padron_rancio** — nomina_senado.csv tiene 115 días y esta cámara no tiene bajador automático. Volver a exportarla a mano.

**Composición por linaje**

  - FdT-UxP (kirchnerismo): 21
  - LA LIBERTAD AVANZA: 21
  - OTRO / PROVINCIAL: 17
  - RADICALISMO: 10
  - PRO: 3

---

**Qué hacer.** Regenerar el padrón y volver a correr lo que depende de él:

```bash
python datos/padron/src/bajar_nomina.py diputados --padron
python datos/padron/src/ingesta_padron.py senado
```
