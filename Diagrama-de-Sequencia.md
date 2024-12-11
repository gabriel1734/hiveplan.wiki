# Diagramas de Sequência Ajustados

## RF01 - Novo Agendamento
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Clicar em "+" para Novo Agendamento
    Sistema -->> Usuário: Exibir Tela de Agendamento
    Usuário ->> Sistema: Inserir Cliente, Serviço, Profissional, Data, Hora e Observações
    Sistema ->> Sistema: Validar Dados
    alt Dados Válidos
        Sistema ->> BancoDeDados: Criar Novo Registro de Agendamento
        BancoDeDados -->> Sistema: Confirmar Armazenamento
        Sistema ->> BancoDeDados: Atualizar Agenda de Profissional e Cliente
        BancoDeDados -->> Sistema: Confirmação de Atualização
        Sistema -->> Usuário: Exibir Confirmação de Agendamento
    else Dados Inválidos
        Sistema -->> Usuário: Exibir Erro (ex.: Horário Indisponível)
    end
```

## RF02 - Exibir Agendamentos do Dia
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Iniciar Aplicativo
    Sistema ->> BancoDeDados: Solicitar Agendamentos do Dia
    BancoDeDados -->> Sistema: Retornar Lista de Agendamentos
    Sistema ->> Sistema: Preparar Dados para Exibição
    Sistema -->> Usuário: Exibir Tela Inicial com Agendamentos do Dia
```

## RF03 - Adicionar Serviço
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Clicar em "Adicionar Serviço"
    Sistema -->> Usuário: Mostrar Formulário de Serviço
    Usuário ->> Sistema: Inserir Nome, Descrição e Favorito
    Sistema ->> Sistema: Validar Dados
    alt Dados Válidos
        Sistema ->> BancoDeDados: Armazenar Serviço
        BancoDeDados -->> Sistema: Confirmação de Armazenamento
        Sistema -->> Usuário: Mostrar Confirmação e Atualizar Lista
    else Dados Inválidos
        Sistema -->> Usuário: Exibir Erro
    end
```

## RF04 - Editar Serviço (Colaboradores)
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Acessar Edição de Serviço
    Sistema -->> Usuário: Mostrar Lista de Colaboradores
    Usuário ->> Sistema: Selecionar Colaboradores com Afinidade
    Sistema ->> Sistema: Validar e Priorizar Afinidade
    Sistema ->> BancoDeDados: Vincular Colaborador ao Serviço
    BancoDeDados -->> Sistema: Confirmação de Vinculação
    Sistema -->> Usuário: Mostrar Confirmação de Atualização
```

## RF05 - Atualizar Atendimento
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Selecionar Agendamento
    Sistema -->> Usuário: Mostrar Tela de Atendimento
    Usuário ->> Sistema: Adicionar/Editar Serviços e Colaboradores
    Sistema ->> Sistema: Validar e Priorizar Colaboradores
    Sistema ->> BancoDeDados: Armazenar Atualizações de Atendimento
    BancoDeDados -->> Sistema: Confirmação de Atualização
    Sistema -->> Usuário: Mostrar Confirmação e Atualizar Lista
```

## RF06 - Primeira Inicialização
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Sistema ->> Sistema: Verificar Primeira Inicialização
    alt Primeira Inicialização
        Sistema -->> Usuário: Exibir Mensagem de Boas-vindas e Introdução
        Usuário ->> Sistema: Inserir Dados Iniciais
        Sistema ->> BancoDeDados: Armazenar Dados Iniciais
        BancoDeDados -->> Sistema: Confirmação de Armazenamento
        Sistema -->> Usuário: Exibir Tela Principal
    else Já Inicializado
        Sistema -->> Usuário: Exibir Tela Principal
    end
```

