## Diagrama Casos de Uso

O Diagrama de Casos de Uso representa as principais interações entre os atores do sistema e as funcionalidades disponibilizadas pela aplicação de micromobilidade urbana.

Os casos de uso foram definidos com base nos requisitos funcionais, regras de negócio e requisitos não funcionais descritos no projeto.

<img width="550" height="745" alt="image" src="https://github.com/user-attachments/assets/ea865498-7b7d-4a20-a48d-3050af9539f3" />


## UC-01: Consultar Veículos Disponíveis

**Identificação**
UC-01: Consultar Veículos Disponíveis

**Função**
Permitir que o usuário visualize os veículos disponíveis no mapa, incluindo informações relacionadas ao nível de bateria e disponibilidade para utilização.

**Atores**
Usuário.

**Pré-condição**
- O usuário deve estar autenticado no sistema.
- O sistema deve possuir conexão com os serviços de localização.
- Devem existir veículos cadastrados e disponíveis na plataforma.

**Pós-condição**
- A lista de veículos disponíveis é exibida ao usuário.
- O nível de bateria e localização dos veículos ficam disponíveis para consulta.

**Fluxo principal**
1. O usuário acessa a área de visualização de veículos.
2. O sistema consulta os veículos disponíveis.
3. O sistema obtém informações de localização e bateria.
4. O sistema exibe os veículos disponíveis no mapa.
5. O usuário visualiza os detalhes dos veículos disponíveis.

**Fluxo alternativo**
- Nenhum veículo disponível:
- O sistema informa que não existem veículos disponíveis na região consultada.
- Falha de localização:
- O sistema informa indisponibilidade temporária dos serviços de localização.

## UC-02: Reservar Veículo

**Identificação**
UC-02: Reservar Veículo

**Função**
Permitir que o usuário reserve temporariamente um veículo antes de iniciar sua utilização.

**Atores**
Usuário.

**Pré-condição**
- O usuário deve estar autenticado no sistema.
- O veículo deve estar disponível para reserva.

**Pós-condição**
- O veículo é marcado como reservado.
- O tempo de reserva é iniciado.

**Fluxo principal**
- O usuário seleciona um veículo disponível.
- O sistema verifica a disponibilidade do veículo.
- O sistema registra a reserva temporária.
- O sistema altera o estado do veículo para “Reservado”.
- O sistema informa sucesso na reserva.

**Fluxo alternativo**
- Veículo indisponível:
- O sistema informa que o veículo não está mais disponível.
- Tempo de reserva expirado:
- O sistema cancela automaticamente a reserva.
- O veículo retorna ao estado “Disponível”.

## UC-03: Desbloquear Veículo

**Identificação**
UC-03: Desbloquear Veículo

**Função**
Permitir que o usuário desbloqueie o veículo utilizando leitura de QR Code para iniciar a viagem.

**Atores**
Usuário.

**Pré-condição**
- O usuário deve estar autenticado.
- O veículo deve estar reservado ou disponível.
- O QR Code deve estar acessível para leitura.

**Pós-condição**
- O veículo é desbloqueado.
- O sistema registra o início da viagem.
- O estado do veículo é alterado para “Em Uso”.

**Fluxo principal**
1. O usuário seleciona a opção de desbloqueio.
2. O usuário realiza a leitura do QR Code.
3. O sistema valida o QR Code do veículo.
4. O sistema desbloqueia o veículo.
5. O sistema registra o início da viagem.
6. O sistema altera o estado do veículo para “Em Uso”.

**Fluxo alternativo**
- QR Code inválido:
- O sistema informa erro na leitura do QR Code.
- Veículo indisponível:
- O sistema informa indisponibilidade do veículo.

## UC-04: Encerrar Viagem

**Identificação**
UC-04: Encerrar Viagem

**Função**
Permitir que o usuário finalize a utilização do veículo e registre o encerramento da corrida.

**Atores**
Usuário.

**Pré-condição**
- O usuário deve possuir uma viagem em andamento.
- O veículo deve estar em utilização.

**Pós-condição**
- A viagem é encerrada.
- O histórico da corrida é registrado.
- O veículo retorna para o estado adequado.
- O processo de pagamento é iniciado.

**Fluxo principal**
1. O usuário seleciona a opção de encerramento da viagem.
2. O sistema valida a localização GPS do veículo.
3. O sistema verifica se o estacionamento é permitido.
4. O sistema encerra a viagem.
5. O sistema registra o histórico da corrida.
6. O sistema altera o estado do veículo.
7. O sistema inicia o processamento do pagamento.

