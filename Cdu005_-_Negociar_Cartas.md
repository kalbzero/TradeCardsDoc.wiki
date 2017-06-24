# CdU005 - Negociar Cartas     


**Resumo**: Este caso de uso tem como objetivo o usuário negociar uma carta com o usuário que é dono da mesma, podendo buscar a carta no sistema e entrar em contato com o usuário dono da carta.     
**Tipo**: Concreto     

**Atores**:     
* _Principal_: Usuário


## Fluxo Principal de Eventos     
P1. O usuário solicita buscar uma carta para negociação no sistema.([IV09](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv009-negociar-carta---heroku))     
P2. O sistema exibe a página para buscar a carta para negociação.([RNG002](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng002---buscar-uma-carta))    
P3. O usuário busca a carta pelo critério de busca.     
P4. O sistema exibe as cartas e os donos das cartas relacionados com a pesquisa.([RNG003](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng003---busca-retorna-nenhuma-carta))([RNG011](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng011---informa%C3%A7%C3%B5es-das-cartas-negoci%C3%A1veis))([RNG012](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng012---acessar-perfil-do-dono-da-carta))([MSG009](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg009))     
P5. O caso de uso se encerra.     

## Fluxos Alternativos    

### A1 Contatar o dono da carta    
A1.1.Após P4, o usuário solicita entrar em contato com o dono da carta.([IV05](https://github.com/kalbzero/TradeCardsDoc/wiki/Prototipo#iv05-perfil-do-usu%C3%A1rio---heroku))     
A1.2 O sistema exibe a página de perfil do dono da carta.([RNG013](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#rng013---perfil-do-usu%C3%A1rio))([RNG010](https://github.com/kalbzero/TradeCardsDoc/wiki/Regras_Mensagem#msg010))    
A1.3 O usuário entra em contato com o dono da carta através das informações exibidas no perfil.   
A1.4 O caso de uso se encerra.    
