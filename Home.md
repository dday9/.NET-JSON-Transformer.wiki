# .NET JSON Transformer
A Visual Basic .NET implementation that converts JSON Strings into a .NET XDocument
To use the file simply add it to your project and call the JSON.Parse method.

## Syntax
`Public Function Parse(ByVal literal As String) As XDocument`

### Parameters
* Literal
* * Type: System.String
* * The JSON literal to be converted.

**Return Value**
* Type: System.Xml.Linq.XDocument
* An XML representation of the JSON literal. If the JSON is not parsable, then the method returns Nothing.

## Exceptions
* System.Exception: Unexpected token at position: index
* *  The parser expected a comma to separate Array items, but saw something else.
* System.Exception: Invalid item in array at position: index
* *  The parser expected a value in an Array, but was unable to parse the current token as a value.

## Remarks
* The parser ignores whitespace, including new line and tab characters.
* The returned XML is a 1-to-1 translation from the JSON.

## Examples
The following example demonstrates the JSON.Parse method:
```Option Strict On
Public Module Module1
    Public Sub Main()
  	  Dim jsonLiteral As String = "{""key"": [1, 2, 3], ""nested"": {""object"": true}}"
  	  Console.WriteLine(JSON.Parse(jsonLiteral))
    End Sub
End Module

Fiddle: https://dotnetfiddle.net/jlZ85u