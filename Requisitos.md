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

## Diagrama de Sequência - RF01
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
- O aplicativo deve exibir uma visão geral dos agendamentos do dia na tela inicial, ao ser iniciado.

### Função
- O sistema deve fornecer uma interface principal que exibe os agendamentos programados para o dia e oferece acesso fácil a outras funcionalidades do sistema.

### Descrição
- Ao iniciar o aplicativo, o sistema carrega e exibe os agendamentos do dia atual em uma interface centralizada. O painel de controle permite ao usuário visualizar rapidamente todos os compromissos do dia e acessar as opções de criação, edição e exclusão de agendamentos, entre outras funcionalidades de gerenciamento.

### Entradas
- **Data Atual**: Data do dia para filtrar e exibir os agendamentos programados.

### Origem
- **Sistema**: Carrega automaticamente a lista de agendamentos ao iniciar o aplicativo.
- **Banco de Dados**: Fonte das informações dos agendamentos a serem exibidos.

### Saída
- **Exibição de Agendamentos do Dia**: Lista de compromissos do dia exibida ao usuário na tela inicial.

### Destino
- A lista de agendamentos do dia é exibida no painel de controle para facilitar o gerenciamento e a visualização.

### Pós-condição
- A interface inicial exibe corretamente os agendamentos do dia, permitindo que o usuário visualize e acesse cada compromisso.

### Efeitos Colaterais
- Nenhum efeito colateral significativo, já que o sistema apenas exibe dados recuperados do banco de dados.

---

## Diagrama de sequência - RF02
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

---

## RF03 - Manutenção de Serviços
- O aplicativo deve permitir que o usuário realize a manutenção dos serviços oferecidos pelo estabelecimento, com as opções de criação, edição e exclusão de serviços.

### Função
- O sistema deve possibilitar que o usuário adicione novos serviços, edite informações existentes e exclua serviços, com verificação se o serviço já foi utilizado em um agendamento.

### Descrição
- Na tela de manutenção de serviços, o usuário pode adicionar novos serviços preenchendo campos como nome e descrição, e indicar favoritos. Serviços favoritos são exibidos no topo da lista. O sistema também permite a edição e exclusão de serviços, e verifica se um serviço está vinculado a um agendamento antes de permitir sua exclusão.

### Entradas
- **Nome do Serviço**: Nome identificador do serviço.
- **Descrição do Serviço**: Descrição detalhada do serviço.
- **Favorito**: Indicador que define se o serviço é favorito, para ordenação na lista.

### Origem
- **Usuário**: Administrador ou gestor do sistema que gerencia a lista de serviços.

### Saída
- **Confirmação de Alteração**: Mensagem indicando que o serviço foi criado, editado ou excluído com sucesso.

### Destino
- Banco de dados do sistema, onde as informações dos serviços são atualizadas e armazenadas.

### Pós-condição
- A lista de serviços é atualizada para refletir a criação, edição ou exclusão realizada e está disponível para futuras operações, como agendamentos e exibições no sistema.

### Efeitos Colaterais
- A capacidade de armazenamento do banco de dados pode ser impactada pela adição de novos serviços.

---
## Diagrama de sequência - RF03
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
- O aplicativo deve permitir que o usuário associe colaboradores a serviços específicos, priorizando aqueles com maior afinidade para o serviço.

### Função
- O sistema deve permitir que o usuário vincule colaboradores a determinados serviços, destacando aqueles com maior afinidade.

### Descrição
- Ao cadastrar ou editar um serviço, o usuário pode associar colaboradores com afinidade ao serviço. Colaboradores com afinidade aparecerão destacados quando o serviço for selecionado, facilitando a escolha durante o agendamento e atendimento.

### Entradas
- **Nome do Colaborador**: Nome ou identificação do colaborador a ser vinculado.
- **Serviço**: Nome ou identificação do serviço ao qual o colaborador será associado.

### Origem
- **Usuário**: Administrador ou gestor do sistema que gerencia a vinculação dos colaboradores aos serviços.

### Saída
- **Confirmação de Vinculação**: Mensagem confirmando que o colaborador foi associado com sucesso ao serviço.

### Destino
- Banco de dados do sistema, onde a relação colaborador-serviço é armazenada para referência futura em agendamentos e atendimentos.

