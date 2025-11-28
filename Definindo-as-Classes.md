
#  **1. O cenário**

O caso de uso é: **Assinar Serviço de assinatura da Feira**.

Envolve: Assinante → escolhe plano → escolhe frutas/legumes/verduras → sistema monta cesta → valida endereço → valida pagamento → gera assinatura.

**observação: Algumas classe são implícita como por exemplo os termos de serviço**


#  **2. candidatos a classes**


* Assinante
* Sistema
* Celular
* SMS
* Código
* Plano de assinatura
* Opção
* Relação de planos
* Itens
* Fruta
* Legumes
* Verduras
* Quantidade
* Cesta da semana
* Endereço
* Produtos
* Compra
* Pagamento
* Cartão de crédito
* Operadora de cartão
* Protocolo
* Entrega
* Catálogo
* Status
* Preferências de entrega
* Assinatura


#  3. Lista de classes candidatas.

* Assinante
* Celular
* SMS
* Código
* Plano
* OpçãoPlano
* Item
* Fruta
* Legume
* Verdura
* QuantidadeItem
* Cesta
* Produto
* Endereço
* Compra
* Pagamento
* Cartão
* OperadoraCartão
* Protocolo
* Entrega
* Catálogo
* Status
* Assinatura


# **4. Candidatos a classes(filtrados)**

### Mantidas 

* **Assinante**
* **Plano**
* **Produto**
* **Cesta**
* **ItemCesta** (produto + quantidade)
* **Endereço**
* **Pagamento**
* **Cartão**
* **Assinatura**
* **Entrega**
* **Catálogo** (catálogo da semana)

### **Classes implícitas** (que não são citadas na descrição do projeto)

* **Termo** (documento atual que o usuário deve aceitar)

* **Template** (estrutura do termo; versão)

* **TemplateType** (tipo do termo)

* **ItemTermo** (cada cláusula/elemento do termo)

* **Consentimento** (assinante -> termo aprovado)

* **ConsentimentoItem** (aceite individual de cada cláusula)



# **5. Associações**

EU vou mostrar cada relação com:

* **tipo da seta** (associação, agregação, composição)
* **verbo**
* **justificativa curta**

---

### **Assinante - realiza -> Assinatura**

 **Associação simples** (linha normal)

Justificativa: Assinatura existe sem herança nem parte-todo do assinante.

---

### **Assinatura - usa -> Plano**

 **Associação simples**

Justificativa: Plano não pertence à assinatura, apenas é referenciado.

---

### **Assinatura - possui -> Cesta**

 **Composição** (losango preenchido)

Justificativa: A cesta só existe *dentro da assinatura*. Sem assinatura, não faz sentido ter cesta.

---

### **Cesta - contém -> ItemCesta**

 **Composição**

Justificativa: Itens da cesta só existem enquanto a cesta existir.

---

### **ItemCesta - refere-se a -> Produto**

 **Associação simples**

Justificativa: Produto existe independente do item da cesta.

---

### **Assinatura - tem -> Endereço**

 **Composição**

Justificativa: Endereço de entrega **pertence à assinatura** no contexto da compra daquela semana.

---

### **Assinatura - gera -> Pagamento**

 **Composição**

Justificativa: O Pagamento é a parte obrigatória do processo de assinatura.

---

### **Pagamento  - utiliza -> Cartão**

 **Associação simples**

Justificativa: Cartão não é criado pela assinatura (é só usado).

---

### **Assinatura - possui -> Entrega**

 **Composição**

Justificativa: A entrega é a parte integrante da execução da assinatura.

---

### **Catálogo - lista -> Produto**

**Agregação** (losango vazio)

Justificativa: Produto existe independente, mas Catálogo agrupa.

---

### **Plano - limita-> Produto**

**Associação simples**

Justificativa: Plano não “contém” produto; apenas impõe regras sobre ele.

---

### **Assinatura —exige -> Consentimento**

**Associação simples**

justificativa: Cada assinatura precisa de um consentimento para validar termos.
---

### **Consentimento —possui-> ConsentimentoItem**

**Composição**

---

### **ConsentimentoItem —refere-se a-> ItemTermo**

**Associação simples**

---

### **Termo —baseado em→ Template**

**Composição**

---

### **Template —contém-> ItemTermo**

**Composição**

---

### **Template —usa-> TemplateType**

**Associação simples**

---

# **6. Propriedades relevantes (com modificadores de acesso)**

### **Assinante**

* **private String nome**
* **private String celular**
* **private String email**


### **Plano**

* **private int id**
* **private String nome**
* **private int qtdFrutasPermitidas**
* **private int qtdLegumesPermitidos**
* **private int qtdVerdurasPermitidas**
* **private double precoSemanal**


### **Produto**

* **private int id**
* **private String nome**
* **private String tipo** (fruta/legume/verdura)

### **ItemCesta**

* **private int quantidade**

### **Cesta**

* **private String semanaReferencia**
* **private String status**

### **Assinatura**

* **private int id**
* **private String dataInicio**
* **private String status**
* **private String protocolo**

### **Endereço**

* **private String rua**
* **private String numero**
* **private String cidade**
* **private String cep**

### **Pagamento**

* **private double valor**
* **private String status**

### **Cartão**

* **private String numero**
* **private String validade**
* **private String nomeTitular**

### **Entrega**

* **private String dataPrevista**
* **private String janelaEntrega**

### **Catálogo**

* **private String semana**
* **private List<Produto> listaDeProdutos**

### **Template**
* **preivate int id**
* **private String status**
* **private Date creationDateTime**
* **public boolean isAtivo() **

### **TemplateType**
* **private String type**

### **Item termo**
private int id 
private String status
private date creationDateTime
public boolean isAtivo():

### ** Termo **
private int id
private date creationDateTime
public termo gerarNovo(template : Template)

### **Consentimento**
private int id
private date data 
private String status
Public void aceitar()
Public boolean validar()

### **ConsentimentoItem**
private boolean aceite
public void aceitar() : void




#  **7. Cardinalidades (quantidades)**

Explicação simples:

* 1 Assinante **faz** 1..N Assinaturas
* 1 Assinatura **usa** 1 Plano
* 1 Assinatura **tem** 1 Cesta
* 1 Cesta **tem** 1..N Itens
* 1 ItemCesta **refere-se a** 1 Produto
* 1 Assinatura **tem** 1 Endereço
* 1 Assinatura **gera** 1 Pagamento
* 1 Pagamento **usa** 1 Cartão
* 1 Catálogo **contém** N Produtos
* 1 Assinatura **gera** 1 Entrega
* 1 Assinatura → 1 Consentimento
* 1 Consentimento → 1..N ConsentimentoItem
* 1 ConsentimentoItem → 1 ItemTermo
* 1 Template → 1..N ItemTermo
* 1 Termo → 1 Template
* 1 Template → 1 TemplateType

