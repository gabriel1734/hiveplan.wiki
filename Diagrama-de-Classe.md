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