**Fluxo alternativo**
- Estacionamento inválido:
- O sistema impede o encerramento da viagem.
- O sistema informa que a área não é permitida.
- Falha na validação GPS:
- O sistema informa erro na validação da localização.

## UC-05: Processar Pagamento

**Identificação**
UC-05: Processar Pagamento

**Função**
Permitir o cálculo e processamento do pagamento da corrida utilizando os métodos disponíveis na plataforma.

**Atores**
Usuário e Gateway de Pagamento.

**Pré-condição**
- A viagem deve estar encerrada.
- O usuário deve possuir método de pagamento válido.

**Pós-condição**
- O pagamento é processado.
- O valor da corrida é registrado no sistema.

**Fluxo principal**
1. O sistema calcula o valor da corrida.
2. O sistema aplica descontos acadêmicos e benefícios dos pacotes.
3. O sistema considera regras de tarifação por município e tipo de veículo.
4. O sistema envia a solicitação ao gateway de pagamento.
5. O gateway processa a transação.
6. O sistema registra o pagamento realizado.
7. O sistema informa sucesso na operação.

**Fluxo alternativo**
- Pagamento recusado:
- O sistema informa falha no processamento.
- Falha de comunicação com gateway:
- O sistema informa indisponibilidade temporária do serviço.

## UC-06: Monitorar Frota em Tempo Real

**Identificação**
UC-06: Monitorar Frota em Tempo Real

**Função**
Permitir o monitoramento contínuo da localização, bateria e estado operacional dos veículos.

**Atores**
Equipe Operacional.

**Pré-condição**
- A equipe operacional deve estar autenticada.
- Os veículos devem estar ativos no sistema.
- Pós-condição
- As informações da frota permanecem atualizadas para monitoramento.

**Fluxo principal**
1. A equipe operacional acessa o painel de monitoramento.
2. O sistema consulta informações da frota.
3. O sistema atualiza localização e estado dos veículos.
4. O sistema identifica veículos com bateria crítica.
5. O sistema aplica regras de velocidade em zonas restritas.
6. O sistema exibe as informações em tempo real.

**Fluxo alternativo**
- Falha de comunicação GPS:
- O sistema informa indisponibilidade temporária dos dados de localização.
- Veículo com bateria crítica:
- O sistema sinaliza necessidade de manutenção ou recolhimento.

## UC-07: Gerenciar Manutenção

**Identificação**
UC-07: Gerenciar Manutenção

**Função**
Permitir o gerenciamento das ordens de serviço e manutenção dos veículos.

**Atores**
Equipe Operacional.

**Pré-condição**
- A equipe operacional deve estar autenticada.
- Devem existir veículos cadastrados.

**Pós-condição**
- As ordens de serviço são registradas e atualizadas.

**Fluxo principal**
1. O sistema identifica necessidade de manutenção.
2. O sistema gera ordem de serviço automaticamente.
3. A equipe operacional consulta a ordem de serviço.
4. O veículo é encaminhado para manutenção.
5. O sistema atualiza o estado do veículo.

**Fluxo alternativo**
- Falha na geração da ordem:
- O sistema informa erro no registro da manutenção.

## UC-08: Gerenciar Frota

**Identificação**
UC-08: Gerenciar Frota

**Função**
Permitir o gerenciamento dos veículos, modelos e zonas operacionais da plataforma.

**Atores**
Administrador.

**Pré-condição**
- O administrador deve estar autenticado.

**Pós-condição**
- As informações da frota são atualizadas no sistema.

**Fluxo principal**
1. O administrador acessa o painel administrativo.
2. O administrador cadastra ou atualiza veículos.
3. O administrador define o modelo do veículo.
4. O administrador gerencia zonas operacionais e estacionamento.
5. O sistema registra as alterações realizadas.

**Fluxo alternativo**
- Dados inválidos:
- O sistema informa inconsistências no cadastro.

## UC-09: Gerar Relatórios Operacionais

**Identificação**
UC-09: Gerar Relatórios Operacionais

**Função**
Permitir a geração de relatórios relacionados à utilização e operação da frota.

**Atores**
Administrador.

**Pré-condição**
- O administrador deve estar autenticado.
- Devem existir dados registrados no sistema.

**Pós-condição**
- Os relatórios operacionais são gerados e disponibilizados.

**Fluxo principal**
1. O administrador acessa a área de relatórios.
2. O sistema consulta os dados operacionais.
3. O sistema processa as informações da frota.
4. O sistema gera os relatórios operacionais.
5. O sistema exibe os relatórios ao administrador.

**Fluxo alternativo**
- Ausência de dados:
- O sistema informa inexistência de dados suficientes para geração dos relatórios.
- Falha no processamento:
- O sistema informa erro na geração dos relatórios.