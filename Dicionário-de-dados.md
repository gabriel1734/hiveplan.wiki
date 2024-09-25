# Dicionário de Dados

## Tabela: `dboAgendamentos`

| Nome da Coluna       | Tipo de Dados | Descrição                                                    |
|----------------------|---------------|-------------------------------------------------------------|
| `id`                 | INTEGER       | Identificador único do agendamento (chave primária, autoincremento). |
| `nomeCliente`        | TEXT          | Nome do cliente que fez o agendamento.                     |
| `telCliente`         | TEXT          | Número de telefone do cliente.                              |
| `dataAgendamento`    | TEXT          | Data do agendamento (formato sugerido: YYYY-MM-DD).       |
| `horaAgendamento`    | TEXT          | Hora do agendamento (formato sugerido: HH:MM).            |
| `tipoAgendamento`    | INTEGER       | Identificador do tipo de agendamento (chave estrangeira).  |
| `descricao`          | TEXT          | Descrição adicional do agendamento (opcional).             |

## Tabela: `dboTipoAgendamento`

| Nome da Coluna       | Tipo de Dados | Descrição                                                    |
|----------------------|---------------|-------------------------------------------------------------|
| `id`                 | INTEGER       | Identificador único do tipo de agendamento (chave primária, autoincremento). |
| `nomeTipo`           | TEXT          | Nome do tipo de agendamento (ex: "Consulta", "Serviço").   |
| `descricao`          | TEXT          | Descrição adicional do tipo de agendamento (opcional).      |

## Relacionamentos
- A tabela `dboAgendamentos` possui um relacionamento com a tabela `dboTipoAgendamento` através da coluna `tipoAgendamento`, que é uma chave estrangeira referenciando o `id` na tabela `dboTipoAgendamento`.
