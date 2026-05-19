Os requisitos do sistema têm como objetivo identificar e organizar todas as funcionalidades, restrições e regras de negócio descritas no enunciado do projeto.

Sua definição permite garantir que nenhum detalhe solicitado no PDF seja ignorado durante o desenvolvimento da modelagem UML e da estrutura orientada a objetos do sistema.

Além disso, os requisitos servem como base para a construção e validação dos diagramas desenvolvidos ao longo do projeto.

**Requisitos Funcionais (RF)**

Descrevem as funcionalidades e serviços que o sistema deve oferecer aos usuários e administradores.

Exemplos:

- Reserva de veículos

- Processamento de pagamentos

- Monitoramento de localização

- Gerenciamento da frota

**Regras de Negócio (RN)**

Definem restrições, políticas e condições específicas do domínio da aplicação que devem ser respeitadas pelo sistema.

Exemplos:

- Tempo máximo de reserva

- Descontos acadêmicos

- Controle automático de estados

- Restrições de estacionamento

**Requisitos Não Funcionais (RNF)**

Representam restrições e características de qualidade relacionadas ao funcionamento do sistema.

Exemplos:

- Segurança no processamento de pagamentos

- Monitoramento em tempo real

- Precisão da localização GPS

- Conformidade com regulamentações municipais

## **Requisitos Funcionais (RF)**

## RF01 — Consultar veículos disponíveis

O sistema deve permitir que usuários visualizem veículos disponíveis no mapa em tempo real.

---

## RF02 — Consultar nível de bateria

O sistema deve permitir a visualização do nível de bateria dos veículos disponíveis.

---

## RF03 — Reservar veículo

O usuário poderá reservar um veículo por até 5 minutos antes do desbloqueio.

---

## RF04 — Desbloquear veículo via QR Code

O sistema deve permitir o desbloqueio imediato do veículo através da leitura de QR Code.

---

## RF05 — Registrar início da viagem

O sistema deve registrar automaticamente o início da utilização do veículo.

---

## RF06 — Monitorar localização em tempo real

O sistema deve registrar a posição GPS do veículo periodicamente durante a viagem.

---

## RF07 — Encerrar viagem

O usuário poderá finalizar a viagem diretamente pelo aplicativo.

---

## RF08 — Validar área de estacionamento

O sistema deve validar se o veículo foi estacionado em uma área permitida antes do encerramento da viagem.

---

## RF09 — Calcular valor da corrida

O sistema deve calcular automaticamente o valor da corrida considerando:

- taxa de desbloqueio
- valor por minuto
- tipo do veículo
- município
- pacote do usuário

---

## RF10 — Processar pagamento

O sistema deve processar pagamentos utilizando cartão de crédito e carteiras digitais.

---

## RF11 — Aplicar descontos acadêmicos

O sistema deve aplicar descontos para estudantes e professores com vínculo acadêmico válido.

---

## RF12 — Aplicar benefícios dos pacotes

O sistema deve aplicar automaticamente os benefícios dos pacotes Bronze, Prata e Ouro.

---

## RF13 — Gerenciar estados do veículo

O sistema deve controlar automaticamente os estados dos veículos:

- Disponível
- Reservado
- Em Uso
- Manutenção
- Bateria Crítica
- Recolhido

---

## RF14 — Cadastrar veículos

Administradores poderão cadastrar novos veículos no sistema.

---

## RF15 — Definir modelo do veículo

Administradores poderão definir o tipo do veículo:

- Bicicleta
- Patinete Elétrico

---

## RF16 — Consultar histórico de viagens

Administradores poderão consultar o histórico de utilização dos veículos.

---

## RF17 — Gerar relatórios operacionais

O sistema deve gerar relatórios relacionados a:

- utilização por região
- faturamento diário
- veículos parados há mais de 24 horas

---

## RF18 — Gerar ordens de serviço

O sistema deve gerar ordens automáticas de manutenção para veículos com defeito ou baixa bateria.

---

## RF19 — Detectar bateria crítica

O sistema deve identificar automaticamente veículos com bateria abaixo de 10%.

---

## RF20 — Aplicar limite de velocidade

O sistema deve limitar eletronicamente a velocidade dos veículos em zonas restritas.

---

## RF21 — Gerenciar zonas de estacionamento

O sistema deve permitir o gerenciamento das áreas autorizadas para estacionamento.

---

## RF22 — Gerenciar créditos de incentivo

O sistema deve conceder créditos para usuários que estacionarem veículos em estações de alta demanda.

