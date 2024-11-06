# Digrama de casos de uso

```mermaid
flowchart LR
    subgraph "Sistema de Agendamento"
        rf1((Marcar Agendamento))
        rf2((Exibir Agendamento no Painel))
        rf3((Manutenção de Serviços))
        rf4((Vinculação de Colaboradores))
        rf5((Gerenciamento de Atendimentos))
        rf6((Primeira Utilização do Aplicativo))
        rf7((Configurações do Aplicativo))
        rf8((Importação de Serviços Comuns))
        rf9((Configuração de Tema))
    end

    usuario[Usuário👤]
    bd[Banco de Dados📂]

    usuario --> rf1
    usuario --> rf2
    usuario --> rf3
    usuario --> rf4
    usuario --> rf5
    usuario --> rf6
    usuario --> rf7
    usuario --> rf8
    usuario --> rf9
    
    rf1 -. includes .-> rf2
    rf1 --> bd
    rf3 --> bd
    rf4 --> bd
    rf5 -. updates .-> rf2
    rf5 --> bd
    rf6 --> bd
    rf7 --> bd
    rf8 --> bd
    rf9 --> bd
```

### Descrição do Diagrama

#### Atores e Serviços
- **Usuário**: Principal ator interagindo com todos os casos de uso.
- **Banco de Dados (bd)**: Conectado a vários casos de uso para armazenar e recuperar informações essenciais.
- **Serviço de Notificação**: Notifica o usuário sobre atualizações nos atendimentos.
- **Autenticação**: Verifica a identidade do usuário, especialmente na primeira utilização e nas configurações.

#### Casos de Uso
1. **Marcar Agendamento (rf1)**: Inclui o caso de "Exibir Agendamento no Painel" para visualizar o novo agendamento.
2. **Exibir Agendamento no Painel (rf2)**: Mostra os agendamentos do dia, interagindo com o banco de dados.
3. **Manutenção de Serviços (rf3)**: Permite gerenciar os serviços disponíveis no sistema e salva no banco de dados.
4. **Vinculação de Colaboradores (rf4)**: Associa colaboradores aos serviços, com dados armazenados no banco.
5. **Gerenciamento de Atendimentos (rf5)**: Atualiza o painel de agendamentos e usa o serviço de notificação para informar o usuário ao final do atendimento.
6. **Primeira Utilização do Aplicativo (rf6)**: Realiza configurações iniciais, com autenticação e armazenamento no banco.
7. **Configurações do Aplicativo (rf7)**: Permite ao usuário modificar as configurações do aplicativo, armazenadas no banco.
8. **Importação de Serviços Comuns (rf8)**: Carrega serviços comuns ao ramo de atividade escolhido, com dados salvos no banco.
9. **Configuração de Tema (rf9)**: Permite ao usuário selecionar o tema do aplicativo, interagindo com o banco de dados e a autenticação para personalização.
