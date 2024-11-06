# Requisitos Funcionais:

## RF01 - Marcar Agendamento
- O aplicativo oferece funcionalidades para a criação, edição e exclusão de agendamentos.

### Função:
- O sistema deve permitir ao usuário criar um agendamento, definindo o dia, mês e hora desejados.

### Descrição:
- Na tela inicial, ao clicar no ícone com o símbolo de um "+", o usuário será direcionado a uma tela onde poderá inserir o nome e ajustar a data e hora do agendamento.

### Entradas:
- **Cliente**: ID ou nome do cliente.
- **Serviço**: ID ou nome do serviço.
- **Profissional**: ID ou nome do profissional.
- **Data**: Data do agendamento (formato: YYYY-MM-DD).
- **Hora**: Hora do agendamento (formato: HH:MM).
- **Observações**: Campo opcional para adicionar informações adicionais sobre o agendamento.

### Origem:
- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- **Confirmação**: Mensagem informando que o agendamento foi marcado com sucesso ou indicando algum erro (ex.: horário indisponível, cliente não encontrado).
- **Atualização da agenda**: A agenda do profissional e do cliente deve ser atualizada para refletir o novo agendamento.

### Destino:
- A informação do novo agendamento será armazenada no banco de dados do sistema e poderá ser utilizada para gerar relatórios, notificações e outras funcionalidades.

### Pós-condição:
- Um novo registro de agendamento deve ser criado no banco de dados.
- A agenda do profissional deve ser atualizada.

### Efeitos colaterais:
- A capacidade de armazenamento do banco de dados pode ser consumida com a inserção de novos registros.

# Diagrama de Sequência:
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Clicar em "+" para Novo Agendamento
    Sistema -->> Usuário: Exibir Tela de Agendamento
    Usuário ->> Sistema: Inserir Cliente, Serviço, Profissional, Data, Hora e Observações
    Sistema ->> Sistema: Validar Dados
    alt Dados Válidos
        Sistema ->> Banco de Dados: Criar Novo Registro de Agendamento
        Banco de Dados -->> Sistema: Confirmação de Armazenamento
        Sistema -->> Usuário: Exibir Confirmação de Agendamento
        Sistema ->> Banco de Dados: Atualizar Agenda de Profissional e Cliente
    else Dados Inválidos
        Sistema -->> Usuário: Exibir Erro (ex.: Horário Indisponível)
    end

```
---

## RF02 - Exibir Agendamento no Painel
Ao iniciar o aplicativo, o usuário é recebido pela tela inicial, com uma visão geral dos agendamentos do dia.

### Função:
- Interface principal contendo atalho para todas as outras funcionalidades de forma fácil e intuitiva.

### Descrição:
- O painel de controle é uma interface centralizada que oferece ao administrador uma visão geral das operações e permite a gestão de diversos aspectos do sistema de agendamento.

# Diagrama de sequência:
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Iniciar Aplicativo
    Sistema ->> Banco de Dados: Solicitar Agendamentos do Dia
    Banco de Dados -->> Sistema: Retornar Lista de Agendamentos
    Sistema -->> Usuário: Exibir Tela Inicial com Agendamentos do Dia
```

## RF03 - Manutenção de Serviços
- Permitir ao usuário realizar a manutenção dos serviços que o estabelecimento oferece.

### Função:
- O sistema deve possibilitar a criação, edição e exclusão de serviços, com verificação caso o serviço já tenha sido usado em um agendamento.

### Descrição:
- Na tela de manutenção de serviços, o usuário poderá adicionar novos serviços, especificando **nome** e **descrição**. Serviços favoritos devem ser destacados e aparecerem primeiro na lista.

### Entradas:
- **Nome do Serviço**: Identificação do serviço.
- **Descrição do Serviço**: Detalhes adicionais do serviço.
- **Favorito**: Indicador de favorito para ordenar na listagem.

### Origem:
- **Usuário**: Administrador ou gestor do sistema.

