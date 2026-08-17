# Especificação do Projeto

## Perfis de Usuários
| **Perfil**                       | **Descrição**                                                                                      | **Necessidades**                                                                                                                                                         |
|----------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Perfil 01: Jovens Adultos (16-25 anos)**   | Jovens em início de vida acadêmica ou profissional que precisam aprender a gerenciar seu dinheiro de forma consciente e eficiente. | 1. Ferramenta simples e intuitiva para acompanhar receitas e despesas mensais. <br> 2. Educação financeira básica para tomar decisões mais conscientes sobre o uso do dinheiro. <br> 3. Controle financeiro acessível para evitar gastos desnecessários e dívidas. <br> 4. Orientação sobre como começar a investir e construir uma reserva financeira. <br> 5. Dicas práticas para equilibrar despesas e evitar problemas financeiros futuros. |
| **Perfil 02: Adultos (26+ anos)**          | Pessoas que desejam melhorar sua organização financeira, sair de um ciclo de endividamento ou otimizar seus investimentos. | 1. Planejamento financeiro para gerenciar melhor os gastos e evitar novas dívidas. <br> 2. Métodos eficazes para organização do orçamento e controle de despesas. <br> 3. Estratégias para criação de metas financeiras de curto, médio e longo prazo. <br> 4. Sugestões de investimentos adequados ao perfil financeiro de cada usuário. <br> 5. Material educativo para aprimorar o conhecimento sobre economia e finanças pessoais. |
| **Perfil 03: Pessoas negativadas**          | Indivíduos com restrições financeiras que precisam reorganizar suas finanças, renegociar dívidas e recuperar o equilíbrio econômico. | 1. Orientação sobre como renegociar dívidas e sair da inadimplência. <br> 2. Ferramentas para controle rigoroso das finanças e recuperação do crédito. <br> 3. Dicas práticas para evitar novas dívidas e manter um orçamento equilibrado. <br> 4. Apoio para reconstrução da estabilidade financeira com hábitos mais saudáveis. <br> 5. Sugestões de planejamento financeiro para evitar problemas futuros. |



## Histórias de Usuários

| **Quem**                       | **O Que**                                    | **Porque**                                                                                                  |
|---------------------------------|---------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **Endividado**                  | Acompanhar meus gastos | Quero parar de pagar juros altos e ver meu saldo positivo. Preciso de ajuda para renegociar dívidas e criar um plano financeiro sustentável. |
| **Pessoas Negativadas**     | Entender melhor meus gastos essenciais e não essenciais | Gasto todo meu salário antes do fim do mês e quero entender para onde ele vai, aprendendo a economizar sem abrir mão do essencial. |
| **Empreendedor desorganizado** | Administrar melhor as contas a receber e contas a pagar | Misturo minhas finanças pessoais e empresariais, o que me faz perder dinheiro. Preciso de um sistema eficiente para separar gastos e planejar meu crescimento. |
| **Investidor iniciante**        | Assistir vídeos aulas com instruções e dicas de investimentos com base no meu perfil | Já tentei investir algumas vezes, mas sempre fico perdido com tantas opções. Quero um guia que me ajude a tomar decisões inteligentes sem precisar ser um expert em economia. |
| **Aposentado preocupado**       | Acompanhar meu orçamento | Para acompanhar meus gastos e garantir que minha aposentadoria seja suficiente diante do aumento dos preços. Preciso de um planejamento financeiro que me traga segurança e tranquilidade. |


## Requisitos do Projeto

### Requisitos Funcionais

