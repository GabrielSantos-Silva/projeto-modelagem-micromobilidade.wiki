## **UC01 — Consultar Veículos Disponíveis**

<img width="755" height="703" alt="image" src="https://github.com/user-attachments/assets/71160a22-3e80-4f71-9b93-69659f99a014" />

## **UC02 — Reservar Veículo**

<img width="755" height="703" alt="image" src="https://github.com/user-attachments/assets/64ddbbb3-a589-46a6-b887-42d263062cd6" />

## **UC03 — Desbloquear Veículo**

<img width="485" height="747" alt="image" src="https://github.com/user-attachments/assets/1e4d2f6d-43b8-4d7c-906d-faaedeabc262" />

## **UC04 — Encerrar Viagem**

<img width="485" height="747" alt="DiagramaDeSequenciaUC04 drawio" src="https://github.com/user-attachments/assets/2d8a5f66-0e7c-46c9-9741-56c87fe5242a" />

## **UC05 — Processar Pagamento**

<img width="485" height="747" alt="DiagramaDeSequenciaUC05 drawio" src="https://github.com/user-attachments/assets/b6f933d7-82ca-40c1-9426-a916932cf357" />

## **UC06 — Monitorar Frota em Tempo Real**

<img width="485" height="747" alt="DiagramaDeSequenciaUC06 drawio" src="https://github.com/user-attachments/assets/c9b6ea50-c549-4982-bf83-21e9b2a9af5f" />

## **UC07 — Gerenciar Manutenção**

<img width="485" height="747" alt="DiagramaDeSequenciaUC07 drawio" src="https://github.com/user-attachments/assets/8a0e5951-a7bd-4a31-b9bd-cff3746f2d1b" />

## **UC08 — Gerenciar Frota**

<img width="485" height="747" alt="DiagramaDeSequenciaUC08 drawio" src="https://github.com/user-attachments/assets/eb95aa4e-0601-4217-8e9b-78c0271cc210" />

## **UC09 — Gerar Relatórios Operacionais**

<img width="485" height="747" alt="DiagramaDeSequenciaUC09 drawio" src="https://github.com/user-attachments/assets/d5e8e57d-733a-4dcf-9d66-07aa76fa9723" />

## **Informações sobre cada Diagrama**

## **Informações: UC01 — Consultar Veículos Disponíveis**

**Documentação**

**Objetivo**  
Permitir que o usuário visualize os veículos disponíveis na plataforma, incluindo informações relacionadas à bateria, localização e restrições operacionais.

**Ator**
- Usuario

**Objetos**
- Veiculo
- ZonaOperacional

**Métodos Utilizados**
- verificarBateria()
- atualizarLocalizacao()
- verificarRestricoes()
- alterarEstado()

**Fluxo Principal**
1. O usuário solicita a consulta dos veículos disponíveis.
2. O sistema verifica o nível de bateria do veículo.
3. O sistema atualiza a localização do veículo.
4. O sistema verifica as restrições operacionais da zona.
5. As informações são exibidas ao usuário.

**Fluxo Alternativo**

**Bateria Crítica**
1. O sistema identifica bateria crítica.
2. O veículo altera seu estado operacional.

## **Informações: UC02 — Reservar Veículo**

**Documentação**

**Objetivo**  
Permitir que o usuário realize a reserva temporária de um veículo disponível.

**Ator**
- Usuario

**Objetos**
- Reserva
- Veiculo

**Métodos Utilizados**
- reservarVeiculo()
- criarReserva()
- alterarEstado()
- cancelarReserva()
- expirarReserva()

**Fluxo Principal**
1. O usuário solicita a reserva do veículo.
2. O sistema cria a reserva.
3. O veículo altera seu estado para reservado.
4. O sistema confirma a reserva.

**Fluxo Alternativo**

**Veículo Indisponível**
1. O sistema cancela a reserva.
2. O usuário é informado da indisponibilidade do veículo.

**Reserva Expirada**
1. O sistema expira automaticamente a reserva.
2. O veículo retorna ao estado disponível.

## **Informações: UC03 — Desbloquear Veículo**

**Documentação**

**Objetivo**  
Permitir que o usuário desbloqueie um veículo e inicie uma viagem.

**Ator**
- Usuario

**Objetos**
- Veiculo
- Viagem

**Métodos Utilizados**
- desbloquearVeiculo()
- desbloquear()
- alterarEstado()
- iniciarViagem()
- verificarBateria()

**Fluxo Principal**
1. O usuário solicita o desbloqueio do veículo.
2. O sistema desbloqueia o veículo.
3. O estado do veículo é alterado.
4. A viagem é iniciada.

**Fluxo Alternativo**

**Bateria Insuficiente**
1. O sistema verifica a bateria do veículo.
2. O veículo altera seu estado operacional.

