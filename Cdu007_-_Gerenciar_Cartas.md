# CdU007 - Gerenciar Cartas     


**Resumo**: Este caso de uso tem como objetivo o administrador adicionar, editar e deletar as cartas do banco de dados do sistema.     

**Tipo**: Concreto     

**Atores**:     
* _Principal_: Administrador


## Fluxo Principal de Eventos     
P1. O administrador solicita gerenciar as cartas do sistema.([IV015](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv015))     
P2. O sistema exibe a página com as opções de gerenciar as cartas.([RNG001](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng001---gerenciar-cartas))     
P3. O administrador solicita buscar uma carta.([IV010](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv010-gerenciar-cartas---heroku))     
P4. O sistema exibe uma página para realizar a busca da carta.([RNG002](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng002---buscar-uma-carta))   
P5. O administrador busca a carta pelo critério de busca.     
P6. O sistema exibe as cartas relacionadas pelo critério de busca.([RNG003](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng003---busca-retorna-nenhuma-carta))     
P7. O caso de uso se encerra.     

## Fluxos Alternativos    

### A1 Editar uma carta     
A1.1. Após P6, o administrador seleciona a carta que deseja editar.([IV010](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv010-gerenciar-cartas---heroku))          
A1.2. O sistema libera os campos da carta para a edição.([RNG004](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng004---campos-edit%C3%A1veis-das-cartas))     
A1.3. O administrador edita os dados da carta.    
A1.4. O sistema verifica os dados informados.([RNG005](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng005---campos-n%C3%A3o-est%C3%A3o-em-branco))([RNG008](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng008---limite-de-caracteres-dos-dados))([RNG010](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng010---verificar-se-carta-existe-no-sistema))([MSG005](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg005))([MSG006](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg006))([MSG008](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg008))     
A1.5. O sistema informa ao administrador que os dados foram salvos. ([MSG002](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg002))    
A1.6. O Caso de uso se encerra.

### A2 Deletar uma carta
A2.1. Após P6, o administrador seleciona a carta que deseja deletar.([IV010](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv010-gerenciar-cartas---heroku))     
A2.2. O sistema solicita a confirmação do administrador para deletar a carta selecionada.([RNG006](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng006---confirma%C3%A7%C3%A3o-para-deletar-carta))     
A2.3. O administrador confirma a exclusão da carta do sistema.     
A2.4. O sistema deleta a carta do banco de dados. ([MSG003](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg003))([MSG004](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg004))    
A2.5. O caso de uso se encerra.     

### A3 Criar uma carta     
A3.1. Após P2, o administrador solicita adicionar uma carta no sistema.([IV011](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv011))     
A3.2. O sistema solicita as informações para adicionar a carta.([RNG007](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng007---criar-carta))     
A3.3. O administrador informa os dados requiridos pelo sistema.      
A3.4. O sistema verifica os dados informados pelo administrador.([RNG005](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng005---campos-n%C3%A3o-est%C3%A3o-em-branco))([RNG008](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng008---limite-de-caracteres-dos-dados))([RNG009](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng009---verificar-dados-informados))([RNG010](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng010---verificar-se-carta-existe-no-sistema))([MSG005](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg005))([MSG006](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg006))([MSG007](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg007))([MSG008](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg008))      
A3.5. O sistema salva a carta no banco de dados. ([MSG001](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg001))     
A3.6. O caso de uso se encerra.     
