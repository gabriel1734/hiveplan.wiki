```mermaid
classDiagram
    class App {
        -useState()
        -createContext()
        +create()
        +dropTables()
        +NavigationContainer
    }

    class Database {
        +create()
        +dropTables()
        +insertDefault()
        +addServico(nome, descricao)
        +addAgendamento(data, horaAgendamento, nomeCliente, telCliente, descricao, vetorServico, vetorColaborador)
        +addAgendamentoServico(idAgendamento, vetorServico)
        +addAgendamentoColaborador(idAgendamento, vetorColaborador)
        +setAtendimento(id, atendimento)
        +checkAgendamentoExistente(data, horaAgendamento)
        +viewServicoAll()
        +viewServicoID(id)
        +updateServico(id, nome, descricao)
        +updateServicoFavorito(id, favorito)
        +viewAgendamentosAll()
        +viewAgendamentosPorDia(data)
        +viewAgendamentoID(id)
        +countAgendamentosPorDia(data)
        +countAgendamentosPorSemana(data)
        +deleteAgendamento(id)
        +updateAgendamento(id, data, hora, nomeCliente, telCliente, descricao, vetorServico, vetorColaborador)
        +deleteServico(id)
        +addColaborador(nome)
        +addServicoColaborador(idColaborador, idServico, favorito)
        +delColaborador(idColaborador)
        +delServicoColaborador(idColaborador, idServico)
        +deleteAgendamentoServico(idAgendamento, idServico)
        +deleteAgendamentoColaborador(idAgendamento, idColaborador)
        +viewServicoColaborador(codColaborador)
        +viewColaboradorAgendamento(codAgendamento)
        +viewServicoAgendamento(codAgendamento)
        +viewColaboradorAll()
        +viewColaboradoresServico(codServico)
        +viewColaborador(id)
        +updateColaborador(id, nome)
        +verSemanasComAgendamentos()
        +getDaysOfWeek(startDate)
    }

    class NavigationContainer {
        +Stack.Navigator
        +Stack.Screen
    }

    class RootSiblingParent {
        +RootSiblingParent
    }

    class HomeScreen {
        +render()
        +DataContext : createContext
        -date : String
        -data : String
        -refreshing : Boolean
    }

    class Header {
        +render()
    }

    class WeekBtn {
        +render()
        +navigation
    }

    class CalendarPicker {
        +render()
        -selectedDate : String
        +onDayPress(day)
    }

    class CardAgendamentosCount {
        +render()
        -countDia : Integer
        -countSemana : Integer
    }

    class CardAgendamentos {
        +render()
        -agendamentos : Array
        +onRefresh()
    }

    class BtnAgendamento {
        +render()
        +navigation
    }

    class BtnAddServ {
        +render()
        -modalVisible : Boolean
        -nome : String
        -id : String
        -descricao : String
        -tiposAgendamentos : Array
        -refreshList : Boolean
        -favoritos : Object
        +handleToggleFavorito(id)
        +loadAgendamentos()
        +handleCreateOrEditAgendamento()
        +handleSave()
        +handleEdit(id)
        +handleDelete(id)
        +onRefresh()
    }

    class DayBtn {
        +render()
        -refreshing : Boolean
        -dia : Array
        +onRefresh()
        +handleDayPress(selectedDay)
    }

    class Agendamento {
        +render()
        -selectedDate : String
        -clientName : String
        -time : String
        -observation : String
        -telefone : String
        -tiposServico : Array
        -selectedServices : Object
        -refresh : Boolean
        -idAgendamento : String
        -erroTelefone : Boolean
        -colaboradores : Array
        -selectedColaboradores : Object
        +handleCheckboxChange(id)
        +handleSave()
        +handleClear()
        +handleStartTimePickerChange(event, date)
    }

    class Colaboradores {
        +render()
        -tiposAgendamentos : Array
        -selectedServicos : Object
        -favoriteServicosColaborador : Object
        -colaboradores : Array
        -nome : String
        -id : String
        -refresh : Boolean
        +handleCheckboxChange(id)
        +handleStarPress(id)
        +handleSave()
        +handleEdit(id)
        +handleDelete(id)
    }

    class Servicos {
        +render()
        -nome : String
        -id : String
        -descricao : String
        -tiposAgendamentos : Array
        -refreshList : Boolean
        -favoritos : Object
        +handleToggleFavorito(id)
        +loadAgendamentos()
        +handleSave()
        +handleEdit(id)
        +handleDelete(id)
        +onRefresh()
    }

    class Estabelecimento {
        +render()
        -nome : String
        -telefone : String
        -endereco : String
        -logo : String
        -ramoAtividade : String
        +handleSave()
    }

    App --> NavigationContainer
    App --> RootSiblingParent
    NavigationContainer --> HomeScreen
    NavigationContainer --> Agendamento
    NavigationContainer --> Colaboradores
    NavigationContainer --> Estabelecimento
    NavigationContainer --> Servicos
    HomeScreen --> Header
    HomeScreen --> WeekBtn
    HomeScreen --> CardAgendamentosCount
    HomeScreen --> CardAgendamentos
    HomeScreen --> BtnAgendamento
    HomeScreen --> BtnAddServ
    HomeScreen --> CalendarPicker
    WeekBtn --> DayBtn

    Servicos ..> Database : uses addServico, updateServico, deleteServico, viewServicoAll, viewServicoID, updateServicoFavorito
    Agendamento ..> Database : uses addAgendamento, addAgendamentoServico, updateAgendamento, deleteAgendamento, viewAgendamentosAll
    Colaboradores ..> Database : uses addColaborador, delColaborador, addServicoColaborador, delServicoColaborador, viewColaboradorAll
    CardAgendamentosCount ..> Database : uses countAgendamentosPorDia, countAgendamentosPorSemana
    CardAgendamentos ..> Database : uses viewAgendamentosPorDia
    DayBtn ..> Database : uses getDaysOfWeek

```

