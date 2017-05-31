# Especificações de Regras de Negócio e Mensagens do Sistema     

## 1. Regras de Negócio     

### RNG001 - Gerenciar cartas     
Apenas o administrador poderá ter acesso a página de gerenciar as cartas do sistema.     

### RNG002 - Buscar uma carta     
O administrador informará o nome da carta como critério de busca.     

### RNG003 - Busca retorna nenhuma carta     
Se não tiver nenhuma carta relacionada ao critério de busca, então o sistema retorna nenhum dado na lista.     

### RNG004 - Campos editáveis das cartas     
O administrador poderá editar os campos de nome e edição.     

### RNG005 - Campos em branco     
O sistema irá verificar se os campos de nome e edição não estão em branco, se estiverem, retornam uma mensagem ao administrador.     

### RNG006 - Confirmação para deletar a carta     
O sistema irá requirir uma confirmação se o administrador deseja realmente deletar a carta selecionada.     

### RNG007 - Criar carta     
O administrador irá informar os campos de nome, edição, se é foil e se é arte alterada.     

### RNG008 - Limite de caracteres dos dos dados     
O sistema irá verificar se o nome da carta ãno possui mais de 30 caracters, e se a edição não possui mais de 20 caracteres.     

### RNG009 - Verificar dados informados     
O sistema irá requirir uma confirmação se os dados estão corretos ao administrador e se deseja realmente adicionar a carta no sistema.     

### RNG010 - Verificar se carta existe no sistema     
O sistema verifica se os dados informados da carta já existem em outra carta no sistema, se existir retorna uma mensagem informando o administrador da duplicidade.     

## 2. Mensagens     

### MSG001:     
Dados incorretos. (**Notificação**)     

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