### Pós-condição
- O colaborador é vinculado ao serviço no banco de dados, permitindo que ele apareça como uma opção destacada ao selecionar o serviço.

### Efeitos Colaterais
- O armazenamento de múltiplas vinculações pode aumentar a capacidade de dados do banco de dados.

---

## Diagrama de Sequência - RF04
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
- O aplicativo deve facilitar o gerenciamento de atendimentos, permitindo que o usuário inicie, atualize e finalize atendimentos com base nos agendamentos.

### Função
- O sistema deve possibilitar que o usuário gerencie atendimentos, adicionando e editando serviços e colaboradores, além de finalizar atendimentos e atualizar a lista diária.

### Descrição
- Ao selecionar um agendamento, o usuário inicia o atendimento, podendo adicionar ou editar serviços e colaboradores. Durante o atendimento, o sistema permite que o usuário faça observações adicionais. Após a finalização, o atendimento é salvo, e a lista de atendimentos do dia é atualizada automaticamente.

### Entradas
- **Serviços**: Lista de serviços realizados durante o atendimento.
- **Colaboradores**: Lista de colaboradores que participaram do atendimento.
- **Observações**: Campo para informações adicionais sobre o atendimento.

### Origem
- **Usuário**: Administrador ou responsável pelo atendimento que realiza o gerenciamento.

### Saída
- **Confirmação de Atendimento Atualizado**: Mensagem confirmando a finalização e atualização do atendimento, ou mensagem de erro se houver falhas na operação.

### Destino
- Banco de dados do sistema, onde as informações do atendimento são atualizadas para consulta posterior e geração de relatórios.

### Pós-condição
- Atendimento finalizado e registrado no banco de dados, com a lista de atendimentos do dia atualizada.

### Efeitos Colaterais
- A capacidade de armazenamento do banco de dados pode ser impactada conforme novos atendimentos são registrados.

---
## Diagrama de Sequência - RF05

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
- O aplicativo deve detectar se está sendo iniciado pela primeira vez no dispositivo e solicitar informações iniciais do usuário.

### Função
- O sistema deve permitir que o usuário configure dados básicos ao iniciar o aplicativo pela primeira vez.

### Descrição
- Na primeira inicialização do aplicativo, o sistema verifica se é a primeira execução. Se for, o aplicativo exibe uma mensagem de boas-vindas e um guia rápido sobre as funcionalidades principais. O usuário pode pular essa introdução. Em seguida, o sistema solicita informações iniciais obrigatórias e opcionais.

### Entradas
- **Nome do Estabelecimento**: Nome do local que usará o sistema (obrigatório).
- **Telefone**: Número de contato do estabelecimento (obrigatório).
- **Endereço**: Localização do estabelecimento (opcional).
- **Logotipo**: Logotipo do estabelecimento (opcional; se não informado, o logotipo padrão do aplicativo será usado).
- **Ramo de Atividade**: Tipo de atividade ou setor do estabelecimento (ex.: geral, salão de beleza, oficina mecânica) - opcional.

### Origem
- **Usuário**: A pessoa configurando o sistema na primeira inicialização.

### Saída
- **Confirmação de Configuração**: Mensagem de confirmação que informa ao usuário que a configuração inicial foi concluída com sucesso.
- **Tela Principal**: Exibe a tela principal com os dados configurados.

### Destino
- As informações iniciais são armazenadas no banco de dados do sistema para serem exibidas na tela principal e acessadas posteriormente.

### Pós-condição
- As informações básicas de configuração do usuário e do estabelecimento estão registradas no banco de dados.

### Efeitos Colaterais
- A capacidade de armazenamento do banco de dados pode ser afetada pelo registro dos dados iniciais.

---

## Diagrama de Sequência - RF06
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
- O aplicativo deve permitir ao usuário acessar e atualizar as informações iniciais configuradas na primeira utilização.

### Função
- O sistema deve possibilitar a edição das informações básicas cadastradas, como Nome, Telefone, Endereço, Logotipo e Ramo de atividade.

### Descrição
- O usuário pode acessar a seção de configurações do aplicativo para atualizar os dados iniciais, incluindo o nome do estabelecimento, telefone de contato, endereço, logotipo e ramo de atividade. Após as alterações, o sistema salva as informações atualizadas.