**Diagrama de Classes do Sistema de Agendamentos:**

Este diagrama de classes representa a arquitetura de um sistema de agendamentos que integra a navegação entre várias telas, gerenciamento de dados de agendamento, colaboradores e serviços, bem como as interações com o banco de dados.

## Pacotes e Classes

### Pacote `App`

O pacote principal `App` organiza e inicializa o sistema, incluindo a configuração de rotas de navegação e a criação do banco de dados. As classes do pacote `App` são:

- **`App`**: Classe principal do aplicativo que configura o `NavigationContainer` e o `RootSiblingParent` para fornecer navegação e funcionalidade de notificações no aplicativo.

#### Classes no Pacote `App`

### App

**Descrição**: 
A classe `App` é a inicializadora do aplicativo. Ela configura a navegação entre telas e define o contexto necessário para o gerenciamento global de dados.

**Métodos:**
- **`create()`**: Inicializa o banco de dados e garante a existência das tabelas.
- **`dropTables()`**: Método auxiliar para redefinir o banco de dados excluindo as tabelas existentes.
- **`NavigationContainer`**: Contém e gerencia a navegação entre as telas do aplicativo, organizadas como `Stack.Navigator`.

---

### Pacote `Database`

Este pacote encapsula as operações de banco de dados usando SQLite. Ele define as funções de CRUD (criação, leitura, atualização e exclusão) para `Agendamentos`, `Serviços` e `Colaboradores`, além de tabelas intermediárias para vinculações.

#### Classes e Funções no Pacote `Database`

### Database

**Descrição**: 
A classe `Database` fornece métodos para interagir com o banco de dados SQLite. Ela é utilizada para gerenciar dados de `Agendamentos`, `Serviços` e `Colaboradores`.

