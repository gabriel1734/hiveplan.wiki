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