**Veículo Indisponível**
1. O sistema altera o estado do veículo para indisponível.

## **Informações: UC04 — Encerrar Viagem**

**Documentação**

**Objetivo**  
Permitir que o usuário finalize uma viagem e realize o processamento do pagamento.

**Ator**
- Usuario

**Objetos**
- Viagem
- Veiculo
- Pagamento
- ZonaOperacional

**Métodos Utilizados**
- encerrarViagem()
- calcularValor()
- registrarHistorico()
- bloquear()
- alterarEstado()
- processarPagamento()
- validarEstacionamento()
- validarPagamento()

**Fluxo Principal**
1. O usuário solicita o encerramento da viagem.
2. O sistema encerra a viagem.
3. O valor da corrida é calculado.
4. O histórico da viagem é registrado.
5. O veículo é bloqueado.
6. O pagamento é processado.

**Fluxo Alternativo**

**Estacionamento Inválido**
1. O sistema valida o estacionamento.
2. O encerramento da viagem é interrompido.

**Pagamento Recusado**
1. O sistema valida o pagamento.
2. O pagamento é recusado.

## **Informações: UC05 — Processar Pagamento**

**Documentação**

**Objetivo**  
Permitir o processamento do pagamento relacionado à viagem realizada.

**Ator**
- Usuario

**Objetos**
- Pagamento
- Viagem

**Métodos Utilizados**
- realizarPagamento()
- validarPagamento()
- aplicarDesconto()
- processarPagamento()
- calcularValor()

**Fluxo Principal**
1. O usuário inicia o pagamento.
2. O pagamento é validado.
3. O sistema aplica os descontos disponíveis.
4. O pagamento é processado.
5. O valor da viagem é calculado.

**Fluxo Alternativo**

**Desconto Acadêmico**
1. O sistema aplica desconto acadêmico ao usuário.

**Pagamento Inválido**
1. O sistema identifica falha na validação do pagamento.

## **Informações: UC06 — Monitorar Frota em Tempo Real**

**Documentação**

**Objetivo**  
Permitir o monitoramento contínuo da frota em operação.

**Ator**
- Equipe Operacional

**Objetos**
- Veiculo
- ZonaOperacional
- OrdemServico

**Métodos Utilizados**
- atualizarLocalizacao()
- verificarBateria()
- verificarRestricoes()
- alterarEstado()
- gerarOrdem()

**Fluxo Principal**
1. O sistema atualiza a localização dos veículos.
2. O sistema verifica o nível de bateria.
3. O sistema verifica restrições operacionais da zona.

**Fluxo Alternativo**

**Bateria Crítica**
1. O veículo altera seu estado operacional.
2. O sistema gera uma ordem de serviço.

## **Informações: UC07 — Gerenciar Manutenção**

**Documentação**

**Objetivo**  
Permitir o gerenciamento das ordens de manutenção dos veículos.

**Ator**
- Equipe Operacional

**Objetos**
- Veiculo
- OrdemServico

**Métodos Utilizados**
- verificarBateria()
- gerarOrdem()
- alterarEstado()
- finalizarOrdem()

**Fluxo Principal**
1. O sistema verifica a bateria do veículo.
2. O sistema gera uma ordem de serviço.
3. O estado do veículo é alterado.
4. A ordem de serviço é finalizada.

**Fluxo Alternativo**

**Manutenção Concluída**
1. O estado do veículo é atualizado após a manutenção.

## **Informações: UC08 — Gerenciar Frota**

**Documentação**

**Objetivo**  
Permitir o gerenciamento operacional da frota e das zonas operacionais.

**Ator**
- Administrador

**Objetos**
- Veiculo
- ZonaOperacional

**Métodos Utilizados**
- validarEstacionamento()
- verificarRestricoes()
- aplicarLimiteVelocidade()
- alterarEstado()

**Fluxo Principal**
1. O sistema valida o estacionamento.
2. O sistema verifica as restrições operacionais.
3. O sistema aplica limite de velocidade.
4. O estado do veículo é atualizado.

**Fluxo Alternativo**

**Velocidade Excedida**
1. O sistema reaplica o limite de velocidade do veículo.

## **Informações: UC09 — Gerar Relatórios Operacionais**

**Documentação**

**Objetivo**  
Permitir a geração e exportação de relatórios operacionais da plataforma.

**Ator**
- Administrador

**Objetos**
- Relatorio
- Viagem

**Métodos Utilizados**
- gerarRelatorio()
- registrarHistorico()
- exportarRelatorio()

**Fluxo Principal**
1. O sistema gera o relatório operacional.
2. O histórico das viagens é registrado.
3. O relatório é exportado.

**Fluxo Alternativo**

**Erro na Exportação**
1. O sistema tenta gerar novamente o relatório operacional.