---

## RF23 — Integrar gateway de pagamento

O sistema deve integrar-se com gateways externos responsáveis pelo processamento de pagamentos.

---

## RF24 — Registrar histórico de corridas

O sistema deve armazenar o histórico completo das viagens realizadas pelos usuários.

## **Regras de Negócio (RN)**

## RN01 — Tempo máximo de reserva

A reserva de um veículo deve expirar automaticamente após 5 minutos caso o desbloqueio não seja realizado.

---

## RN02 — Incentivo por alta demanda

Usuários que devolverem veículos em estações de alta demanda devem receber créditos para futuras viagens.

---

## RN03 — Desconto acadêmico

Estudantes e professores devem receber 20% de desconto no valor por minuto da corrida mediante comprovação de vínculo acadêmico.

---

## RN04 — Pacote Bronze

Usuários do pacote Bronze não possuem descontos na corrida.

---

## RN05 — Pacote Prata

Usuários do pacote Prata possuem 50% de desconto na taxa de desbloqueio.

---

## RN06 — Pacote Ouro

Usuários do pacote Ouro devem receber:

- 100% de desconto na taxa de desbloqueio
OU
- 50% de desconto no valor por minuto

O sistema deve aplicar automaticamente a opção mais vantajosa para o cliente.

---

## RN07 — Estacionamento permitido

A viagem só poderá ser encerrada caso o veículo esteja estacionado em uma área permitida.

---

## RN08 — Bateria crítica

Veículos com bateria inferior a 10% devem ser automaticamente sinalizados para recolhimento ou manutenção.

---

## RN09 — Atualização periódica de GPS

A posição GPS do veículo deve ser atualizada periodicamente durante a viagem.

---

## RN10 — Controle automático de estados

O sistema deve atualizar automaticamente o estado do veículo conforme sua utilização.

Estados possíveis:

- Disponível
- Reservado
- Em Uso
- Manutenção
- Bateria Crítica
- Recolhido

---

## RN11 — Limite de velocidade

O sistema deve limitar eletronicamente a velocidade do veículo em zonas silenciosas, parques ou áreas restritas.

---

## RN12 — Tarifação por município

Os valores das corridas devem variar conforme o município de operação.

---

## RN13 — Tarifação por tipo de veículo

Os valores das corridas devem variar conforme o tipo do veículo:

- Bicicleta
- Patinete Elétrico

---

## RN14 — Necessidade de validação GPS

O encerramento da viagem deve depender da validação da localização GPS do veículo.

---

## RN15 — Geração automática de ordens de serviço

O sistema deve gerar automaticamente ordens de serviço para veículos:

- com bateria crítica
- reportados com defeito
- parados por longos períodos

---

## RN16 — Monitoramento contínuo da frota

A equipe operacional deve conseguir monitorar os veículos em tempo real.

---

## RN17 — Conformidade municipal

O sistema deve operar em conformidade com as regulamentações municipais de transporte.

---

## RN18 — Histórico de viagens

O sistema deve manter armazenado o histórico de viagens realizadas pelos usuários e veículos.

## **Requisitos Não Funcionais (RNF)**

## RNF01 — Segurança no processamento de pagamentos

O sistema deve garantir segurança no processamento de pagamentos realizados pelos usuários.

---

## RNF02 — Monitoramento em tempo real

O sistema deve permitir monitoramento em tempo real da localização e estado dos veículos.

---

## RNF03 — Precisão da localização GPS

O sistema deve garantir precisão adequada na validação da localização dos veículos.

---

## RNF04 — Conformidade com regulamentações municipais

O sistema deve operar de acordo com as regulamentações municipais de mobilidade urbana.

---

## RNF05 — Disponibilidade do sistema

O sistema deve permanecer disponível para utilização dos usuários durante sua operação.

---

## RNF06 — Integração com serviços externos

O sistema deve permitir integração com gateways de pagamento e serviços de localização.

---

## RNF07 — Atualização contínua de dados

As informações de localização e estado dos veículos devem ser atualizadas continuamente durante a utilização do sistema.

---

## RNF08 — Escalabilidade

O sistema deve suportar operação em múltiplos municípios e expansão da frota de veículos.

---

## RNF09 — Confiabilidade das informações

O sistema deve garantir integridade e consistência das informações registradas.

---

## RNF10 — Desempenho do sistema

O sistema deve processar operações de reserva, desbloqueio e pagamento em tempo adequado para o usuário.