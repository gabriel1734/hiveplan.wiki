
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

**Descrição:**  
A tabela `dboAgendamento` armazena informações dos agendamentos feitos pelos clientes, incluindo nome, telefone, data e hora do agendamento. Ela também registra se o atendimento foi realizado e permite adicionar uma descrição para cada agendamento. Esta tabela é central para o sistema de agendamento, pois mantém o registro de todos os compromissos.

---

### dboServico
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único do serviço
* **nome:** TEXT, NOT NULL - Nome do serviço
* **descricao:** TEXT - Descrição detalhada do serviço
* **favorito:** NUMERIC (0 ou 1) - Indica se o serviço é favorito

**Descrição:**  
A tabela `dboServico` contém os detalhes dos serviços oferecidos, como nome e uma descrição detalhada de cada serviço. Um campo indica se o serviço é marcado como favorito. Esta tabela ajuda a listar e descrever os serviços disponíveis no sistema.

---

### dboColaborador
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único do colaborador
* **nome:** TEXT, NOT NULL - Nome completo do colaborador

**Descrição:**  
A tabela `dboColaborador` armazena informações sobre os colaboradores da empresa, incluindo o nome completo. Ela facilita a associação dos colaboradores aos serviços que realizam e aos agendamentos, identificando quem é responsável por cada atendimento.

---

### dboColaboradorServico
* **codColaborador:** INTEGER, NOT NULL - Identificador do colaborador (FOREIGN KEY para dboColaborador.id)
* **codServico:** INTEGER, NOT NULL - Identificador do serviço (FOREIGN KEY para dboServico.id)
* **favorito:** NUMERIC (0 ou 1) - Indica se o serviço é favorito para o colaborador
* **Chave Primária Composta:** (codColaborador, codServico)

**Descrição:**  
A tabela `dboColaboradorServico` serve para relacionar colaboradores aos serviços que eles estão aptos a realizar. Esta tabela permite marcar serviços como favoritos para cada colaborador. Cada entrada associa um colaborador a um serviço específico, criando um vínculo entre ambos.

---

### dboAgendamentoServico
* **codAgendamento:** INTEGER, NOT NULL - Identificador do agendamento (FOREIGN KEY para dboAgendamento.id)
* **codServico:** INTEGER, NOT NULL - Identificador do serviço (FOREIGN KEY para dboServico.id)
* **Chave Primária Composta:** (codAgendamento, codServico)

**Descrição:**  
A tabela `dboAgendamentoServico` relaciona os agendamentos aos serviços solicitados. Cada registro nesta tabela representa um serviço específico incluído em um determinado agendamento, permitindo que um agendamento tenha múltiplos serviços associados.

---

### dboAgendamentoColaborador
* **codAgendamento:** INTEGER, NOT NULL - Identificador do agendamento (FOREIGN KEY para dboAgendamento.id)
* **codColaborador:** INTEGER, NOT NULL - Identificador do colaborador (FOREIGN KEY para dboColaborador.id)
* **Chave Primária Composta:** (codAgendamento, codColaborador)

**Descrição:**  
A tabela `dboAgendamentoColaborador` relaciona os agendamentos aos colaboradores responsáveis. Cada registro representa um colaborador designado para um agendamento específico, permitindo que múltiplos colaboradores atendam a um único agendamento.

---

### dboEmpresa
* **id:** INTEGER (PRIMARY KEY, AUTOINCREMENT, NOT NULL) - Identificador único da empresa
* **nomeEmpresa:** TEXT, NOT NULL - Nome da empresa
* **telefoneEmpresa:** TEXT, NOT NULL - Telefone de contato da empresa
* **enderecoEmpresa:** TEXT, NOT NULL - Endereço físico da empresa
* **logo:** TEXT - Caminho ou URL para o logo da empresa
* **ramoEmpresa:** TEXT, NOT NULL - Ramo de atuação da empresa
* **msgConfiguracao:** TEXT - Mensagem de configuração para agendamento

**Descrição:**  
A tabela `dboEmpresa` guarda as informações básicas sobre a empresa, como nome, telefone, endereço, ramo de atuação e logo. Esta tabela centraliza as informações sobre a própria empresa, fornecendo detalhes importantes que podem ser usados em configurações e identificação da empresa no sistema.

---

## Relacionamentos

- **dboAgendamentoServico:** Relaciona agendamentos com os serviços prestados.
- **dboAgendamentoColaborador:** Relaciona agendamentos com os colaboradores responsáveis.
- **dboColaboradorServico:** Relaciona colaboradores com os serviços que podem realizar, incluindo marcação de favoritos.

---

### Diagrama de Relacionamentos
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

    dboEmpresa {
        INTEGER id PK
        TEXT nomeEmpresa
        TEXT telefoneEmpresa
        TEXT enderecoEmpresa
        TEXT logo
        TEXT ramoEmpresa
        TEXT msgConfiguracao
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
