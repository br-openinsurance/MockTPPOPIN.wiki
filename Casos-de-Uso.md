## O que é possível testar usando o Mock TPP

O Mock TPP permite que participantes do ecossistema Open Insurance Brasil testem fluxos baseados nos papéis técnicos definidos na regulamentação. Esses papéis são:

- **Iniciador:** responsável por realizar chamadas para obtenção de dados.
- **Transmissor:** responsável por disponibilizar e transmitir dados a outros participantes.

Atualmente, o Mock TPP contempla o papel de iniciador de dados. Abaixo, explicamos o que pode ser testado.

### 1. Caso de Uso: Testar fluxo de iniciação usando o Mock TPP como uma transmissora de dados

O Mock TPP não implementa o papel de iniciadora. Essa funcionalidade é contemplada pelo Mock OPIN, disponível em https://github.com/br-openinsurance/MockOPIN.

### 2. Caso de Uso: Testar fluxo de transmissão usando o Mock OPIN como uma iniciadora
O Mock TPP simula um Third Party Provider. Isso permite que o participante teste seu papel de transmissor, realizando chamadas para consumir dados disponíveis pela sua implementação.

Exemplo de uso:

> Um participante atua como transmissor e utiliza o Mock TPP como iniciador de um fluxo de API no servidor de autorização do participante. Assim, é possível verificar como sua aplicação disponibiliza e transmite os dados de seguros para o Mock TPP.

Esse fluxo pode ser testado diretamente com o Mock TPP. Para mais informações sobre quais fluxos de APIs estão disponíveis, acesse [APIs Disponíveis](https://github.com/br-openinsurance/MockTPPOPIN/wiki/APIs-Dispon%C3%ADveis).