# Guía de Expresiones regulares para UiPath

Las expresiones regulares (Regex) son solo una forma compacta de decir:

**“Quiero buscar un patrón específico en un texto, sin importar el texto exacto”.**

En UiPath, VB.NET o C#, las regex sirven para buscar, validar o extraer información de cadenas, como:

- Correos electrónicos
- Números de teléfono
- Fechas
- Códigos de factura

Todo lo que siga un patrón repetitivo

## Concepto básico

Una expresión regular es como una plantilla de búsqueda.
Por ejemplo:

El texto `"hola"` solo encontrará la palabra exacta `"hola"`.

La regex `h.la` encontrará: `"hola"`, `"hila"`, `"hula"` (porque el `.` significa “cualquier carácter”).

## Símbolos más comunes

| Símbolo / Patrón | Significado | Ejemplo de patrón | Coincide con |
|------------------|-------------|-------------------|--------------|
| `.`              | Cualquier carácter (excepto salto de línea) | `c.s` | `cas`, `cos`, `c9s` |
| `\d`             | Dígito (0-9) | `\d\d` | `12`, `99`, `05` |
| `\w`             | Letra, número o guion bajo `_` | `\w\w` | `ab`, `x9`, `A_` |
| `\s`             | Espacio en blanco | `hola\smundo` | `hola mundo` |
| `+`              | Uno o más repetidos | `\d+` | `5`, `123`, `009` |
| `*`              | Cero o más repetidos | `\d*` | ``, `7`, `2025` |
| `?`              | Cero o uno | `colou?r` | `color`, `colour` |
| `{n}`            | Exactamente n veces | `\d{4}` | `2025`, `1999` |
| `{n,m}`          | Entre n y m veces | `\d{2,4}` | `12`, `202`, `2025` |
| `^`              | Inicio de línea | `^Hola` | Solo si empieza con `Hola` |
| `$`              | Fin de línea | `mundo$` | Solo si termina con `mundo` |
| `[abc]`          | Uno de los caracteres listados | `[Hh]ola` | `Hola`, `hola` |
| `[^abc]`         | Cualquier carácter excepto los listados | `[^0-9]` | Letras, símbolos, no números |
| `|`              | O (alternativa) | `perro|gato` | `perro`, `gato` |
| `()`             | Agrupar | `(ab)+` | `ab`, `abab`, `ababab` |


## Responsables

- **Área responsables:** Desarrollo 
- **Responsables técnicos:** David Cortés    
- **Correo de contacto:** david.cortes@tedrak.com.mx  
- **Última actualización:** 12 de agosto de 2025

---

## Historial de cambios

| Fecha       | Autor          | Descripción                              |
|-------------|----------------|------------------------------------------|
| 2025-08-12  | David Cortés   | Guía de Regex para UiPath               |
---
<img src="./assets/TEDRAK_LOGO.png" alt="Logo de la empresa" width="120"/>