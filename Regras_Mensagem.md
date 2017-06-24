# Especificações de Regras de Negócio e Mensagens do Sistema     

## 1. Regras de Negócio     

### RNG001 - Gerenciar cartas     
As opções para gerenciar cartas são buscar(listar) carta, editar, deletar e criar uma carta.     

### RNG002 - Buscar uma carta     
O usuário informará o nome da carta como critério de busca.     

### RNG003 - Busca retorna nenhuma carta     
Se não tiver nenhuma carta relacionada ao critério de busca, então o sistema retorna nenhum dado na lista.     

### RNG004 - Campos editáveis das cartas     
O administrador poderá editar os campos de nome e edição.     

### RNG005 - Campos em branco ([MSG008](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg008))    
O sistema irá verificar se os campos de nome e edição não estão em branco, se estiverem, retornam uma mensagem ao administrador.     

### RNG006 - Confirmação para deletar a carta ([MSG004](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg004))    
O sistema irá requirir uma confirmação se o administrador deseja realmente deletar a carta selecionada.     

### RNG007 - Criar carta     
O administrador irá informar os campos de nome, edição, se é foil e se é arte alterada.     

### RNG008 - Limite de caracteres dos dados ([MSG006](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg006))    
O sistema irá verificar se o nome da carta não possui mais de 30 caracters, e se a edição não possui mais de 20 caracteres.     

### RNG009 - Verificar dados informados ([MSG007](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg007))    
O sistema irá requirir uma confirmação se os dados estão corretos ao administrador e se deseja realmente criar a carta no sistema.     

### RNG010 - Verificar se a carta existe no sistema ([MSG005](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg005))    
O sistema verifica se os dados informados da carta já existem em outra carta no sistema, se existir retorna uma mensagem informando o administrador da duplicidade.     

### RNG011 - Informações das cartas negociáveis     
O sistema irá exibir o nome do dono da carta, assim como as informações da carta: nome, edição, foil e alterada.     

### RNG012 - Acessar Perfil do Dono da Carta
O usuário irá clicar no nome do dono da carta, que aparece na lista, para visualizar o perfil do dono da carta.     

### RNG013 - Perfil do usuário     
Quando um usuário acessar o perfil de outro usuário, irá aparecer as informações pessoais, a _HaveList_ e a _WantList_.     

## 2. Mensagens     

### MSG001:
A carta foi adicionada no sistema. (**Notificação**)        

### MSG002:    
A carta foi atualizada com sucesso. (**Notificação**)        

### MSG003:     
A carta foi removida do sistema.(**Notificação**)    

### MSG004:     
Tem certeza que deseja remover essa carta do sistema? (**Alerta**)    

### MSG005:     
A carta informada já existe no sistema. (**Notificação**)    

### MSG006:     
Limite de dados, nome(30) e edição(20). (**Notificação**)     

### MSG007:     
Os dados estão corretos? Tem certeza que quer adicionar essa carta?. (**Alerta**)

### MSG008:     
Os campos nome e edição não podem ficar em branco. (**Notificação**)     

### MSG009:     
O site TradeCards não se responsabiliza pelas trocas entre os usuários. (**Notificação**)    

### MSG010:     
Tenha cautela ao fazer a troca por correspondência ou em um local de encontro. (**Notificação**)    