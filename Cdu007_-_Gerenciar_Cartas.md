# CdU007 - Gerenciar Cartas     


**Resumo**: Este caso de uso tem como objetivo o administrador adicionar, editar e deletar as cartas do banco de dados do sistema.     

**Tipo**: Concreto     

**Atores**:     
* _Principal_: Administrador


## Fluxo Principal de Eventos     
P1. O administrador solicita gerenciar as cartas do sistema.     
P2. O sistema exibe a página com as opções de gerenciar as cartas.     
P3. O administrador solicita buscar uma carta.     
P4. O sistema exibe uma página para realizar a busca da carta.   
P5. O administrador busca a carta pelo critério de busca.     
P6. O sistema exibe as cartas relacionadas pelo critério de busca.     
P7. O caso de uso se encerra.     

## Fluxos Alternativos    

### A1 Editar uma carta     
A1.1. Após P6, o administrador seleciona a carta que deseja editar.          
A1.6. O sistema libera os campos da carta para a edição.     
A1.7. O administrador edita os dados da carta.    
A1.8. O sistema verifica os dados informados.     
A1.9. O sistema informa ao administrador que os dados foram salvos.     
A1.10. O Caso de uso se encerra.

### A2 Deletar uma carta
A2.1. Após P6, o administrador seleciona a carta que deseja deletar.     
A2.2. O sistema solicita a confirmação do administrador para deletar a carta selecionada.     
A2.3. O administrador confirma a exclusão da carta do sistema.     
A2.4. O sistema deleta a carta do banco de dados.     
A2.5. O caso de uso se encerra.     

### A3 Criar uma carta     
A3.1. Após P2, o administrador solicita adicionar uma carta no sistema.     
A3.2. O sistema solicita as informações para adicionar a carta.     
A3.3. O administrador informa os dados requiridos pelo sistema.      
A3.4. O sistema verifica os dados informados pelo administrador.      
A3.5. O sistema salva a carta no banco de dados.      
P8. O caso de uso se encerra.     
