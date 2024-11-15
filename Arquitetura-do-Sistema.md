## **1. Arquitetura do Sistema**

A arquitetura do sistema **PetConnection** segue o padrão de arquitetura **RESTful** com camadas bem definidas: Frontend, Backend e Banco de Dados. A comunicação entre os componentes é feita por **APIs** que manipulam dados de **usuários**, **animais**, **adoções**, **apadrinhamentos**, **avaliações**, entre outros.

A arquitetura do sistema inclui a utilização de **Spring Boot** para o backend, **ReactJS** para o frontend, **PostgreSQL** para persistência de dados, e **JWT (JSON Web Tokens)** para autenticação e segurança.

### **Fluxo do Sistema**

1. **Cadastro de Usuário e Login**: Usuários podem se cadastrar e realizar login no sistema.
2. **Cadastro de Animais e Abrigos**: Abrigos cadastram animais disponíveis para adoção.
3. **Adoção e Apadrinhamento**: Usuários podem adotar ou apadrinhar animais.
4. **Avaliação de Abrigos e Adoções**: Usuários podem avaliar a experiência de adoção e os abrigos.
5. **Eventos de Adoção**: Abrigos podem criar eventos de adoção para promover a adoção de animais.
