. Arquitetura do Sistema
Visão Geral
O PetConnection é um sistema voltado para facilitar o processo de adoção de animais, promovendo também o apadrinhamento e eventos de adoção. O sistema é composto por três camadas principais:

Frontend: A interface do usuário, construída com ReactJS, onde os usuários podem visualizar, adotar ou apadrinhar animais, bem como avaliar abrigos e eventos.
Backend: Implementado com Spring Boot, expõe APIs RESTful para manipulação de dados de usuários, animais, adoções, apadrinhamentos, avaliações e outros.
Banco de Dados: Utiliza PostgreSQL para persistência dos dados, com um conjunto de tabelas que relacionam usuários, animais, adoções, apadrinhamentos e eventos.
Autenticação e Segurança: Utiliza JWT (JSON Web Tokens) para autenticação e autorização, garantindo que apenas usuários autenticados possam realizar determinadas ações (como adotar ou apadrinhar animais).
Testes Automatizados: Os testes automatizados são realizados utilizando RestAssured para testes de APIs e Postman para testes de integração e verificação da funcionalidade.
Diagrama de Arquitetura
A arquitetura do sistema segue um padrão de microservices com a comunicação entre o frontend e o backend através de APIs RESTful. O diagrama abaixo descreve o fluxo entre os principais componentes:

plantuml
Copiar código
@startuml
actor Usuario
actor Abrigo

Usuario -> (Cadastro)
Usuario -> (Visualizar Animais)
Usuario -> (Solicitar Adoção)
Usuario -> (Apadrinhar Animal)
Usuario -> (Avaliar Abrigo)
Abrigo -> (Cadastrar Animal)
Abrigo -> (Cadastrar Evento)
Abrigo -> (Gerenciar Adoções)

(Cadastro) --> (Banco de Dados)
(Visualizar Animais) --> (Banco de Dados)
(Solicitar Adoção) --> (Banco de Dados)
(Apadrinhar Animal) --> (Banco de Dados)
(Avaliar Abrigo) --> (Banco de Dados)
(Cadastrar Animal) --> (Banco de Dados)
(Cadastrar Evento) --> (Banco de Dados)
(Gerenciar Adoções) --> (Banco de Dados)
@enduml
Fluxo do Sistema
Cadastro e Login de Usuários: Usuários se cadastram e realizam login para acessar a plataforma.
Cadastro de Animais e Abrigos: Os abrigos cadastram animais disponíveis para adoção e gerenciam informações sobre os eventos de adoção.
Solicitação de Adoção: O usuário solicita a adoção de um animal, que é aprovado ou rejeitado com base em determinados critérios.
Apadrinhamento: O usuário pode escolher apadrinhar um animal financeiramente, ajudando com custos relacionados ao abrigo.
Avaliação de Adoções e Abrigos: Após a adoção, o usuário pode avaliar tanto o abrigo quanto o processo de adoção.
Eventos de Adoção: Os abrigos organizam eventos de adoção, e os usuários podem participar.