# Documento de Visão

## 1.Objetivo
O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema. A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades. O Documento de Visão documenta as necessidades e funcionalidades do sistema.

## 2. Descrição do Problema
* O problema de efetuar a troca de cartas colecionáveis entre usuários.     
* Afeta a todos os colecionadores de cartas que vivem no Brasil.     
* O seu impacto é a dificuldade de usuários que moram nas regiões do interior dos estados brasileiros, de que possam realizar a troca de cartas com outros jogadores.       
* Uma solução seria o desenvolvimento de um sistema web, onde eles pudessem cadastrar as suas cartas, e entrarem em contato com outros jogadores que tenham as cartas que eles querem, para efetuar a troca.     

## 3. Definição das partes interessadas     
### Cliente     
1. **Nome**: Usuário     
* **Descrição**: Um jogador de MTG (_Magic:the Gathering_) cadastrado no sistema web.    

* **Responsabilidade**: Realizar a troca de cartas com outros usuários.     
Fornecer informações pessoais para que possa entrar em contato com o mesmo.     

2. **Nome**: Administrador     
* **Descrição**: Pessoa cadastrada no sistema web que gerencia o sistema.    

* **Responsabilidade**: Gerenciar as cartas e usuários do sistema web.    
Desativar conta de usuários que não respeitam as regras do sistema.     


### Time de Desenvolvimento (Fornecedor)     
1. **Nome**: Edward Ramos     
* **Descrição**: Aluno da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017.    

* **Responsabilidade**: Será responsável pela execução da análise, elaboração da documentação, pelo desenvolvimento, pela realização de testes, pela implementação e pela correção de falhas do sistema.           

## 4. Descrição do Produto     
* Para os jogadores de MTG que necessitam realizar a troca de cartas entre outros jogadores.
* O TradeCards     
* É um sistema web para os jogadores de MTG realizarem a troca de cartas.     
* Ao contrário do [PucaTrade](https://pucatrade.com/invite/gift/93472) que possui foco financeiro, estabelecendo um valor para cada carta, não oferecendo outros meios de troca aos usuários.     
* O produto se destaca por dar essa liberdade de troca aos usuários, deixando os usuários estabelecerem o meio de como acontece a negociação.     

## 5. Necessidades e Funcionalidades do Produto     

### 5.1. Fazer Login     
* **Benefício**: Crítico.     
* **Funcionalidades**:     
     * Fazer Login  
       * Usuário realiza autenticação no sistema.     
       * **Ator**: Usuário.     
     * Recuperar Senha  
       * Usuário realiza a recuperação da sua senha de acesso ao sistema.     
       * **Ator**: Usuário.     

### 5.2. Editar Perfil     
* **Benefício**: Crítico.     
* **Funcionalidades**:     
     * Editar Perfil  
       * Usuário edita as informações do seu perfil.     
       * **Ator**: Usuário     
     * Alterar Senha  
       * Usuário solicita alterar a sua senha.     
       * **Ator**: Usuário     
     
### 5.3. Gerenciar Lista de Cartas    
* **Benefício**: Importante.     
* **Funcionalidades**:     
     * Adicionar Carta a lista  
       * Usuário acresenta a carta a sua lista.     
       * **Ator**: Usuário           
     * Remover Carta da lista  
       * Usuário remove a carta da sua lista.     
       * **Ator**: Usuário           

### 5.4. Negociar Cartas    
* **Benefício**: Crítico.     
* **Funcionalidades**:     
     * Adicionar Carta a lista  
       * Usuário busca uma carta para negociar com outro usuário.     
       * **Ator**: Usuário            

### 5.5. Gerar Relatório   
* **Benefício**: Importante.     
* **Funcionalidades**:     
     * Gerar Relatório  
       * Administrador gera relatórios do sistema.     
       * **Ator**: Administrador.            
     * Gerar Relatório em PDF  
       * Administrador gera relatórios do sistema.     
       * **Ator**: Administrador.            

### 5.6. Desativar Conta de Usuário    
* **Benefício**: Crítico.     
* **Funcionalidades**:     
     * Desativar Conta de Usuário  
       * Administrador busca por um usuário e desativa a conta do mesmo.     
       * **Ator**: Administrador.            

### 5.7. Gerenciar Carta    
* **Benefício**: Crítico.     
* **Funcionalidades**:     
     * Adicionar carta  
       * Administrador adiciona uma carta ao banco de dados do sistema.     
       * **Ator**: Administrador.             
     * Editar carta  
       * Administrador edita uma carta do banco de dados do sistema.     
       * **Ator**: Administrador.             
     * Deletar carta  
       * Administrador remove uma carta do banco de dados do sistema.     
       * **Ator**: Administrador.             

## 6. Proposta de Solução tecnológica      
### Hardware      
Computador desktop ou notebook com:

* Processador: Core i3 2.30 Ghz ou superior
* Tela de 14" ou acima com resolução a partir de 1024 x 768
* Memória RAM de 4GB
* HD a partir de 500GB
* Placa de vídeo integrada
* Placa de rede / wireless;

### Software      
* Linguagem de Programação Java versão 1.8
* Framework de desenvolvimento Spring boot
* Linguagem de Marcação HTML e XML
* Linguagem de Programação javascript
* Folhas de estilos Css
* Um repositório de arquivos no Github
* Provedor de aplicação em nuvem Heroku
* Framework de Testes fluentlenium
* Gerenciador de dependências Maven
* Ferramenta de gerenciamento de versionamento Git
* Banco de dados de desenvolvimento H2
* IDE de desenvolvimento IntelliJ IDEA ou STS


## 7. Restrições     
O sistema deve possuir um design responsivo de tela para smartphones, tablets e monitores com resolução até 1366x768.     
O sistema deve ser suportado pelos navegadores Firefox e Opera.      
