# Guía de Sintaxis — VB.NET y C# para UiPath

## 1. Variables y Tipos de Datos

En UiPath puedes declarar variables directamente desde el panel de variables, pero si escribes código en Invoke Code o en expresiones, la sintaxis es:

### VB.NET

```vb
Dim nombre As String = "UiPath"
Dim edad As Integer = 30
Dim precio As Double = 99.99
Dim esActivo As Boolean = True
```

### C#

```csharp
string nombre = "UiPath";
int edad = 30;
double precio = 99.99;
bool esActivo = true;
```

## 2. Operadores


| Operación            | VB.NET    | C#         |
| -------------------- | --------- | ---------- |
| Suma                 | `a + b`   | `a + b`    |
| Resta                | `a - b`   | `a - b`    |
| Multiplicación       | `a * b`   | `a * b`    |
| División             | `a / b`   | `a / b`    |
| Módulo               | `a Mod b` | `a % b`    |
| Comparación igualdad | `a = b`   | `a == b`   |
| Diferente            | `a <> b`  | `a != b`   |
| AND lógico           | `a And b` | `a && b`   |
| OR lógico            | `a Or b`  | `a \|\| b` |

## 3. Condicionales
### VB.NET

```vb  
If edad >= 18 Then
    Console.WriteLine("Mayor de edad")
Else
    Console.WriteLine("Menor de edad")
End If

Select Case opcion
    Case 1
        Console.WriteLine("Opción 1")
    Case 2
        Console.WriteLine("Opción 2")
    Case Else
        Console.WriteLine("Otra opción")
End Select
```

### C#
```csharp
if (edad >= 18)
{
    Console.WriteLine("Mayor de edad");
}
else
{
    Console.WriteLine("Menor de edad");
}

switch (opcion)
{
    case 1:
        Console.WriteLine("Opción 1");
        break;
    case 2:
        Console.WriteLine("Opción 2");
        break;
    default:
        Console.WriteLine("Otra opción");
        break;
}
```

## 4. Bucles

### VB.NET

```vb
For i As Integer = 0 To 4
    Console.WriteLine(i)
Next

For Each item As String In lista
    Console.WriteLine(item)
Next

While contador < 5
    contador += 1
End While

```

### C#

```csharp
for (int i = 0; i <= 4; i++)
{
    Console.WriteLine(i);
}

foreach (string item in lista)
{
    Console.WriteLine(item);
}

while (contador < 5)
{
    contador++;
}
```

## 5. Manipulación de Cadenas

### VB.NET

```vb
Dim texto As String = " UiPath "
texto = texto.Trim()               'Quita espacios
texto = texto.ToUpper()            'Mayúsculas
texto = texto.ToLower()            'Minúsculas
Dim partes() As String = texto.Split(" "c) 'Dividir
Dim subcadena As String = texto.Substring(0, 4)
Dim reemplazo As String = texto.Replace("Ui", "Hello")
Dim contiene As Boolean = texto.Contains("Path")

```

### C#

```csharp
string texto = " UiPath ";
texto = texto.Trim();
texto = texto.ToUpper();
texto = texto.ToLower();
string[] partes = texto.Split(' ');
string subcadena = texto.Substring(0, 4);
string reemplazo = texto.Replace("Ui", "Hello");
bool contiene = texto.Contains("Path");
```

## 6. Arreglos y Listas

```vb
Dim arreglo() As Integer = {1, 2, 3}
Dim lista As New List(Of String) From {"a", "b", "c"}
lista.Add("d")
lista.Remove("b")
```

```csharp
int[] arreglo = { 1, 2, 3 };
List<string> lista = new List<string> { "a", "b", "c" };
lista.Add("d");
lista.Remove("b");
```

## 7. Diccionarios

```vb
Dim dic As New Dictionary(Of String, Integer)
dic("uno") = 1
dic.Add("dos", 2)
Dim valor As Integer = dic("uno")
```

```csharp
Dictionary<string, int> dic = new Dictionary<string, int>();
dic["uno"] = 1;
dic.Add("dos", 2);
int valor = dic["uno"];
```

## 8. Funciones

### VB.NET

```vb
Function Sumar(a As Integer, b As Integer) As Integer
    Return a + b
End Function
```

### C#
```csharp
int Sumar(int a, int b)
{
    return a + b;
}
```

## Conversión de Datos

### VB.NET

```vb
Dim numero As String = "123"
Dim resultado As Integer = Convert.ToInt32(numero)

Dim numero As Integer = Convert.ToInt32("123")
Dim texto As String = numero.ToString()
```

### C#

```csharp
string numero = "123";
int resultado = Convert.ToInt32(numero);

int numero = Convert.ToInt32("123");
string texto = numero.ToString();
```

## 10. Fechas

```vb
Dim fecha As DateTime = DateTime.Now
Dim dia As Integer = fecha.Day
Dim mes As Integer = fecha.Month
Dim anio As Integer = fecha.Year
```

### C#

```csharp
DateTime fecha = DateTime.Now;
int dia = fecha.Day;
int mes = fecha.Month;
int anio = fecha.Year;
```

## 11. Expresiones Regulares

```vb
Dim patron As String = "\d+"
Dim texto As String = "Hay 123 manzanas"
Dim coincidencias As MatchCollection = Regex.Matches(texto, patron)
```

### C#

```csharp
string patron = @"\d+";
string texto = "Hay 123 manzanas";
MatchCollection coincidencias = Regex.Matches(texto, patron);
```
## 12. Manejo de Excepciones

### VB.NET

```vb
Try
    ' Código que puede generar una excepción
Catch ex As Exception
    ' Manejo de la excepción
End Try
```

### C#

```csharp
try
{
    // Código que puede generar una excepción
}
catch (Exception ex)
{
    // Manejo de la excepción
}
```

## Responsables

- **Área responsables:** Desarrollo 
- **Responsables técnicos:** David Cortés    
- **Correo de contacto:** david.cortes@tedrak.com.mx  
- **Última actualización:** 12 de agosto de 2025

---

## Historial de cambios

| Fecha       | Autor          | Descripción                              |
|-------------|----------------|------------------------------------------|
| 2025-08-12  | David Cortés   | Guía de sintaxis para VB.NET y C#      |
---
<img src="./assets/TEDRAK_LOGO.png" alt="Logo de la empresa" width="120"/>