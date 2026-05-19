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

