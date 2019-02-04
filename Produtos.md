# Nome do Objeto: cProduto

## Métodos:

### New
Descrição:  Instancia um novo objeto para cadastramento/atualização de um novo produto.
Parametros: nOpc: Define a operação que será realizada. Segue o mesmo padrão do sitema: 3 - Inclusão; 4 - Alteração; 5 - Exclusão.
Exemplo:    
`oProduto := cProduto():New(3)`

### ValidaCod
Descrição:  Verifica se o código informado é valido para inclusão. Verifica se código foi informado, e caso positivo, se o mesmo já não é utilizado no sistema.
Parametros: null
Exemplo:    
`If oProduto:ValidaCod()`
  `MsgAlert('o código '+oProduto:cCodigo+ ' é válido!')`
`EndIf`

### AddCampo
Descrição:
Parametros:
Exemplo:

### Gravar
Descrição:
Parametros:
Exemplo:

### InfoErro
Descrição:
Parametros:
Exemplo: