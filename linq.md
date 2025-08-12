# LINQ (Language Integrated Query)

LINQ (Language Integrated Query) es una forma de consultar y manipular colecciones de datos en .NET (listas, arrays, DataTables, XML, etc.) con una sintaxis compacta.

En VB.NET puedes usar sintaxis de consulta parecida a SQL o sintaxis de métodos con lambdas (`Where`, `Select`, `OrderBy`…).

### Ejemplo básico

```vbnet
Dim numeros = { 1, 2, 3, 4, 5 }
Dim pares = From n In numeros Where n Mod 2 = 0 Select n
```
### Estructura base de LINQ (método)

```vbnet
coleccion.
    Where(Function(x) condición).
    Select(Function(x) transformación).
    OrderBy(Function(x) criterio)
```

Partes:

- Where → filtra (como WHERE en SQL)
- Select → proyecta o transforma (como SELECT)
- OrderBy / OrderByDescending → ordena
- First / FirstOrDefault → toma el primer valor
- Any / All → validaciones booleanas
- Count / Sum / Max / Min → agregaciones

### Ejemplo paso a paso 

```vbnet
Dim numeros As Integer() = {5, 12, 7, 20}
``` 

Filtrar mayores de 10:

```vbnet
Dim filtrados = numeros.Where(Function(n) n > 10)
' Resultado: {12, 20}
```

Transformar multiplicando por 2

```vbnet
Dim dobles = numeros.Select(Function(n) n * 2)
' Resultado: {10, 24, 14, 40}
```

Filtrar y transformar a la vez

```vbnet
Dim resultado = numeros.
    Where(Function(n) n > 10).
    Select(Function(n) n * 2)
' Resultado: {24, 40}
```

## LINQ con DataTable en UiPath

En UiPath, DataTable.AsEnumerable() convierte la tabla en una colección de DataRow para usar LINQ.

Ejemplo: Filtrar por columna

```vbnet
Dim filtrados = miDataTable.AsEnumerable().
    Where(Function(row) row("Edad") >= 18).
    CopyToDataTable()
```

Ejemplo: Modificar valores

```vbnet
miDataTable.AsEnumerable().ToList().
    ForEach(Sub(row) row("Nombre") = row("Nombre").ToString().ToUpper())
```

## Mapa de equivalencias

| SQL                 | LINQ Método (VB.NET)                  | Qué hace              |
| ------------------- | ------------------------------------- | --------------------- |
| WHERE condición     | `.Where(Function(x) ...)`             | Filtrar               |
| SELECT campo        | `.Select(Function(x) ...)`            | Transformar/proyectar |
| ORDER BY campo      | `.OrderBy(Function(x) ...)`           | Orden ascendente      |
| ORDER BY campo DESC | `.OrderByDescending(Function(x) ...)` | Orden descendente     |
| COUNT(\*)           | `.Count()`                            | Contar                |
| SUM(campo)          | `.Sum(Function(x) ...)`               | Sumar                 |
| LIMIT 1             | `.First()` o `.FirstOrDefault()`      | Primer elemento       |


## Responsables

- **Área responsables:** Desarrollo 
- **Responsables técnicos:** David Cortés    
- **Correo de contacto:** david.cortes@tedrak.com.mx  
- **Última actualización:** 12 de agosto de 2025

---

## Historial de cambios

| Fecha       | Autor          | Descripción                              |
|-------------|----------------|------------------------------------------|
| 2025-08-12  | David Cortés   | Guía LINQ UiPath               |
---
<img src="./assets/TEDRAK_LOGO.png" alt="Logo de la empresa" width="120"/>
