# Registro de Testes de Software

Relatório com as evidências dos testes de software realizados na aplicação pela equipe, baseado no plano de testes pré-definido.

Os resultados dos testes funcionais realizados na aplicação são descritos a seguir. 
## CT-01
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-01: Verificar o cadastro de usuários | RF-01 | Verificar se o cadastro de usuário está sendo realizado corretamente. | 1. Acessar o navegador. <br>2. Informar o endereço do site. <br>3. Clicar em 'Cadastre-se'. <br>4. Preencher o formulário com nome, e-mail e senha. <br>5. Clicar em 'Cadastrar'. | O sistema deve validar os dados e apresentar a mensagem "Usuário cadastrado com sucesso". | Paulo | Cadastro realizado com sucesso, mensagem exibida corretamente. | Nycolle |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/0454d71c-564d-42ce-ae22-584ba7966ad9" />

<br/><br/><br/>

## CT-02
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-02: Verificar o login de usuários | RF-02 | Verificar se o login é realizado com sucesso. | 1. Acessar o navegador. <br>2. Informar o endereço do site. <br>3. Clicar em 'Entrar'. <br>4. Preencher os dados de login (e-mail e senha). <br>5. Clicar em 'Entrar'. | O sistema deve validar as credenciais e redirecionar para o dashboard do usuário. | Nycolle | Login realizado com sucesso, redirecionamento correto. | Paulo |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/39b7c679-0cc8-4439-bad3-362bbe2ce987" />

<br/><br/><br/>

## CT-03
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-03: Recuperar senha de usuário | RF-03 | Verificar se o usuário consegue recuperar a senha através do e-mail. | 1. Acessar o navegador. <br>2. Informar o endereço do site. <br>3. Clicar em 'Esqueci minha senha'. <br>4. Informar o e-mail cadastrado. | O sistema deve retornar à tela de login após o envio do e-mail. | Raphael | Mensagem de E-mail enviado com sucesso, redirecionamento correto. | Wally |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/53ef9d03-d1b2-4f75-9473-2d34a1bfe851" />

<br/><br/><br/>

## Vídeo CT01 CT02 CT03
Este vídeo apresenta a execução dos seguintes casos de teste funcionais:

CT-01: Verificação do cadastro de usuários

CT-02: Verificação do login de usuários

CT-03: Recuperação de senha de usuário

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/85ba0b67-6205-4bc4-8022-8c47b2a79b11

<br/><br/><br/>

## CT-04
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-04: Registrar receitas e despesas | RF-04 | Verificar o registro de receitas e despesas com valor, data e categoria. | 1. Entrar no sistema. <br>2. Acessar a opção para registrar receita/despesa. <br>3. Informar valor, data e categoria. <br>4. Salvar o registro. | O sistema deve salvar o registro corretamente e exibir confirmação. | Jesiel | Registros salvos corretamente, confirmação exibida. | Rafael |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/62952cda-bd10-4a8f-ad57-852d87a9932f" />

<br/><br/><br/>

## CT-05
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-05: Visualizar saldo e fluxo de caixa | RF-06 | Verificar se o saldo disponível e o fluxo da caixa são exibidos em tempo real. | 1. Entrar no sistema. <br>2. Acessar o dashboard financeiro. <br>3. Observar o saldo e o fluxo apresentados. | O sistema deve mostrar o saldo e fluxo atualizados corretamente. | Rafael | Informações exibidas corretamente e em tempo real. | Jesiel |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/95a4cccf-c20d-4578-8e69-b9f4ac7a4089" />

<br/><br/><br/>

## CT-06
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-06: Editar e excluir registros financeiros | RF-14 | Verificar se o usuário pode editar e excluir registros financeiros. | 1. Entrar no sistema. <br>2. Acessar o histórico de registros. <br>3. Selecionar um registro. <br>4. Editar os dados e salvar ou excluir o registro. | O sistema deve atualizar ou remover o registro conforme a ação. | Paulo | Edição e exclusão realizadas com sucesso. | Raphael |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/09187eb3-9593-4e75-b4e7-ff0cac08a1e5" />
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/47a96504-b9b1-4354-b331-68df11d1f620" />

<br/><br/><br/>

## CT-07
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-07: Visualizar gráficos e relatórios financeiros | RF-07 | Verificar se os gráficos e relatórios financeiros são exibidos corretamente na dashboard. | 1. Entrar no sistema. <br>2. Acessar a dashboard financeira. <br>3. Observar os gráficos e relatórios apresentados. | Os gráficos e relatórios devem refletir os dados corretamente e estar formatados de maneira clara. | Nycolle | Primeiro gráfico de colunas funcionando corretamente. Demais gráficos e relatórios não estão implementados. | Paulo |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/95a4cccf-c20d-4578-8e69-b9f4ac7a4089" />

<br/><br/><br/>

## CT-08
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-08: Recategorizar receitas e despesas | RF-08 | Verificar se o usuário pode recategorizar receitas e despesas conforme necessário. | 1. Entrar no sistema. <br>2. Acessar o histórico de registros financeiros. <br>3. Selecionar um registro. 4. Alterar a categoria e salvar as alterações. | As alterações devem ser refletidas nos relatórios e gráficos. | Jesiel | Recategorização aplicada com sucesso. | Rafael |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/be780ff2-2e26-43a8-b4df-785e212b6d8c" />

<br/><br/><br/>

## Vídeo CT04 CT05 CT06 CT07 CT08
Este vídeo apresenta a execução dos seguintes casos de teste funcionais:

CT-04: Registrar receitas e despesas 

CT-05: Visualizar saldo e fluxo de caixa

