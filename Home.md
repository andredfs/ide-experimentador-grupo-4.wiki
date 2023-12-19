## Grupo 4
* Albert Teixeira Soares - 211035108 
* André Dantas Ferreira Da Silva - 211010468 
* Gabriel Lucas França do Nascimento - 190107111
* Lucas de Almeida Abreu Faria - 170016668
* Rychard Ryan Alves de Moraes - 190095229 

**Scrum master:** Lucas de Almeida Abreu Faria

**Product Owner:** André Dantas Ferreira da Silva

## Funcionalidades Implementadas:

As features de "Tela de Cadastro e Login" desenvolvidas e implementadas, que tem como objetivo as funcionalidades essenciais para o registro e autenticação de usuários.

## Pacotes utilizados

Para a realização da autenticação e cadastro, utilizamos a "gema" [Devise](https://github.com/heartcombo/devise/), implementada em Rails baseada no pacote [Warden](https://github.com/wardencommunity/warden). 

A Devise permite a implementação do backend de todos os requisitos de cadastro e login. 

## Tela de Cadastro:
* Descrição: Implementação de uma interface de usuário para o cadastro de novos usuários.
* Objetivo: Permitir que novos usuários forneçam as informações necessárias para criar uma conta.

### Requisitos:
* Campos obrigatórios: Nome, e-mail, senha encriptada, token de redefinição de senha, timestamp do envio de redefinição de senha, timestamp de criação da conta.
* Validações de dados: Garantir que os dados fornecidos estejam corretos e
atendam aos critérios especificados.
* Confirmação de senha: Solicitar que o usuário confirme a senha para evitar
erros durante o cadastro.
* Opção para alterar dados de cadastro: Após o cadastro, permitir que os
usuários possam atualizar suas informações, como nome, e-mail, etc.

## Tela de Login:
* Descrição: Desenvolvimento de uma interface para permitir que usuários
registrados acessem suas contas.
* Objetivo: Autenticar usuários por meio de credenciais fornecidas durante o
processo de registro.

_Requisitos:_
* Campo de e-mail/username: Permitir que o usuário insira seu e-mail ou nome de usuário durante o login.
* Campo de senha: Solicitar a senha associada à conta para autenticação.
* Funcionalidade de recuperação de senha: Caso o usuário esqueça a senha, permitir a recuperação por meio de um processo seguro.
* Opção para logout: Permitir que os usuários se desconectem de suas contas quando desejarem.
* Expiração da sessão de login: Implementar uma política de expiração automática da sessão após um tempo determinado de inatividade, visando a segurança do usuário.
* Usuários não logados devem ser redirecionados à página de login sempre que tentarem acessar uma rota restrita

## Regras de Negócio:

As regras de negócio associadas às telas de cadastro e login são cruciais para garantir a segurança e integridade do sistema. Algumas regras de negócio importantes incluem:

_Validação de Dados:_
* Todos os dados fornecidos durante o processo de cadastro devem ser validados para garantir integridade.
* Senhas devem atender a requisitos mínimos de segurança.

_Autenticação Segura:_
* A autenticação de usuários deve ser segura, usando práticas como hash de senha e proteção contra ataques de força bruta.

## Responsáveis pelas funcionalidades:
Todos os integrantes do grupo estão trabalhando em conjunto no desenvolvimento das telas.

## Política de Branching:
Fica definido que o grupo utilizará uma branch por sprint, na qual serão commitadas todas as mudanças implementadas no repositório durante aquela sprint. Após o fim da última sprint, será feito um pull request da branch mais recente para a branch main do repositório original do projeto

## Progresso
### Sprint 1:
- Foi especificado o BDD para as funcionalidades que serão implementadas nas sprints seguintes
- Criados os arquivos `Cadastro.feature` e `Login.feature` para documentar esses cenários e seus desdobramentos

### Sprint 2:
- Foi implementada e configurada a gema `devise`, que será usada para gerenciamento de autenticação e cadastro na plataforma
- Foi criado um app react para renderizar os componentes utilizados nas telas de cadastro e login
- Ainda não foi possível configurar corretamente o `tailwind` para estilizar os componentes do frontend
- Foram resolvidas com sucesso as issues [#1](https://github.com/andredfs/ide-experimentador-grupo-4/issues/1), [#4](https://github.com/andredfs/ide-experimentador-grupo-4/issues/4), [#5](https://github.com/andredfs/ide-experimentador-grupo-4/issues/5) e [#6](https://github.com/andredfs/ide-experimentador-grupo-4/issues/6). Portanto, é possível a um usuário se cadastrar na plataforma, fazer login, redefinir sua senha e fazer logout.
- Foi criado o [board no Zenhub](https://app.zenhub.com/workspaces/engineering-team-656d03e23b91290028f1d2dc?invite=KRQk5gpH11C1rRrA2cBdUYhV) para documentar o andamento do projeto
- Não foi possível implementar os testes RSpec para as funcionalidades desenvolvidas devido a erros no Capybara enfrentados por todos os grupos
#### Próximos passos
- Corrigir a configuração do tailwind e estilizar corretamente as páginas de acordo com o Figma
- Resolver a configuração das ferramentas de testes para que seja possível implementar os testes unitários
- Finalizar a implementação das issues [#3](https://github.com/andredfs/ide-experimentador-grupo-4/issues/3) e [#7](https://github.com/andredfs/ide-experimentador-grupo-4/issues/7)

### Sprint 3:
- Foram corrigidas todas as pendências da Sprint 2 documentadas acima
- Foram criados os testes RSpec contemplando as features de cadastro e login, também considerando casos de falha
  - Cadastro: criação de usuários e recuperação de senha
  - Login: sign in e sign out do usuário
- Foi gerada a documentação RDoc de todo o projeto
- Foram implementados os arquivos de `step_definitions` para o Cucumber
- Tanto para os testes rspec quanto para o Cucumber foram utilizados as gemas Faker e Factory Bot para simular a criação de usuários bem como a interação com as features
- Atualizado quadro Kanban no [Zenhub](https://app.zenhub.com/workspaces/engineering-team-656d03e23b91290028f1d2dc?invite=KRQk5gpH11C1rRrA2cBdUYhV)
- Com isso, finalizou-se a implementação de todas as issues propostas, que funcionam corretamente na aplicação local e possuem cobertura de testes RSpec e Cucumber + Capybara

## Dificuldades e melhorias futuras:
- A Maior dificuldade encontrada foi o acesso às rotas e métodos da gema Devise. Por questão de segurança, e gema não permite que o desenvolvedor acesse a lógica e os controladores das features com facilidade. Em particular, o Devise não permite que o Cucucmber e os componentes React enviem chamadas com método DELETE ou POST em diversas rotas. Por esse motivo, o inicializador da gema devise.rb foi modificado para permitir acessar métodos como sign_out por meio de request GET, o que não é ideal. Também por esse motivo, o teste Cucumber não é redirecionado imediatamente após efetuar um login com sucesso pois não consegue acessar o request POST, então o teste foi implementado de modo a forçar o redirecionamento à pagina inicial.
- Não foi possivel rodar a análise ciclomática do Saikuro, provavelmente por problemas de versionamento
- A segunda maior dificuldade foi o funcionamento do chromedriver para rodar os testes Cucumber no wsl 2. Por motivos ainda desconhecidos o Cucumber não consegue se conectar ao chromedriver e a saída utilizada foi instalar o chrome nativamente no wsl 2.
- A documentação rdoc está incompleta devido a problemas com o env.rb que chama o chromedriver. Talvez devido ao mesmo problema acima, portanto o env.rb assim como todos os métodos que dependem deste arquivo estão incompletos no rdoc.