# Plano de Testes de Software

Os testes funcionais a serem realizados na aplicação são descritos a seguir.

<table>
 <tr>
  <th>Caso de Teste</th>
  <th>Requisitos Associados</th>
  <th>Objetivo do Teste</th>
  <th>Passos</th>
  <th>Critérios de Êxito</th>
  <th>Responsável pela elaboração do caso de Teste</th>
 </tr>
 <tr>
  <td>CT-01: Verificar o cadastro de usuários</td>
  <td>RF-01</td>
  <td>Verificar se o cadastro de usuário está sendo realizado corretamente.</td>
  <td>
   <ol>
    <li>Acessar o navegador.</li>
    <li>Informar o endereço do site.</li>
    <li>Clicar em 'Cadastre-se'.</li>
    <li>Preencher o formulário com nome, e-mail e senha.</li>
    <li>Clicar em 'Cadastrar'.</li>
   </ol>
  </td>
  <td>O sistema deve validar os dados e apresentar a mensagem 'Usuário cadastrado com sucesso'.</td>
  <td>Paulo</td>
 </tr>
 <tr>
  <td>CT-02: Verificar o login de usuários</td>
  <td>RF-02</td>
  <td>Verificar se o login é realizado com sucesso.</td>
  <td>
   <ol>
    <li>Acessar o navegador.</li>
    <li>Informar o endereço do site.</li>
    <li>Clicar em 'Entrar'.</li>
    <li>Preencher os dados de login (e-mail e senha).</li>
    <li>Clicar em 'Entrar'.</li>
   </ol>
  </td>
  <td>O sistema deve validar as credenciais e redirecionar para o dashboard do usuário.</td>
  <td>Nycolle</td>
 </tr>
 <tr>
  <td>CT-03: Recuperar senha de usuário</td>
  <td>RF-03</td>
  <td>Verificar se o usuário consegue recuperar a senha através do e-mail.</td>
  <td>
   <ol>
    <li>Acessar o navegador.</li>
    <li>Informar o endereço do site.</li>
    <li>Clicar em 'Esqueci minha senha'.</li>
    <li>Informar o e-mail cadastrado.</li>
   </ol>
  </td>
   </td>
  <td>O sistema deve retornar à tela de login após o envio do e-mail.</td>
  <td>Raphael </td>
 </tr>
 <tr>
  <td>CT-04: Registrar receitas e despesas</td>
  <td>RF-04</td>
  <td>Verificar o registro de receitas e despesas com valor, data e categoria.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a opção para registrar receita/despesa.</li>
    <li>Informar valor, data e categoria.</li>
    <li>Salvar o registro.</li>
   </ol>
  </td>
  <td>O sistema deve salvar o registro corretamente e exibir confirmação.</td>
  <td>Jesiel</td>
 </tr>
 <tr>
  <td>CT-05: Visualizar saldo e fluxo de caixa</td>
  <td>RF-06</td>
  <td>Verificar se o saldo disponível e o fluxo da caixa são exibidos em tempo real.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar o dashboard financeiro.</li>
    <li>Observar o saldo e o fluxo apresentados.</li>
   </ol>
  </td>
  <td>O sistema deve mostrar o saldo e fluxo atualizados corretamente.</td>
  <td>Rafael</td>
 </tr>
 <tr>
  <td>CT-06: Editar e excluir registros financeiros</td>
  <td>RF-14</td>
  <td>Verificar se o usuário pode editar e excluir registros financeiros.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar o histórico de registros.</li>
    <li>Selecionar um registro.</li>
    <li>Editar os dados e salvar ou excluir o registro.</li>
   </ol>
  </td>
  <td>O sistema deve atualizar ou remover o registro conforme a ação.</td>
  <td>Wally</td>
 </tr>
 <tr>
  <td>CT-07: Visualizar gráficos e relatórios financeiros</td>
  <td>RF-07</td>
  <td>Verificar se os gráficos e relatórios financeiros são exibidos corretamente na dashboard.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a dashboard financeira.</li>
    <li>Observar os gráficos e relatórios apresentados.</li>
   </ol>
  </td>
  <td>Os gráficos e relatórios financeiros devem refletir os dados corretamente e estar formatados de maneira clara e compreensível.</td>
  <td>Nycolle</td>
 </tr>
 <tr>
  <td>CT-08: Recategorizar receitas e despesas</td>
  <td>RF-08</td>
  <td>Verificar se o usuário pode recategorizar receitas e despesas conforme necessário.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar o histórico de registros financeiros.</li>
    <li>Selecionar um registro.</li>
    <li>Alterar a categoria e salvar as alterações.</li>
   </ol>
  </td>
  <td>As alterações na categorização devem ser refletidas nos relatórios e gráficos financeiros.</td>
  <td>Jesiel</td>
 </tr>
 <tr>
  <td>CT-09: Definir metas financeiras</td>
  <td>RF-09</td>
  <td>Verificar se o usuário consegue definir metas financeiras e acompanhar seu progresso.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a seção de definição de metas.</li>
    <li>Inserir uma meta financeira.</li>
    <li>Acompanhar o progresso da meta.</li>
   </ol>
  </td>
  <td>O sistema deve atualizar o progresso da meta e alertar o usuário quando alcançada.</td>
  <td>Rafael</td>
 </tr>
  <td>CT-10: Oferecer dicas e conteúdos educativos sobre finanças pessoais</td>
  <td>RF-13</td>
  <td>Verificar se a aplicação oferece dicas e conteúdos educativos sobre finanças pessoais.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a seção de conteúdos educativos.</li>
    <li>Explorar as dicas e conteúdos disponíveis.</li>
   </ol>
  </td>
  <td>Os conteúdos devem ser relevantes, informativos e atualizados.</td>
  <td>Paulo</td>
 </tr>
 <tr>
  <td>CT-11: Incluir, editar ou excluir contas bancárias</td>
  <td>RF-05</td>
  <td>Verificar se o usuário pode incluir, editar ou excluir contas bancárias. </td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a tela de Contas e Cartões.</li>
    <li>Clicar no botão "ADICIONAR CONTA".</li>
    <li>Inserir as informações de Nome, Tipo de Conta e Saldo Inicial.</li>
    <li>Para editar ou excluir, clicar nos botões "EDITAR" ou "EXCLUIR". </li>
   </ol>
  </td>
  <td>O sistema deve permitir a inclusão, edição ou exclusão das contas bancárias do usuário.</td>
  <td>Raphael</td>
 </tr>
 <tr>
  <td>CT-12: Visualizar histórico detalhado de registros financeiros</td>
  <td>RF-15</td>
  <td>Verificar se o usuário pode visualizar um histórico detalhado de registros financeiros, filtrado por período e categoria.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a seção de histórico de registros financeiros.</li>
    <li>Aplicar filtros por período e categoria.</li>
    <li>Observar os registros detalhados exibidos.</li>
   </ol>
  </td>
  <td>O sistema deve apresentar os registros de acordo com os filtros aplicados, garantindo precisão e organização.</td>
  <td>Wally</td>
 </tr>
   <td>CT-13: Cadastrar, editar e excluir dívidas financeiras</td>
  <td>RF-16</td>
  <td>Verificar se o usuário consegue cadastrar e editar dívidas financeiras.</td>
  <td>
   <ol>
    <li>Entrar no sistema.</li>
    <li>Acessar a seção Dívidas.</li>
    <li>Inserir a dívida </li>
    <li>Visualizar o valor das dívidas cadastradas.</li>
   </ol>
  </td>
  <td>O sistema deve mostrar as dívidas financeiras cadastradas pelo usuário com identificação e valor.</td>
  <td>Rafael</td>
</table>