CT-06: Editar e excluir registros financeiros

CT-07: Visualizar gráficos e relatórios financeiros

CT-08: Recategorizar receitas e despesas

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/5981a39b-a743-422b-939a-780b93ca0b63

<br/><br/><br/>

## CT-09
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-09: Definir metas financeiras | RF-09 | Verificar se o usuário consegue definir metas financeiras e acompanhar seu progresso. | 1. Entrar no sistema. <br>2. Acessar a seção de definição de metas. <br>3. Inserir uma meta financeira. <br>4. Acompanhar o progresso da meta. | O sistema deve atualizar o progresso e alertar quando a meta for alcançada. | Rafael | Funcionalidade não implementada. | Jesiel |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/0c923527-e1d5-4ba1-b785-3ac9d21f535d" />

<br/><br/><br/>


## Vídeo CT09
Este vídeo apresenta a execução do seguinte caso de teste funcional:

CT-09: Definir metas financeiras

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/2e35478e-f634-4132-abc0-61c702af1c8b


<br/><br/><br/>


## CT-10
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-10: Oferecer dicas e conteúdos educativos sobre finanças pessoais | RF-13 | Verificar se a aplicação oferece dicas e conteúdos educativos sobre finanças pessoais. | 1. Entrar no sistema. <br>2. Acessar a seção de conteúdos educativos. <br>3. Explorar as dicas e conteúdos disponíveis. | Os conteúdos devem ser relevantes, informativos e atualizados. | Wally | Funcionalidade não implementada. | Nycolle |
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/7350e2a3-d37b-49ff-a5b4-c6da131a69e8" />

<br/><br/><br/>

## Video CT10
Este vídeo apresenta a execução do seguinte caso de teste funcional:

CT-10: Oferecer dicas e conteúdos educativos sobre finanças pessoais

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/7fe32e46-fd16-403a-a8c6-ced433c9a9f6

<br/><br/><br/>


## CT-11
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-11: Incluir, Editar ou excluir contas bancárias| RF-05 | Verificar se o usuário pode incluir, editar ou excluir contas bancárias. | 1. Entrar no sistema. <br>2. Acessar a tela de Contas e Cartões. <br>3. Clicar no botão "ADICIONAR CONTA". <br>4. Inserir as informações de Nome, Tipo de Conta e Saldo Inicial. <br>5. Para editar ou excluir, clicar nos botões "EDITAR" ou "EXCLUIR". | O sistema deve permitir a edição ou exclusão dos registros de maneira precisa e segura. | Raphael | Funcionalidade validada com sucesso. | Wally |

<img width=auto src="https://github.com/user-attachments/assets/b15628ca-ce97-4b7b-8ea0-ece4f4bf3b7d">

<br/><br/><br/>

## Vídeo CT11
Este vídeo apresenta a execução do seguinte caso de teste funcional:

CT-11: Incluir, Editar ou excluir contas bancárias

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/a3a65297-1974-4b38-9491-d416ab662faa

<br/><br/><br/>


## CT-12
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-12: Visualizar histórico detalhado de registros financeiros | RF-15 | Verificar se o usuário pode visualizar um histórico detalhado de registros financeiros, filtrado por período e categoria. | 1. Entrar no sistema. <br>2. Acessar a seção de histórico de registros financeiros. <br>3. Aplicar filtros por período e categoria. <br>4. Observar os registros detalhados exibidos. | O sistema deve apresentar os registros de acordo com os filtros aplicados. | Wally | Histórico exibido corretamente com filtros aplicados. | Raphael |

<img width="auto" alt="image" src="https://github.com/user-attachments/assets/69b83677-fd07-4ef1-8655-aed65173c677" />

<br/><br/><br/>


## Vídeo CT12
Este vídeo apresenta a execução do seguinte caso de teste funcional:

CT-12: Visualizar histórico detalhado de registros financeiros

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/1bf44106-e960-4437-aeca-9c4f2c242bb3


<br/><br/><br/>

## CT-13
| Caso de Teste | Requisitos Associados | Objetivo do Teste | Passos | Critérios de Êxito | Responsável pela Elaboração | Resultados Obtidos | Responsável pela Execução |
|---------------|------------------------|--------------------|--------|---------------------|------------------------------|---------------------|----------------------------|
| CT-13: Cadastrar, editar e excluir dívidas financeiras | RF-16 | Verificar se o usuário consegue cadastrar e editar dívidas financeiras. | 1. Entrar no sistema. <br>2. Acessar a seção Dívidas. <br>3. Inserir a dívida.  <br>4. Visualizar o valor das dívidas cadastradas. | O sistema deve mostrar as dívidas financeiras cadastradas pelo usuário com identificação e valor. | Rafael | Funcionalidade não implementada. | Jesiel |

<img width="auto" alt="image" src="https://github.com/user-attachments/assets/d65c8272-6824-4802-88fa-70d8597fc79d" />

<br/><br/><br/>

## Vídeo CT 13
Este vídeo apresenta a execução do seguinte caso de teste funcional:

CT-13: Cadastrar, editar e excluir dívidas financeiras 

Durante a execução, também são destacados possíveis erros e comportamentos inesperados observados no sistema, com o objetivo de facilitar a análise e correção por parte da equipe de desenvolvimento. 

https://github.com/user-attachments/assets/34ba46c1-0332-4a3b-87cb-7cf6936e517a

<br/><br/><br/>


## USO DO LOCALSTORAGE
Na imagem abaixo demonstramos o uso do localstorage utilizando as tabelas planeja_contas, planeja_transacoes e planeja_usuarios.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/4d75bdc1-c902-4e23-aaab-50f06d6e5c7f" />







