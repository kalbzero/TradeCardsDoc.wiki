# Especificações de Regras de Negócio e Mensagens do Sistema     

## 1. Regras de Negócio     

### RNG001 - Autenticação no Sistema ([Cdu001](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu001_-_Fazer_Login))    
O usuário realizará o login no sistema, informando o seu e-mail e senha previamente cadastrados.

### RNG002 - Recuperar Senha ([Cdu001](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu001_-_Fazer_Login))    
O usuário poderá recuperar a sua senha de acesso, informando o e-mail vinculado a sua conta, e o sistema irá enviar um link para alterar a sua senha através de uma mensagem eletrônica enviada para o e-mail cadastrado.     

### RNG003 - Dados do Perfil do Usuário ([Cdu002](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu002_-_Editar_Perfil))    
O usuário, ao se cadastrar, irá informar o seu e-mail, senha, nome completo, telefone celular e endereço.      

### RNG004 - Verificar E-mail do usuário ([Cdu002](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu002_-_Editar_Perfil))    
O sistema irá verificar se o e-mail informado pelo usuário é válido, ou seja, se possui "@" e ".xxx".

### RNG005 - Gerenciar as listas de cartas ([Cdu003](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu003_-_Gerenciar_Lista_de_Cartas))    
O usuário poderá acresentar e remover cartas da suas duas listas, a lista de desejos (_WantList_) e alista de que cartas que possui (_HaveList_).     

### RNG006 - Buscar carta ([Cdu003](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu003_-_Gerenciar_Lista_de_Cartas)) ([Cdu004](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu004_-_Negociar_Cartas)) ([Cdu007](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu007_-_Gerenciar_Cartas))   
O usuário poderá buscar por uma carta, informando o nome da mesma.     

### RNG007 - Listar cartas de outros usuários ([Cdu004](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu004_-_Negociar_Cartas))    
Quando o usuário buscar uma carta para negociar, o sistema irá listar todos os usuários do sistema que possuem aquela carta pesquisada para troca. Nessa lista, aparecerá o nome da carta e o nome do usuário que a possui.     

### RNG008 - Negociação das cartas ([Cdu004](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu004_-_Negociar_Cartas))    
O usuário entrará em contato com o outro usuário que tem a carta para troca, seja através do número de telefone informado no perfil do usuário ou pelo mensagem dentro do sistema.     

### RNG009 - Gerar Relatórios ([Cdu005](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu005_-_Gerar_Relat%C3%B3rio))    
O administrador poderá gerar dois tipos de relatórios, o de cartas e o de usuários.     

### RNG010 - Exportar PDF ([Cdu005](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu005_-_Gerar_Relat%C3%B3rio))    
O administrador poderá exportar os relatórios gerados pelos sistema no formato PDF.     

### RNG011 - Desativar conta de usuário ([Cdu006](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu006_-_Desativar_Conta_de_Usuario))    
O administrador poderá desativar uma conta de usuário pelos seguintes motivos: Tempo de inatividade, fraude em negociações, por usar linguagem vulgar ao falar com um administrador ou outro usuário, ou por usar o sistema para outras finalidades que não seja a troca de cartas.     

### RNG012 - Conta desativada ([Cdu006](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu006_-_Desativar_Conta_de_Usuario))    
Quando o administrador desativar uma conta, o usuário receberá uma mensagem no seu e-mail, informando o motivo do banimento, e ficará sem acesso ao sistema.     

### RNG013 - Gerenciar cartas no sistema ([Cdu007](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu007_-_Gerenciar_Cartas))    
O administrador poderá acrescentar, remover, editar e visualizar as cartas do sistema.

### RNG014 - Buscar Usuário ([Cdu006](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu006_-_Desativar_Conta_de_Usuario))     
O administrador poderá buscar o usuário informando o nome ou e-mail.

### RNG015 - Erro de Conexão     
O usuário receberá uma mensagem informando sobre a falha de conexão com o bando de dados.     

### RNG016 - Dados Incorretos ([Cdu002](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu002_-_Editar_Perfil))    
O usuário recebe uma mensagem informando que os dados informados estão incorretos.     

### RNG017 - Dados Editáveis ([Cdu002](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu002_-_Editar_Perfil))   
Os campos que o usuário poderá editar serão os campos de telefone, endereço, nome e senha.     

### RNG018 - Telefone Celular ([Cdu002](https://github.com/kalbzero/TradeCardsDoc/wiki/Cdu002_-_Editar_Perfil))    
O número de telefone celular terá como padrão 12 dígitos, e sua mascará será (exemplo) (051)98765-4321.     

## 2. Mensagens     

### MSG001:     
Dados incorretos. (**Notificação**)     

### MSG002:     
Um e-mail foi enviado para a sua conta com um link para alterar a sua senha. (**Notificação**)     

### MSG003:     
Não foi encontrado o e-mail informado no sistema. (**Notificação**)     

### MSG004:     
Falha na conexão com o Banco de Dados. Tente novamente mais tarde ou verifique a sua conexão com a internet. (**Erro**)     

### MSG005:     
Os dados do seu perfil foram salvos no sistema. (**Notificação**)     

### MSG006:      
A sua lista de cartas foi atualizada. (**Notificação**)     

### MSG007:     
Relatório foi exportado para PDF. (**Notificação**)    

### MSG008:     
Tem certeza que deseja desativar essa conta? (**Alerta**)    

### MSG009:     
A conta foi desativada com sucesso. (**Notificação**)    

### MSG010:
A carta foi adicionada no sistema. (**Notificação**)        

### MSG011:    
A carta foi atualizada com sucesso. (**Notificação**)        

### MSG012:     
A carta foi removida do sistema.(**Notificação**)    

### MSG013:     
Tem certeza que deseja remover essa carta do sistema? (**Alerta**)    

### MSG014:     
A carta informada já existe no sistema. (**Notificação**)    