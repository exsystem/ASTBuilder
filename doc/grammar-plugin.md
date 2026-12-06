# Grammar PlugIn

When using a grammar file, ASTBuilder may use a corresponding plugin dynamic library for parsing. ASTBuilder will invoke the plugin's functions during initialization and parsing each token. ASTBuilder will pass a context record with some useful callback functions as the parameter to those plugin's functions, so that the plugin can use those callback functions to use ASTBuilder provided functionalities.

## PlugIn Interface

```pascal
  TRegisterTermRule = Procedure(Name: PTChar);
  TGetMode = Function: PTChar;
  TGetTokenKind = Function: PTChar;
  TGetTokenValue = Function: PTChar;
  TInsertToken = Procedure(Kind: PTChar; Value: PTChar);
  TPopMode = Procedure;

  PContext = ^TContext;

  TContext = Record
    RegisterTermRule: TRegisterTermRule;
    GetMode: TGetMode;
    GetTokenKind: TGetTokenKind;
    GetTokenValue: TGetTokenValue;
    InsertToken: TInsertToken;
    PopMode: TPopMode;
    Encoding: Byte;
  End;

  Procedure Init(Context: PContext);
  Procedure ProcessToken(Context: PContext);
```

All `PTChar` arguments and results contain bytes in `Context.Encoding`. The
encoding values follow `TEncodingKind` in `TypeDef.pas` (`0` ASCII, `1` UTF-8,
`2` UTF-16 LE, `3` UTF-16 BE, `4` GBK). Plug-ins must interpret those bytes
using that encoding; the callbacks no longer convert text to `PAnsiChar`.
This changes the plug-in ABI, so existing plug-ins must be rebuilt.

Set the process-wide encoding before parsing or creating encoded strings:

```pascal
TChar_SetGlobalEncoding(ekGBK);
Parse(...);
```

UTF-8 remains the default. Text files with a BOM must match the configured
encoding; the reader will report a mismatch rather than silently changing the
global setting.

### `Init`

This function will be called during ASTBuilder's initialization. You can use this function to initialize some global variables.

### `ProcessToken`

This function will be called for each token during parsing. You can use this function to process the token and generate AST nodes.

### `RegisterTermRule`

This function will be called for each term rule during parsing. You can use this function to register a term rule.

### `GetMode`

This function returns a borrowed pointer to the current parsing mode string,
which is owned by the lexer's mode stack. The plug-in must not free the pointer.
It remains valid until that mode is popped or parsing ends. If the plug-in needs
to retain the mode string beyond that point, it must make its own copy.

### `GetTokenKind`

This function returns a borrowed pointer to the current token kind name, which
is owned by the grammar and remains valid until parsing ends. The plug-in must
not free the pointer.

### `GetTokenValue`

This function returns a borrowed pointer to the current token value, which is
owned by the lexer. The plug-in must not free the pointer. It remains valid only
until the token value is replaced, such as by `InsertToken` or by fetching the
next token. The plug-in must copy it if it needs to retain it beyond that point.

### `InsertToken`

This function will be called to insert a new token into the token stream.

### `PopMode`

This function will be called to pop the current parsing mode.
