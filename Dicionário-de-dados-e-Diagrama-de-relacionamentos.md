# Dicionário de Dados

## dboAgendamento
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| id                 | INTEGER   | PRIMARY KEY, AUTOINCREMENT, NOT NULL      |
| nomeCliente        | TEXT      | NOT NULL                                   |
| telCliente         | TEXT      | NOT NULL                                   |
| dataAgendamento    | TEXT      | NOT NULL                                   |
| horaAgendamento    | TEXT      | NOT NULL                                   |
| atendimento        | NUMERIC   |                                            |
| descricao          | TEXT      |                                            |

## dboServico
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| id                 | INTEGER   | PRIMARY KEY, AUTOINCREMENT, NOT NULL      |
| nome               | TEXT      | NOT NULL                                   |
| descricao          | TEXT      |                                            |
| favorito           | NUMERIC   |                                            |

## dboColaborador
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| id                 | INTEGER   | PRIMARY KEY, AUTOINCREMENT, NOT NULL      |
| nome               | TEXT      | NOT NULL                                   |

## dboColaboradorServico
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| codColaborador     | INTEGER   | NOT NULL, DEFAULT 1, FOREIGN KEY REFERENCES dboColaborador ON DELETE SET DEFAULT |
| codServico         | INTEGER   | NOT NULL, DEFAULT 1, FOREIGN KEY REFERENCES dboServico ON DELETE SET DEFAULT     |
| favorito           | NUMERIC   |                                            |
| **PRIMARY KEY**    |           | (codColaborador, codServico)               |

## dboAgendamentoServico
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| codAgendamento     | INTEGER   | NOT NULL, FOREIGN KEY REFERENCES dboAgendamento |
| codServico         | INTEGER   | NOT NULL, DEFAULT 1, FOREIGN KEY REFERENCES dboServico ON DELETE SET DEFAULT     |
| **PRIMARY KEY**    |           | (codAgendamento, codServico)               |

## dboAgendamentoColaborador
| Coluna            | Tipo      | Restrições                                 |
|--------------------|-----------|--------------------------------------------|
| codAgendamento     | INTEGER   | NOT NULL, FOREIGN KEY REFERENCES dboAgendamento |
| codColaborador     | INTEGER   | NOT NULL, DEFAULT 1, FOREIGN KEY REFERENCES dboColaborador ON DELETE SET DEFAULT   |
| **PRIMARY KEY**    |           | (codAgendamento, codColaborador)           |


# Diagrama de relacionamentos
```mermaid
erDiagram
    dboAgendamentos {
        INTEGER id PK
        TEXT nomeCliente
        TEXT telCliente
        TEXT dataAgendamento
        TEXT horaAgendamento
        INTEGER tipoAgendamento FK
        TEXT descricao
    }

    dboTipoAgendamento {
        INTEGER id PK
        TEXT nomeTipo
        TEXT descricao
    }

    dboAgendamentos ||--o{ dboTipoAgendamento : "tipoAgendamento"

```
## Relacionamentos
- A tabela `dboAgendamentos` possui um relacionamento com a tabela `dboTipoAgendamento` através da coluna `tipoAgendamento`, que é uma chave estrangeira referenciando o `id` na tabela `dboTipoAgendamento`.

>Kéven Chales Pereira