### Entradas
- **Nome do Estabelecimento**: Nome do local que usará o sistema.
- **Telefone**: Número de contato do estabelecimento.
- **Endereço**: Localização do estabelecimento (opcional).
- **Logotipo**: Imagem representativa do estabelecimento (opcional).
- **Ramo de Atividade**: Tipo de atividade ou setor do estabelecimento (ex.: geral, salão de beleza, oficina mecânica) - opcional.

### Origem
- **Usuário**: A pessoa que está utilizando o sistema e deseja modificar as configurações.

### Saída
- **Confirmação de Atualização**: Mensagem indicando que as configurações foram atualizadas com sucesso.

### Destino
- As informações modificadas são armazenadas no banco de dados para serem refletidas na interface do aplicativo e acessadas posteriormente.

### Pós-condição
- As configurações do aplicativo são atualizadas e armazenadas no banco de dados.

### Efeitos Colaterais
- A capacidade de armazenamento do banco de dados pode ser impactada com as novas atualizações, especialmente se houver alterações frequentes ou logotipos de alta resolução.

---
## Diagrama de Sequência - RF07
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
- O aplicativo deve permitir que o usuário importe serviços comuns associados ao ramo de atividade do estabelecimento, com a possibilidade de adicionar serviços de outros ramos.

### Função
- O sistema deve disponibilizar uma lista de serviços comuns ao ramo de atividade selecionado, permitindo a adição de serviços de outros ramos a qualquer momento.

### Descrição
- Ao definir o ramo de atividade do estabelecimento, o sistema exibe uma lista de serviços típicos associados a esse ramo. O usuário pode optar por importar esses serviços para o estabelecimento. Posteriormente, o usuário pode importar serviços de outros ramos, que serão adicionados à lista de serviços disponíveis.

### Entradas
- **Ramo de Atividade**: Seleção do ramo de atividade do estabelecimento.
- **Serviços Comuns**: Lista de serviços pré-definidos com base no ramo escolhido.

### Origem
- **Usuário**: Administrador ou gestor do sistema que está configurando ou atualizando a lista de serviços.

### Saída
- **Confirmação de Importação**: Mensagem confirmando que os serviços foram importados com sucesso e adicionados à lista de serviços do estabelecimento.

### Destino
- As informações dos serviços importados são armazenadas no banco de dados para serem utilizadas na criação de agendamentos e atendimentos.

### Pós-condição
- A lista de serviços do estabelecimento é atualizada com os novos serviços importados.

### Efeitos Colaterais
- A capacidade de armazenamento do banco de dados pode ser impactada com a adição de novos serviços.

---

## Diagrama de Sequência - RF08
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
- O aplicativo deve permitir que o usuário selecione o tema de exibição, podendo optar por um tema claro, escuro ou baseado no sistema operacional do dispositivo.

### Função
- O sistema deve permitir a escolha e a configuração do tema do aplicativo, com a possibilidade de alteração a qualquer momento nas configurações.

### Descrição
- Na primeira inicialização, o aplicativo define o tema padrão de acordo com o sistema operacional do dispositivo. Posteriormente, o usuário pode acessar as configurações para modificar o tema para claro, escuro ou automático (baseado no sistema). A alteração do tema é aplicada imediatamente e se mantém até que o usuário decida alterá-lo novamente.

### Entradas
- **Escolha de Tema**: Opção selecionada pelo usuário (Claro, Escuro ou Automático).

### Origem
- **Usuário**: A pessoa utilizando o aplicativo que deseja alterar o tema visual.

### Saída
- **Confirmação de Aplicação de Tema**: Mensagem confirmando que o tema foi aplicado com sucesso.
- **Interface Atualizada**: O aplicativo exibe o tema selecionado em todas as telas.

### Destino
- A configuração de tema é armazenada localmente no dispositivo e aplicada à interface do aplicativo.

### Pós-condição
- O tema selecionado permanece configurado até que o usuário decida alterá-lo novamente.

### Efeitos Colaterais
- Nenhum efeito colateral significativo no banco de dados, pois a configuração do tema é armazenada localmente.

---

## Diagrama de Sequência - RF09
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
---