**Métodos:**
- **Métodos de Agendamento**: Incluem `addAgendamento`, `updateAgendamento`, `deleteAgendamento` e `viewAgendamentosAll`, que gerenciam informações de agendamentos e associações com serviços e colaboradores.
- **Métodos de Serviço**: Incluem `addServico`, `updateServico`, `deleteServico`, `viewServicoAll` e `updateServicoFavorito`, responsáveis por adicionar e gerenciar serviços disponíveis no sistema.
- **Métodos de Colaborador**: Incluem `addColaborador`, `delColaborador`, `addServicoColaborador` e `viewColaboradorAll`, que permitem a criação e associação de colaboradores a serviços.

---

### Pacote `HomeScreen`

O pacote `HomeScreen` contém os principais componentes de visualização e gerenciamento de agendamentos. Ele serve como a tela inicial do sistema, apresentando as informações de agendamentos do dia e da semana.

#### Classes no Pacote `HomeScreen`

### HomeScreen

**Descrição**: 
A classe `HomeScreen` é a interface principal que exibe as informações diárias e semanais dos agendamentos. Ela inclui componentes de navegação para criar, visualizar e editar agendamentos e serviços.

**Componentes Principais:**
- **`Header`**: Exibe o cabeçalho da tela inicial.
- **`CalendarPicker`**: Permite ao usuário selecionar uma data específica para ver agendamentos.
- **`CardAgendamentosCount`**: Mostra o número de agendamentos para o dia e para a semana.
- **`CardAgendamentos`**: Lista detalhada dos agendamentos para a data selecionada.
- **`BtnAgendamento`**: Botão para acessar a tela de criação de novos agendamentos.
- **`BtnAddServ`**: Botão que abre uma interface para adicionar e gerenciar serviços.
- **`WeekBtn` e `DayBtn`**: Navegação para visualizar os dias da semana e os agendamentos correspondentes.

---

### Pacotes `Agendamento`, `Servicos`, `Colaboradores`, e `Estabelecimento`

Estes pacotes definem as telas e funcionalidades para criação e edição de `Agendamentos`, `Serviços`, `Colaboradores` e informações do `Estabelecimento`.

#### Classes e Componentes

### Agendamento

**Descrição**: 
A classe `Agendamento` é responsável pela criação e edição dos agendamentos, permitindo que o usuário associe colaboradores e serviços ao agendamento.

**Métodos:**
- **`handleSave()`**: Salva ou atualiza um agendamento no banco de dados.
- **`handleCheckboxChange()`**: Gerencia as seleções de serviços e colaboradores.
- **`handleClear()`**: Limpa os campos de entrada de dados ao finalizar ou cancelar um agendamento.

### Servicos

**Descrição**: 
A classe `Servicos` permite ao usuário criar, editar, excluir e marcar serviços como favoritos.

**Métodos:**
- **`handleSave()`**: Adiciona ou atualiza um serviço no banco de dados.
- **`handleToggleFavorito()`**: Marca ou desmarca um serviço como favorito.
- **`handleDelete()`**: Exclui um serviço específico do banco de dados.

### Colaboradores

**Descrição**: 
A classe `Colaboradores` permite que os colaboradores sejam adicionados e associados a serviços específicos com a opção de marcar serviços favoritos para priorização.

**Métodos:**
- **`handleSave()`**: Salva um novo colaborador ou atualiza as informações de um colaborador existente.
- **`handleStarPress()`**: Gerencia a prioridade de serviços para colaboradores.

### Estabelecimento

**Descrição**: 
A classe `Estabelecimento` permite o gerenciamento de informações do estabelecimento, como nome, endereço e logotipo.

**Métodos:**
- **`handleSave()`**: Salva ou atualiza as informações gerais do estabelecimento.

---

Essas classes e métodos trabalham juntos para oferecer um sistema de agendamento integrado, permitindo ao usuário criar, visualizar e gerenciar agendamentos, colaboradores e serviços. A `Database` age como camada intermediária entre o frontend do aplicativo e o armazenamento de dados, enquanto os pacotes específicos de telas (`HomeScreen`, `Agendamento`, `Servicos`, `Colaboradores`, e `Estabelecimento`) oferecem interfaces e funcionalidades direcionadas para a interação do usuário com o sistema.