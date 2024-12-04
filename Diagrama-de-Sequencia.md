
RF01 - Novo Agendamento: O usuário inicia um novo agendamento, preenchendo dados como cliente, serviço e horário. O sistema valida esses dados e, se forem válidos, armazena o agendamento no banco de dados e atualiza as agendas dos envolvidos. Caso contrário, exibe uma mensagem de erro.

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

RF02 - Exibir Agendamentos do Dia: Ao iniciar o aplicativo, o sistema solicita os agendamentos do dia ao banco de dados e os exibe na tela inicial para o usuário.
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
RF03 - Adicionar Serviço: O usuário insere informações de um novo serviço. O sistema valida e armazena esses dados no banco de dados, confirmando a criação ao usuário e atualizando a lista de serviços.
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

RF04 - Editar Serviço (Colaboradores): O usuário acessa a edição de serviço para selecionar colaboradores com afinidade para o serviço em questão. O sistema valida, vincula os colaboradores ao serviço no banco de dados e exibe uma confirmação ao usuário.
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
RF05 - Atualizar Atendimento: O usuário seleciona um agendamento para editar ou adicionar serviços e colaboradores. O sistema valida as alterações, armazena as atualizações no banco de dados e exibe uma confirmação.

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

RF06 - Primeira Inicialização: Na primeira execução, o sistema exibe uma mensagem de boas-vindas, permitindo ao usuário inserir dados iniciais, que são então armazenados no banco de dados. Caso não seja a primeira inicialização, o sistema carrega diretamente a tela principal.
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
RF07 - Configurações: O usuário acessa as configurações e altera informações do sistema. As mudanças são armazenadas no banco de dados e uma mensagem de sucesso é exibida.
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

RF08 - Seleção de Ramo de Atividade: O usuário seleciona um ramo de atividade para carregar serviços comuns. Ele pode importar serviços adicionais de outros ramos, que são carregados e exibidos no sistema.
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
RF09 - Alterar Tema do Aplicativo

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
---
---

RF10 - Compartilhar Informações de Atendimento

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
---
---

RF11 - Listar e Filtrar Clientes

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
---
---

RF12 - Realizar Backup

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
---
---

RF13 - Restaurar Backup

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
---
---

RF14 - Reinicializar Aplicativo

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
```
---
---









