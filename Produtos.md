# Nome do Objeto: cProduto

## Métodos:

### New
Descrição:  Instancia um novo objeto para cadastramento/atualização de um novo produto.
Parâmetros: 
1. **nOpc:** Define a operação que será realizada. 
Segue o mesmo padrão do sitema: 
3 - Inclusão;
4 - Alteração; 
5 - Exclusão.

Exemplo:    
`oProduto := cProduto():New(3)`

### AddCampo
Descrição: Adiciona campo para ser atualizado no ExecAuto.
Parâmetros:
1. **cCampo:** Nome do campo que será adicionado.
2. **xValor:** Valor que o campo receberá.
Exemplo:
`oProduto:AddCampo('B1_DESC','DESCRICAO DO PRODUTO 1')`

### ValidaCod
Descrição:  Verifica se o código informado é valido para inclusão. Verifica se código foi informado, e caso positivo, se o mesmo já não é utilizado no sistema.
Parametros: null
Exemplo:    
`Iif( oProduto:ValidaCod(), 'Válido!', 'Inválido!' )`



### Gravar
Descrição:
Parametros:
Exemplo:

### InfoErro
Descrição:
Parametros:
Exemplo: