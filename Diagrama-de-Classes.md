## Diagrama de Classes 

<img width="2051" height="797" alt="DiagramaDeClassesDoProjeto2Final2 drawio (1)" src="https://github.com/user-attachments/assets/d9dfd0d6-0c77-455f-ba43-5e33f149d1b7" />

## **Documentação — Diagrama de Classes**

O Diagrama de Classes representa a estrutura estática do sistema de micromobilidade urbana, descrevendo as principais entidades da aplicação, seus atributos, métodos e relacionamentos.

As classes foram definidas com base nos requisitos funcionais, regras de negócio e funcionalidades descritas no projeto, buscando manter uma modelagem coesa, organizada e sustentável para os demais diagramas UML.

## **Classe: Usuario**

**Descrição**
Representa os usuários da plataforma responsáveis pela utilização dos veículos disponíveis no sistema.

**Atributos**
- id : int
- nome : String
- email : String
- tipoPlano : String
- descontoAcademico : boolean

**Métodos**
+ reservarVeiculo()
+ desbloquearVeiculo()
+ encerrarViagem()
+ realizarPagamento()

**Relacionamentos**
Um usuário pode possuir várias reservas.
Um usuário pode realizar várias viagens.

## **Classe: Veiculo**

**Descrição**
Representa os veículos de micromobilidade disponibilizados na plataforma.

**Atributos**
- id : int
- modelo : String
- tipo : String
- status : String
- nivelBateria : double
- localizacao : String
- velocidadeAtual : double

**Métodos**
+ desbloquear()
+ bloquear()
+ atualizarLocalizacao()
+ verificarBateria()
+ alterarEstado()
+ aplicarLimiteVelocidade()

**Relacionamentos**
Um veículo pode possuir várias reservas.
Um veículo pode participar de várias viagens.
Um veículo pode possuir várias ordens de serviço.
Um veículo pertence a uma zona operacional.

## **Classe: Reserva**

**Descrição**
Representa o processo de reserva temporária de um veículo pelo usuário.

**Atributos**
- id : int
- horarioInicio : DateTime
- tempoLimite : int
- status : String

**Métodos**
+ criarReserva()
+ cancelarReserva()
+ expirarReserva()

**Relacionamentos**
Uma reserva pertence a um usuário.
Uma reserva está associada a um veículo.

## **Classe: Viagem**

**Descrição**
Representa a utilização do veículo durante uma corrida realizada pelo usuário.

**Atributos**
- id : int
- inicio : DateTime
- fim : DateTime
- distancia : double
- valorFinal : double
- status : String

**Métodos**
+ iniciarViagem()
+ encerrarViagem()
+ calcularValor()
+ registrarHistorico()

**Relacionamentos**
Uma viagem pertence a um usuário.
Uma viagem utiliza um veículo.
Uma viagem possui um pagamento associado.
Um relatório pode conter várias viagens.

## **Classe: Pagamento**

**Descrição**
Representa o processamento financeiro relacionado às viagens realizadas na plataforma.

**Atributos**
- id : int
- valor : double
- metodo : String
- status : String

**Métodos**
+ processarPagamento()
+ aplicarDesconto()
+ validarPagamento()

**Relacionamentos**
Um pagamento está associado a uma viagem.

## **Classe: OrdemServico**

**Descrição**
Representa as ordens de manutenção geradas para os veículos da plataforma.

**Atributos**
- id : int
- descricao : String
- status : String
- dataAbertura : Date

**Métodos**
+ gerarOrdem()
+ finalizarOrdem()

**Relacionamentos**
Uma ordem de serviço pertence a um veículo.

## **Classe: ZonaOperacional**

**Descrição**
Representa as zonas operacionais e áreas permitidas para circulação e estacionamento dos veículos.

**Atributos**
- id : int
- nome : String
- restricaoVelocidade : double

**Métodos**
+ validarEstacionamento()
+ verificarRestricoes()

**Relacionamentos**
Uma zona operacional pode possuir vários veículos.

## **Classe: Relatorio**

**Descrição**
Representa os relatórios operacionais gerados pelo sistema com base nos dados de utilização da plataforma.

**Atributos**
- id : int
- tipo : String
- dataGeracao : Date

**Métodos**
+ gerarRelatorio()
+ exportarRelatorio()

**Relacionamentos**
Um relatório pode conter várias viagens registradas no sistema.

