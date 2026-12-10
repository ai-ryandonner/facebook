# Feed de listings · Donner & Asociados → Meta Commerce Manager

Catálogo de propiedades (home_listings) de Donner & Asociados, generado automáticamente cada
madrugada (≈ 3:00 am, hora de Puerto Vallarta) a partir de Zoho CRM: listings con estatus ACTIVE
de los layouts IN-HOUSE LISTING (sin pocket listings) y DEVELOPMENTS.

| Archivo | Uso |
|---|---|
| `catalogo_facebook.xml` | Feed en el formato `<listings><listing>` de Meta (el que exige Commerce Manager). |
| `catalogo_facebook.csv` | Mismo contenido en CSV (42 columnas con los encabezados oficiales de Meta). |

**URL para Commerce Manager (fuente de datos programada):**
`https://raw.githubusercontent.com/ai-ryandonner/facebook/main/catalogo_facebook.xml`

Los registros con campos obligatorios faltantes (foto pública, URL, coordenadas o precio) van incluidos;
Meta los rechaza uno por uno hasta que se completen en el CRM. El detalle por listing está en la hoja
de control (Zoho Sheet "Catálogo Facebook") y en el artefacto privado de datos de trabajo.

No editar a mano: cada noche la tarea programada sobrescribe estos archivos.
