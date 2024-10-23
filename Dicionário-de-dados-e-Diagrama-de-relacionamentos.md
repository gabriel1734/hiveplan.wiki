# Dicionário de Dados - Sistema de Agendamento

## Tabelas

### dboAgendamento
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único do agendamento
* **nomeCliente:** TEXT, NOT NULL - Nome completo do cliente
* **telCliente:** TEXT, NOT NULL - Telefone de contato do cliente
* **dataAgendamento:** TEXT, NOT NULL - Data do agendamento (formato: AAAA-MM-DD)
* **horaAgendamento:** TEXT, NOT NULL - Hora do agendamento (formato: HH:MM)
* **atendimento:** NUMERIC (0 ou 1) - Indica se o atendimento foi realizado
* **descricao:** TEXT - Descrição do agendamento

### dboServico
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único do serviço
* **nome:** TEXT, NOT NULL - Nome do serviço
* **descricao:** TEXT - Descrição detalhada do serviço
* **favorito:** NUMERIC (0 ou 1) - Indica se o serviço é favorito

### dboColaborador
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único do colaborador
* **nome:** TEXT, NOT NULL - Nome completo do colaborador

### dboColaboradorServico
* **codColaborador:** INTEGER, NOT NULL - Identificador do colaborador (FOREIGN KEY para dboColaborador.id)
* **codServico:** INTEGER, NOT NULL - Identificador do serviço (FOREIGN KEY para dboServico.id)
* **favorito:** NUMERIC (0 ou 1) - Indica se o serviço é favorito para o colaborador
* **Chave Primária Composta:** (codColaborador, codServico)

### dboAgendamentoServico
* **codAgendamento:** INTEGER , NOT NULL- Identificador do agendamento (FOREIGN KEY para dboAgendamento.id)
* **codServico:** INTEGER, NOT NULL - Identificador do serviço (FOREIGN KEY para dboServico.id)
* **Chave Primária Composta:** (codAgendamento, codServico)

### dboAgendamentoColaborador
* **codAgendamento:** INTEGER, NOT NULL - Identificador do agendamento (FOREIGN KEY para dboAgendamento.id)
* **codColaborador:** INTEGER, NOT NULL - Identificador do colaborador (FOREIGN KEY para dboColaborador.id)
* **Chave Primária Composta:** (codAgendamento, codColaborador)

## Relacionamentos
* **dboAgendamentoServico:** Relaciona agendamentos com os serviços prestados.
* **dboAgendamentoColaborador:** Relaciona agendamentos com os colaboradores responsáveis.
* **dboColaboradorServico:** Relaciona colaboradores com os serviços que podem

# Diagrama de relacionamentos
```mermaid
erDiagram
    dboAgendamento {
        INTEGER id PK
        TEXT nomeCliente
        TEXT telCliente
        TEXT dataAgendamento
        TEXT horaAgendamento
        NUMERIC atendimento
        TEXT descricao
    }
    
    dboServico {
        INTEGER id PK
        TEXT nome
        TEXT descricao
        NUMERIC favorito
    }

    dboColaborador {
        INTEGER id PK
        TEXT nome
    }

    dboColaboradorServico {
        INTEGER codColaborador FK 
        INTEGER codServico FK
        NUMERIC favorito
    }

    dboAgendamentoServico {
        INTEGER codAgendamento FK
        INTEGER codServico FK
    }

    dboAgendamentoColaborador {
        INTEGER codAgendamento FK
        INTEGER codColaborador FK
    }

    dboAgendamento ||--o{ dboAgendamentoServico : ""
    dboAgendamento ||--o{ dboAgendamentoColaborador : ""
    dboColaborador ||--o{ dboColaboradorServico : ""
    dboServico ||--o{ dboColaboradorServico : ""
    dboServico ||--o{ dboAgendamentoServico : ""

```
>Kéven Chales Pereira