| **ID**    | **Descrição**                                                                                                                                       | **Prioridade** |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| RF-01 | A aplicação deve permitir ao usuário criar uma conta informando nome, e-mail e senha.                                                              | ALTA           |
| RF-02   | A aplicação deve permitir ao usuário fazer login utilizando e-mail e senha cadastrados.                                                           | ALTA           |
| RF-03   | A aplicação deve permitir ao usuário recuperar a senha por meio do e-mail cadastrado.                                                              | ALTA           |
| RF-04   | A aplicação deve permitir ao usuário registrar receitas e despesas, informando valor, data e categoria (exemplo: Alimentação, Transporte, Lazer, Saúde, Educação, etc.). | ALTA           |
| RF-05   | A aplicação deve permitir ao usuário cadastrar contas bancárias e formas de pagamento (cartão de crédito, débito, dinheiro, Pix).                 | ALTA           |
| RF-06   | A aplicação deve permitir ao usuário visualizar o saldo disponível e fluxo de caixa em tempo real.                                                 | ALTA           |
| RF-07   | A aplicação deve oferecer uma dashboard com gráficos e relatórios financeiros baseados nos registros do usuário.                                   | MÉDIA          |
| RF-08   | A aplicação deve permitir ao usuário categorizar e recategorizar receitas e despesas (exemplo: Alimentação, Transporte, Lazer, Saúde, Educação, etc.). | ALTA           |
| RF-09   | A aplicação deve permitir ao usuário definir metas financeiras e acompanhar seu progresso.                                                         | ALTA           |
| RF-10   | A aplicação deve permitir ao usuário alertar sobre vencimentos.                                                                                   | ALTA           |
| RF-11   | A aplicação deve permitir ao usuário configurar lembretes financeiros, como notificações para pagamento de contas e recebimento de salário.        | MÉDIA          |
| RF-12   | A aplicação deve permitir ao usuário exportar dados financeiros para planilhas em formato CSV ou PDF.                                              | MÉDIA          |
| RF-13   | A aplicação deve oferecer dicas e conteúdos educativos sobre finanças pessoais.                                                                  | MÉDIA          |
| RF-14   | A aplicação deve permitir ao usuário editar ou excluir registros financeiros cadastrados.                                                        | ALTA           |
| RF-15   | A aplicação deve permitir ao usuário visualizar um histórico detalhado de registros financeiros filtrado por período e categoria.                  | ALTA           |
| RF-16   | A aplicação deve permitir ao usuário inserir, editar e excluir dívidas financeiras.                                                                  | BAIXA          |
| RF-17   | A aplicação deve oferecer inicialmente um modo simplificado para iniciantes, com um tutorial interativo.                                           | ALTA           |
| RF-18   | A aplicação deve oferecer modos para diferentes perfis de conhecimento financeiro (iniciante, médio, avançado) com funcionalidades, tipos de entradas e saídas, indicações de aplicações a depender do perfil. | BAIXA          |


**Prioridade: Alta / Média / Baixa. 

### Requisitos não Funcionais

[Utilize o modelo de tabela abaixo para apresentar os requisitos não-funcionais]

|ID      | Descrição               |Prioridade |
|--------|-------------------------|----|
| RNF-01 |  A aplicação deve ser acessível via navegador web (Google Chrome - versão 120 ou superior, Firefox - versão 120 ou superior, Edge - versão 120 ou superior, Safari - versão 15 ou superior) | ALTA | 
| RNF-02 |  A aplicação deve ser responsiva, garantindo uma boa experiência em dispositivos móveis e desktops. | ALTA | 
| RNF-03 | A aplicação deve utilizar autenticação segura, com suporte ao protocolo HTTPS e mecanismos modernos de autenticação, como JWT (JSON Web Token) ou OAuth 2.0, garantindo que as credenciais dos usuários sejam transmitidas de forma segura e que as senhas sejam armazenadas em formato criptografado. | ALTA |
| RNF-04 |	A aplicação deve ter um tempo de resposta inferior a 2 segundos na navegação entre páginas.|	ALTA |
| RNF-05 | A aplicação deve garantir proteção contra ataques de injeção SQL e XSS.	| ALTA |
| RNF-06 | A interface deve ser intuitiva e acessível, com bom contraste de cores e usabilidade facilitada.	| MÉDIA |
| RNF-07 | A aplicação deve permitir backup automático dos dados do usuário.	| MÉDIA |
| RNF-08 | A aplicação deve permitir integração com serviços externos, como Google Drive ou Dropbox, para exportação de dados.	| BAIXA |
| RNF-09 | A aplicação deve ter um modo noturno, garantindo conforto visual aos usuários.	| BAIXA | 
| RNF-10 | A aplicação deve permitir o registro financeiro offline e, ao reconectar à internet, sincronizar automaticamente os dados com o banco de dados. | MÉDIA |


**Prioridade: Alta / Média / Baixa. 

