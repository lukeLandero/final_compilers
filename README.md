# Proyecto Final de Compiladores — Fase 1: Análisis Léxico

## 1. Integrantes
| Nombre                           | Codigo       |
|----------------------------------|--------------|
| Melissa Aymee Alvarado Polanco   | ap22i04001   |
|                                  |              |

## 2. Descripción
Analizador léxico (scanner) en Python que lee un archivo de código fuente, reconoce los tokens del lenguaje
y reporta los errores léxicos con su línea y columna exactas. Se implementó con expresiones regulares
mediante el módulo nativo `re` (sin PLY, ANTLR, Flex ni librerías de terceros).

## 3. Requisitos
- Python 3.8 o superior. No requiere instalar dependencias.

## 4. Estructura del proyecto
```
proyecto_lexer/
├── main.py            # Punto de entrada
├── lexer.py           # Lógica del analizador léxico
├── README.md
└── tests/
    ├── caso_valido.txt
    └── caso_error.txt
```

## 5. Ejecución
```
python main.py tests/caso_valido.txt
python main.py tests/caso_error.txt
```

## 6. Tokens reconocidos
| Categoría               | Tipo de token                                                                                                                                       | Descripción                                                                                                          |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Palabras reservadas     | PR_INT, PR_FLOAT, PR_CHAR, PR_STRING, PR_BOOL, PR_VOID, PR_IF, PR_ELSE, PR_WHILE, PR_FOR, PR_RETURN, PR_BREAK, PR_CONTINUE, PR_TRUE, PR_FALSE | `int`, `float`, `char`, `string`, `bool`, `void`, `if`, `else`, `while`, `for`, `return`, `break`, `continue`, `true`, `false` |
| Identificadores         | ID                                                                                                                                                  | `[A-Za-z_][A-Za-z0-9_]*`                                                                                             |
| Literales               | INT_LITERAL, FLOAT_LITERAL, STRING_LITERAL                                                                                                          | `100`, `12.5`, `"texto"`                                                                                             |
| Operadores relacionales | OP_REL                                                                                                                                              | `==  !=  <  >  <=  >=`                                                                                               |
| Asignación              | OP_ASSIGN                                                                                                                                           | `=`                                                                                                                  |
| Operadores aritméticos  | OP_ARIT                                                                                                                                             | `+  -  *  /`                                                                                                         |
| Delimitadores           | DELIM_LPAREN, DELIM_RPAREN, DELIM_LBRACE, DELIM_RBRACE, DELIM_COMMA, DELIM_SEMICOLON                                                                | `( ) { } , ;`                                                                                                        |

**Elementos ignorados:** espacios, tabulaciones, saltos de línea, comentarios `// ...` y `/* ... */`
(se procesan internamente para mantener correcto el conteo de líneas y columnas).

## 6.1 Expresiones regulares utilizadas
| Token                 | Expresión regular                                                                                              |
|-----------------------|----------------------------------------------------------------------------------------------------------------|
| ID                    | `[A-Za-z_][A-Za-z0-9_]*`                                                                                       |
| INT_LITERAL           | `[0-9]+`                                                                                                       |
| FLOAT_LITERAL         | `[0-9]+\.[0-9]+`                                                                                               |
| STRING_LITERAL        | `"(?:[^"\\\n]\|\\.)*"`                                                                                         |
| Palabras reservadas   | `\b(?:int\|float\|char\|string\|bool\|void\|if\|else\|while\|for\|return\|break\|continue\|true\|false)\b`      |
| OP_REL                | `==\|!=\|<=\|>=\|<\|>`                                                                                         |
| OP_ASSIGN             | `=`                                                                                                            |
| OP_ARIT               | `[+\-*/]`                                                                                                      |
| DELIM_LPAREN          | `\(`                                                                                                           |
| DELIM_RPAREN          | `\)`                                                                                                           |
| DELIM_LBRACE          | `\{`                                                                                                           |
| DELIM_RBRACE          | `\}`                                                                                                           |
| DELIM_COMMA           | `,`                                                                                                            |
| DELIM_SEMICOLON       | `;`                                                                                                            |
| Comentario simple     | `//[^\n]*`                                                                                                     |
| Comentario multilínea | `/\*[\s\S]*?\*/`                                                                                               |
| Cadena sin cerrar     | `"(?:[^"\\\n]\|\\.)*\\?`                                                                                       |
| Número mal formado    | `[0-9]+(?:\.[0-9]+)?[A-Za-z_][A-Za-z0-9_]*`                                                                    |
| Comentario sin cerrar | `/\*[\s\S]*`                                                                                                   |

## 7. Manejo de errores léxicos
El programa no se detiene ante un error: lo imprime y continúa con el resto del archivo.

| Error                            | Ejemplo       |
|----------------------------------|---------------|
| Carácter no reconocido           | `$`, `@`, `#` |
| Cadena sin cerrar                | `"hola`       |
| Número mal formado               | `123abc`      |
| Comentario multilínea sin cerrar | `/* ...`      |

## 8. Decisiones de diseño
- Las expresiones regulares se combinan en una sola con grupos nombrados; el orden define la prioridad.
- `OP_REL` va antes que `OP_ASSIGN` para que `==` no se separe en dos `=`.
- Las palabras reservadas usan `\b` para no confundir `iffy` con `if`.
- La columna se calcula como `posición_actual - inicio_de_línea + 1`; los comentarios multilínea actualizan ambos valores.

## 9. Ejemplo de salida
```
[TOKEN] Tipo: PR_INT          | Lexema: 'int'       | Posición: [Línea 1, Col 1]
[TOKEN] Tipo: ID              | Lexema: 'limite'    | Posición: [Línea 1, Col 5]
[TOKEN] Tipo: OP_ASSIGN       | Lexema: '='         | Posición: [Línea 1, Col 12]
[ERROR LÉXICO] Carácter no reconocido '$' en Posición: [Línea 1, Col 14]
[TOKEN] Tipo: INT_LITERAL     | Lexema: '100'       | Posición: [Línea 1, Col 16]
```