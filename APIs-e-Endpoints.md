## **2. APIs e Endpoints**

Aqui estão os principais **endpoints** da API do PetConnection:

### **2.1 Cadastro de Documento**

- **Endpoint:** `/api/documentos/cadastrar`
- **Método HTTP:** `POST`
- **Descrição:** Registra um novo documento para o usuário.
- **Requisição:**
  ```json
  {
    "usuarioId": 1,
    "tipoDocumentoId": 2,
    "dataEmissao": "2024-11-01",
    "numero": "123456789",
    "descricao": "Documento de Identidade"
  }
* Resposta
{
  "id": 1,
  "usuarioId": 1,
  "tipoDocumentoId": 2,
  "dataEmissao": "2024-11-01",
  "numero": "123456789",
  "descricao": "Documento de Identidade"
}
* Status: 201 Created