## RF07 - Configurações
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Acessar Configurações
    Sistema -->> Usuário: Exibir Opções de Configuração
    Usuário ->> Sistema: Alterar Informações
    Sistema ->> BancoDeDados: Atualizar Informações no Banco de Dados
    BancoDeDados -->> Sistema: Confirmação de Atualização
    Sistema -->> Usuário: Exibir Mensagem de Sucesso
```

## RF08 - Seleção de Ramo de Atividade
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Selecionar Ramo de Atividade
    Sistema ->> BancoDeDados: Carregar Serviços Comuns ao Ramo
    BancoDeDados -->> Sistema: Retornar Lista de Serviços
    Sistema -->> Usuário: Exibir Serviços Carregados
    alt Importar Outros Serviços
        Usuário ->> Sistema: Importar Serviços de Outro Ramo
        Sistema ->> BancoDeDados: Carregar Serviços do Ramo Adicional
        BancoDeDados -->> Sistema: Retornar Serviços do Ramo Adicional
        Sistema -->> Usuário: Atualizar Lista de Serviços
    end
```

## RF09 - Alterar Tema do Aplicativo
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Acessar Configurações
    Sistema -->> Usuário: Exibir Opções de Configuração
    Usuário ->> Sistema: Selecionar Tema (Claro, Escuro ou Automático)
    Sistema ->> BancoDeDados: Atualizar Configuração de Tema
    BancoDeDados -->> Sistema: Confirmar Atualização
    Sistema -->> Usuário: Aplicar Tema e Exibir Mensagem de Sucesso
```

## RF10 - Compartilhar Informações de Atendimento
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema

    Usuário ->> Sistema: Acessar Detalhes do Atendimento
    Sistema -->> Usuário: Exibir Detalhes do Atendimento
    Usuário ->> Sistema: Selecionar "Compartilhar"
    Sistema ->> Sistema: Gerar Texto com Detalhes do Atendimento
    Sistema -->> Usuário: Exibir Opções de Compartilhamento
```

## RF11 - Listar e Filtrar Clientes
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Acessar Lista de Clientes
    Sistema -->> Usuário: Exibir Tela de Listagem de Clientes
    Usuário ->> Sistema: Aplicar Filtros (ex.: Nome ou Período)
    Sistema ->> BancoDeDados: Consultar Clientes com Base nos Filtros
    BancoDeDados -->> Sistema: Retornar Lista Filtrada
    Sistema -->> Usuário: Exibir Clientes Filtrados
```

## RF12 - Realizar Backup
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Solicitar Backup
    Sistema ->> BancoDeDados: Obter Todos os Dados do Sistema
    BancoDeDados -->> Sistema: Dados Recuperados
    Sistema ->> Sistema: Criar Arquivo de Backup
    Sistema -->> Usuário: Confirmar Sucesso e Permitir Download/Compartilhamento
```

## RF13 - Restaurar Backup
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Selecionar Arquivo de Backup
    Sistema ->> Sistema: Validar Arquivo de Backup
    alt Arquivo Válido
        Sistema ->> BancoDeDados: Substituir Dados Existentes
        BancoDeDados -->> Sistema: Confirmar Restauração
        Sistema -->> Usuário: Exibir Mensagem de Sucesso
    else Arquivo Inválido
        Sistema -->> Usuário: Exibir Erro
    end
```

## RF14 - Reinicializar Aplicativo
```mermaid
sequenceDiagram
    participant Usuário
    participant Sistema
    participant BancoDeDados as "Banco de Dados"

    Usuário ->> Sistema: Solicitar Reinicialização
    Sistema -->> Usuário: Solicitar Confirmação (Senha, PIN, etc.)
    Usuário ->> Sistema: Confirmar Operação
    Sistema ->> BancoDeDados: Excluir Todos os Dados
    BancoDeDados -->> Sistema: Confirmar Exclusão
    Sistema ->> Sistema: Restaurar Configurações Iniciais
    Sistema -->> Usuário: Exibir Tela de Boas-vindas
