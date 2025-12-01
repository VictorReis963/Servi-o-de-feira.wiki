
# Diagrama de classes

<img width="2200" height="968" alt="uml_white_novo" src="https://github.com/user-attachments/assets/6feb3ee1-3e3f-43a6-b251-d254c8d68d93" />

### breve descrição
O Diagrama de classes demonstra a base estrutural do sistema de assinaturas, revelando a organização e a sinergia entre as partes. A classe Assinatura é central, unindo componentes vitais como o plano selecionado, o carrinho de compras, o local de entrega, o pagamento, o contrato ligado e a concordância do usuário. O Carrinho atua como um recipiente de ItemCarrinho, cada qual remetendo a um Produto do catálogo. O Plano expõe limites e normas usados na verificação do carrinho. O Pagamento envolve a lógica de processamento e precisa do GatewayPagamento para confirmar as transações. O Modelo e o Contrato simbolizam a produção do contrato de adesão. No armazenamento, cada item tem um DAO que cuida da leitura e da gravação de dados nos arquivos CSV. A reunião dessas classes forma a base do sistema: elementos que mostram o domínio, serviços que gerenciam a lógica e DAOs que garantem a persistência, montando um modelo nítido e modular para a criação de assinaturas.


# Diagrama de sequencia

![seqFinal](https://github.com/user-attachments/assets/bc6d91b3-2d7f-476d-a540-df5e774bf505)

### breve explicação

O diagrama ilustra o percurso completo para a geração de uma assinatura, desde o envio inicial dos dados pelo usuário até a gravação definitiva nos arquivos CSV. Inicialmente, a solicitação passa pela interface, pelo controlador e chega ao serviço central, que importa o plano e o catálogo de produtos a partir dos arquivos CSV. Com base nesses dados, o serviço verifica a seleção do usuário e interrompe a operação se identificar alguma irregularidade. Depois, ocorre o processamento do pagamento: o sistema interage com o gateway externo e, caso o pagamento seja negado, registra a ocorrência e finaliza o processo, retornando uma mensagem de erro ao usuário; se for autorizado, o processo avança. A seguir, inicia-se a fase de persistência, onde o sistema armazena a seleção, os produtos, a assinatura, o endereço, a forma de entrega, o termo gerado a partir de um modelo predefinido e o consentimento, sempre empregando a gravação em arquivos CSV. Por fim, o serviço envia ao usuário um comprovante confirmando que a assinatura foi criada com sucesso.