### Saída:
- **Confirmação de Alteração**: Mensagem confirmando a criação, edição ou exclusão do serviço.

### Destino:
- Banco de dados do sistema para atualização dos serviços disponíveis.

### Pós-condição:
- Serviço adicionado/alterado/excluído com sucesso e visível na lista de serviços.

### Diagrama de Sequência - RF03
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Clicar em "Adicionar Serviço"
    Sistema -->> Usuário: Mostrar Formulário de Serviço
    Usuário ->> Sistema: Inserir Nome, Descrição e Favorito
    Sistema ->> Sistema: Validar Dados
    Sistema ->> Banco de Dados: Armazenar Serviço
    Banco de Dados -->> Sistema: Confirmação de Armazenamento
    Sistema -->> Usuário: Mostrar Confirmação e Atualizar Lista
```
---

## RF04 - Vinculação de Colaboradores aos Serviços
- Possibilitar o cadastro e a vinculação de colaboradores aos serviços específicos.

### Função:
- Permitir que colaboradores sejam associados aos serviços, priorizando aqueles com maior afinidade.

### Descrição:
- Ao cadastrar um serviço, o usuário poderá associar um ou mais colaboradores com afinidade para o serviço específico. Esses colaboradores aparecerão destacados ao selecionar o serviço.

### Entradas:
- **Nome do Colaborador**: Identificação do colaborador.
- **Serviço**: Serviço ao qual o colaborador será associado.

### Origem:
- **Usuário**: Administrador ou gestor do sistema.

### Saída:
- **Confirmação de Vinculação**: Mensagem confirmando a associação do colaborador ao serviço.

### Destino:
- Armazenamento no banco de dados da relação colaborador-serviço.

### Diagrama de Sequência - RF04
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Acessar Edição de Serviço
    Sistema -->> Usuário: Mostrar Lista de Colaboradores
    Usuário ->> Sistema: Selecionar Colaboradores com Afinidade
    Sistema ->> Sistema: Validar e Priorizar Afinidade
    Sistema ->> Banco de Dados: Vincular Colaborador ao Serviço
    Banco de Dados -->> Sistema: Confirmação de Vinculação
    Sistema -->> Usuário: Mostrar Confirmação
```
---

## RF05 - Gerenciamento de Atendimentos
- Facilitar o gerenciamento de atendimentos baseados em agendamentos.

### Função:
- O sistema deve permitir o início, atualização e finalização de atendimentos a partir dos agendamentos.

### Descrição:
- Ao iniciar um atendimento, o usuário pode adicionar/editar serviços e colaboradores. Após finalização, a lista de atendimentos do dia deve ser atualizada.

### Entradas:
- **Serviços**: Lista de serviços realizados no atendimento.
- **Colaboradores**: Colaboradores que participaram do atendimento.
- **Observações**: Informações adicionais.

### Origem:
- **Usuário**: Administrador ou responsável pelo atendimento.

### Saída:
- **Atualização de Atendimento**: Confirmação da atualização do atendimento ou mensagem de erro se a operação falhar.

### Destino:
- Banco de dados para atualização dos atendimentos e geração de relatórios.

### Pós-condição:
- Atendimento finalizado com sucesso e atualizado na lista do dia.

### Diagrama de Sequência - RF05
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Selecionar Agendamento
    Sistema -->> Usuário: Mostrar Tela de Atendimento
    Usuário ->> Sistema: Adicionar/Editar Serviços e Colaboradores
    Sistema ->> Sistema: Validar e Priorizar Colaboradores
    Sistema ->> Banco de Dados: Armazenar Atualizações de Atendimento
    Banco de Dados -->> Sistema: Confirmação de Atualização
    Sistema -->> Usuário: Mostrar Confirmação e Atualizar Lista
