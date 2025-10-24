Esta página apresenta um guia completo para a utilização o Mock TPP.

## Onde encontrar o Mock OPIN

O Mock TPP está disponível como um projeto open source neste repositório e também está deployado para uso geral. A versão deployada do Mock TPP está disponível em: https://tpp.mockinsurance.opinbrasil.com.br/.

### Passo a Passo:

1. **Verifique se a API que você deseja executar a jornada estão disponíveis no Mock TPP** através da consulta à página [APIs Disponíveis](https://github.com/br-openinsurance/MockTPPOPIN/wiki/APIs-Dispon%C3%ADveis).
2. Acesse o Mock TPP em https://tpp.mockinsurance.opinbrasil.com.br/
3. Clique em **“Fazer Login com Diretório”**.
4. Será exibida uma lista de todos os servidores de autorização das organizações que você faz parte. Selecione qual servidor deseja usar
5. Clique o fluxo que deseja executar no servidor selecionado
6. Preencha as informações necessárias para a criação do consentimento e clique em **“Criar Consentimento”**.
7. Faça as consultas aos endpoints da API desejados

### Logs (entenda o passo a passo e facilite chamados)

A seção **Logs** exibe, em ordem cronológica, os eventos do fluxo (ex.: *flow initialized*, *creating consent*, *consent successfully created*, *received authorization response*, *flow successfully authorized*).  
Isso ajuda a entender o que aconteceu em cada etapa do fluxo e é útil para entendimento e auxílio na explicação de chamados, caso necessário.

> **Dica para abrir um chamado:** copie os logs (preferencialmente com **Copiar Tudo**) e anexe ao ticket, informando o fluxo/servidor utilizados. Isso acelera a análise.