
#  **1. O cenário**

O caso de uso é: **Assinar Serviço de assinatura da Feira**.
Envolve: Assinante → escolhe plano → escolhe frutas/legumes/verduras → sistema monta cesta → valida endereço → valida pagamento → gera assinatura.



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


#  **3. Lista de classes candidatas **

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



#  **5. Associações (nomeadas com verbos)**


* Assinante **realiza** Assinatura
* Assinatura **usa** Plano
* Assinatura **possui** Cesta
* Cesta **contém** ItemCesta
* ItemCesta **refere-se a** Produto
* Assinatura **tem** Endereço
* Assinatura **gera** Pagamento
* Pagamento **utiliza** Cartão
* Assinatura **possui** Entrega
* Catálogo **lista** Produto
* Plano **limita** Produto (quantidades permitidas por categoria)

#  **6. Propriedades relevantes (atributos por classe)**

### **Assinante**

* nome
* celular
* email

### **Plano**

* id
* nome
* qtdFrutas
* qtdLegumes
* qtdVerduras
* preçoSemanal

### **Produto**

* id
* nome
* tipo (fruta/legume/verdura)

### **ItemCesta**

* quantidade

### **Cesta**

* semanaReferencia
* status

### **Assinatura**

* id
* dataInicio
* status
* protocolo

### **Endereço**

* rua
* número
* cidade
* cep

### **Pagamento**

* valor
* status

### **Cartão**

* numero
* validade
* nomeTitular

### **Entrega**

* dataPrevista
* janelaEntrega

### **Catálogo**

* semana
* listaDeProdutos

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