```
---

## RF06 - Primeira Utilização do Aplicativo
- **Descrição**: Ao iniciar o aplicativo pela primeira vez, o sistema deve verificar se é a primeira inicialização no dispositivo.
- **Ações**:
  - Exibir uma mensagem de boas-vindas.
  - Mostrar rapidamente as funcionalidades principais do aplicativo, com a opção de pular a introdução.
  - Solicitar o cadastro de dados iniciais (Nome do estabelecimento, Telefone, Endereço, Logotipo, Ramo de atividade).

### Diagrama de Sequência - RF06
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Sistema ->> Sistema: Verificar Primeira Inicialização
    alt Primeira Inicialização
        Sistema -->> Usuário: Exibir Mensagem de Boas-vindas e Introdução
        Usuário ->> Sistema: Inserir Dados Iniciais
        Sistema ->> Banco de Dados: Armazenar Dados Iniciais
        Banco de Dados -->> Sistema: Confirmação de Armazenamento
        Sistema -->> Usuário: Exibir Tela Principal
    else Já Inicializado
        Sistema -->> Usuário: Exibir Tela Principal
    end
```

---

## RF07 - Configurações do Aplicativo
- **Descrição**: O usuário deve poder acessar configurações para alterar informações iniciais, como Nome, Telefone, Endereço, Logotipo e Ramo de atividade.
- **Ações**:
  - Permitir a atualização das informações cadastradas.

### Diagrama de Sequência - RF07
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Acessar Configurações
    Sistema -->> Usuário: Exibir Opções de Configuração
    Usuário ->> Sistema: Alterar Informações
    Sistema ->> Banco de Dados: Atualizar Informações no Banco de Dados
    Banco de Dados -->> Sistema: Confirmação de Atualização
    Sistema -->> Usuário: Exibir Mensagem de Sucesso
```

---

## RF08 - Importação de Serviços Comuns ao Ramo de Atividade
- **Descrição**: O sistema deve permitir a importação de serviços comuns ao ramo de atividade escolhido pelo usuário, com a possibilidade de adicionar serviços de outros ramos a qualquer momento.
- **Ações**:
  - Carregar serviços padrão conforme o ramo de atividade selecionado.
  - Permitir a importação de outros serviços posteriormente.

### Diagrama de Sequência - RF08
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant Banco de Dados

    Usuário ->> Sistema: Selecionar Ramo de Atividade
    Sistema ->> Banco de Dados: Carregar Serviços Comuns ao Ramo
    Banco de Dados -->> Sistema: Retornar Lista de Serviços
    Sistema -->> Usuário: Exibir Serviços Carregados
    alt Importar Outros Serviços
        Usuário ->> Sistema: Importar Serviços de Outro Ramo
        Sistema ->> Banco de Dados: Carregar Serviços do Ramo Adicional
        Banco de Dados -->> Sistema: Retornar Serviços do Ramo Adicional
        Sistema -->> Usuário: Atualizar Lista de Serviços
    end
```

---

## RF09 - Configuração de Tema do Aplicativo
- **Descrição**: O usuário deve ter a opção de escolher o tema do aplicativo, podendo ser baseado no sistema operacional, claro (light) ou escuro (dark).
- **Ações**:
  - Definir o tema padrão conforme o sistema operacional na primeira inicialização.
  - Permitir alteração posterior nas configurações.

### Diagrama de Sequência - RF09
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema

    Sistema ->> Sistema: Definir Tema Padrão (OS)
    alt Alteração de Tema
        Usuário ->> Sistema: Selecionar Tema Claro/Escuro
        Sistema -->> Usuário: Aplicar Tema Selecionado
    end
```
---

# Requisitos Não Funcionais:

## RNF01:
- O aplicativo deve ser compatível com dispositivos móveis com sistema operacional iOS 15.8.3 ou superior e Android 9 Pie ou superior.


## RNF02:
- Não é necessária conexão com a internet para o funcionamento completo do aplicativo.

Para o segundo incremento, os requisitos funcionais podem ser formulados conforme solicitado anteriormente. Aqui está um molde adaptado com base nos requisitos de manutenção de serviços, colaboradores e atendimentos:

---