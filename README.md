# InfraManager --- Gestão Inteligente de Infraestrutura

> **Controle sua infraestrutura. Simplifique sua gestão.**

O **InfraManager** é uma aplicação web para centralizar o gerenciamento
de ativos de TI, redes, manutenções e disponibilidade de dispositivos. O
projeto será desenvolvido em dupla, unindo conhecimentos de
**desenvolvimento Full Stack** e **Redes de Computadores**, com foco em
aprendizado prático e portfólio profissional.

> **Status:** Planejamento\
> **Nível:** Intermediário\
> **Objetivo:** Portfólio profissional para os dois desenvolvedores\
> **Previsão inicial:** 8 a 10 semanas, sujeita a ajustes conforme
> disponibilidade e escopo

------------------------------------------------------------------------

## 1. Visão geral

Empresas podem possuir dezenas ou centenas de computadores, notebooks,
impressoras, roteadores, switches e servidores. Quando essas informações
ficam espalhadas em planilhas e documentos, torna-se difícil acompanhar
o patrimônio, os endereços IP, as manutenções e os problemas de
conectividade.

O InfraManager pretende centralizar essas informações em uma única
plataforma, oferecendo:

-   Inventário de equipamentos de TI.
-   Organização de interfaces, endereços IP e segmentos de rede.
-   Abertura e acompanhamento de chamados técnicos.
-   Histórico de manutenções.
-   Monitoramento de disponibilidade de dispositivos autorizados.
-   Alertas e relatórios.
-   Controle de usuários e permissões.
-   Auditoria de atividades importantes.

## 2. Objetivos

### Objetivo geral

Desenvolver uma aplicação web para apoiar a gestão de infraestrutura de
TI, integrando funcionalidades de software e conceitos de redes de
computadores.

### Objetivos específicos

-   Facilitar o cadastro e a consulta de ativos de TI.
-   Organizar informações de rede e endereçamento IP.
-   Registrar incidentes e manutenções.
-   Acompanhar a disponibilidade de dispositivos autorizados.
-   Exibir indicadores úteis em um painel administrativo.
-   Aplicar boas práticas de desenvolvimento, segurança, documentação e
    trabalho em equipe.

## 3. Escopo funcional

O sistema será dividido em módulos. A primeira entrega deverá priorizar
um MVP (Produto Mínimo Viável); funcionalidades avançadas serão
implementadas após a validação dessa versão.

### 3.1 Dashboard

-   Exibir quantidade total de equipamentos.
-   Mostrar equipamentos ativos e inativos, conforme os registros
    disponíveis.
-   Exibir chamados e manutenções pendentes.
-   Apresentar alertas de infraestrutura.
-   Mostrar gráficos e indicadores resumidos.

### 3.2 Gestão de equipamentos

-   Cadastrar computadores, notebooks, impressoras, roteadores, switches
    e servidores.
-   Registrar patrimônio, categoria, marca, modelo e número de série.
-   Consultar, editar e desativar registros.
-   Pesquisar e filtrar equipamentos.
-   Consultar detalhes e histórico de cada equipamento.

### 3.3 Gestão de redes

-   Cadastrar interfaces de rede.
-   Registrar endereços IP, máscara, gateway e DNS.
-   Organizar segmentos de rede e VLANs.
-   Associar interfaces e endereços aos equipamentos.
-   Consultar informações de endereçamento e identificação dos
    dispositivos.

### 3.4 Manutenção e chamados

-   Abrir chamados técnicos.
-   Descrever problemas e incidentes.
-   Atribuir responsáveis.
-   Acompanhar status e prioridade.
-   Registrar intervenções e histórico de manutenção.

### 3.5 Monitoramento

-   Verificar a disponibilidade de dispositivos autorizados.
-   Registrar resultados de verificações de conectividade.
-   Coletar latência quando aplicável.
-   Identificar dispositivos sem resposta.
-   Gerar alertas de indisponibilidade.
-   Consultar histórico de verificações.

O monitoramento será implementado inicialmente de forma simples e
controlada. O agente Python será um componente separado, que enviará
resultados para uma API protegida do backend.

### 3.6 Usuários e permissões

Perfis inicialmente previstos:

-   **Administrador:** gerencia usuários, configurações e todos os
    módulos.
-   **Técnico de TI:** gerencia equipamentos, chamados e atividades
    técnicas conforme suas permissões.
-   **Visualizador:** consulta informações permitidas, sem realizar
    alterações.

As permissões definitivas serão detalhadas durante a implementação.

### 3.7 Relatórios

-   Inventário de equipamentos.
-   Equipamentos por categoria.
-   Histórico de manutenções.
-   Relatórios de disponibilidade.
-   Filtros por período, categoria e status.
-   Exportação de relatórios, prevista para uma etapa posterior.

### 3.8 Auditoria

-   Registrar atividades relevantes.
-   Identificar o usuário responsável por uma alteração.
-   Registrar data e horário.
-   Consultar eventos administrativos e operacionais.

## 4. Tecnologias propostas

As tecnologias abaixo formam a stack planejada. Versões e bibliotecas
poderão ser definidas e fixadas no início da implementação.

### Frontend

  Tecnologia     Finalidade
  -------------- -------------------------------------------
  React.js       Construção da interface e dos componentes
  Tailwind CSS   Estilização e responsividade
  Recharts       Gráficos e indicadores
  Axios          Comunicação com a API

### Backend

  Tecnologia                 Finalidade
  -------------------------- --------------------------------
  Node.js                    Ambiente de execução
  Express.js                 Rotas e API REST
  JWT                        Autenticação baseada em tokens
  Bcrypt                     Hash de senhas
  Zod ou express-validator   Validação de dados

### Banco de dados e infraestrutura

  Tecnologia     Finalidade
  -------------- ------------------------------------------------------------
  MySQL          Banco de dados relacional
  Python         Agente de monitoramento
  ICMP           Verificações de conectividade em dispositivos autorizados
  SNMP           Possível coleta de informações de dispositivos compatíveis
  Docker         Padronização do ambiente e implantação
  Git e GitHub   Versionamento e colaboração

## 5. Arquitetura da aplicação

A arquitetura proposta separa a interface, a API, o banco de dados e o
agente de monitoramento.

``` text
[ Usuário ]
     |
     v
[ Frontend React ]
     |
     | HTTPS / API REST
     v
[ Backend Node.js + Express ]
     |
     +----------------------+
     |                      |
     v                      v
[ Banco MySQL ]     [ API de monitoramento ]
                            ^
                            |
                    [ Agente Python ]
                            |
                    [ Dispositivos autorizados ]
```

### Responsabilidades de cada parte

-   **React:** apresenta telas, formulários, tabelas, gráficos e
    navegação.
-   **Node.js/Express:** autentica usuários, valida solicitações, aplica
    regras de negócio e controla o acesso aos dados.
-   **MySQL:** armazena usuários, equipamentos, redes, chamados,
    verificações e históricos.
-   **Agente Python:** executa verificações autorizadas e envia
    resultados ao backend por uma interface protegida.

O frontend não deverá acessar o banco de dados diretamente. Toda
operação será realizada por meio da API.

## 6. Estrutura inicial de pastas

``` text
infra-manager/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── layouts/
│       ├── pages/
│       │   ├── Dashboard/
│       │   ├── Equipamentos/
│       │   ├── Redes/
│       │   ├── Manutencoes/
│       │   ├── Monitoramento/
│       │   ├── Usuarios/
│       │   └── Relatorios/
│       ├── services/
│       ├── hooks/
│       ├── contexts/
│       ├── routes/
│       ├── utils/
│       └── App.jsx
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── validators/
│   │   ├── utils/
│   │   └── server.js
│   └── package.json
│
├── monitoring/
│   ├── agents/
│   ├── services/
│   ├── config/
│   └── requirements.txt
│
├── database/
│   ├── migrations/
│   └── seeds/
│
├── docs/
│   ├── arquitetura.md
│   ├── requisitos.md
│   ├── banco-de-dados.md
│   └── api.md
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

A estrutura poderá evoluir conforme os módulos forem implementados.

## 7. Modelagem inicial do banco de dados

Tabelas inicialmente previstas:

  Tabela                   Responsabilidade
  ------------------------ ---------------------------------------
  `users`                  Usuários do sistema
  `roles`                  Perfis e permissões
  `equipment`              Cadastro de equipamentos
  `equipment_categories`   Categorias dos equipamentos
  `network_interfaces`     Interfaces de rede dos equipamentos
  `ip_addresses`           Endereços IP associados às interfaces
  `network_segments`       Segmentos e VLANs
  `maintenance_tickets`    Chamados técnicos
  `maintenance_history`    Histórico das intervenções
  `monitoring_checks`      Resultados das verificações
  `alerts`                 Alertas de infraestrutura
  `audit_logs`             Histórico de atividades

### Relacionamentos principais

-   Um usuário pode abrir vários chamados.
-   Uma categoria pode estar associada a vários equipamentos.
-   Um equipamento pode possuir várias interfaces de rede.
-   Uma interface pode ter endereços IP associados ao longo do tempo.
-   Um equipamento pode possuir vários registros de monitoramento.
-   Um equipamento pode ter várias manutenções.

A modelagem definitiva deverá ser documentada em um DER (Diagrama
Entidade-Relacionamento), com chaves primárias, estrangeiras,
cardinalidades, restrições e regras de integridade. A estrutura de IPs
deverá considerar equipamentos com mais de uma interface e possíveis
alterações de endereçamento.

## 8. Divisão de responsabilidades

O projeto será desenvolvido em dupla. A divisão abaixo define
responsabilidades principais, mas decisões e entregas importantes
deverão ser revisadas pelos dois.

### Desenvolvedor Full Stack --- Gelber

-   Desenvolver a interface em React.
-   Construir o dashboard e os componentes visuais.
-   Desenvolver APIs com Node.js e Express.
-   Implementar autenticação e autorização.
-   Implementar integração com MySQL.
-   Integrar frontend, backend e monitoramento.
-   Criar testes automatizados das funcionalidades da aplicação.

### Desenvolvedora de Redes --- parceira

-   Planejar a arquitetura de rede do laboratório.
-   Elaborar o plano de endereçamento IP.
-   Estudar e configurar VLANs em ambiente de laboratório.
-   Definir estratégias e parâmetros de monitoramento.
-   Participar do desenvolvimento do agente Python.
-   Realizar testes de conectividade e latência.
-   Documentar a topologia e a infraestrutura utilizada.

### Responsabilidades compartilhadas

-   Levantamento de requisitos.
-   Modelagem e revisão do banco de dados.
-   Segurança da aplicação e da infraestrutura.
-   Testes de integração.
-   Documentação técnica.
-   Revisão de código.
-   Apresentação e demonstração do produto.

Ambos deverão participar das decisões técnicas e compreender a
integração entre software e redes.

## 9. Requisitos funcionais

-   **RF01:** O sistema deve permitir autenticação de usuários.
-   **RF02:** O sistema deve permitir cadastrar, consultar, editar e
    desativar equipamentos.
-   **RF03:** O sistema deve permitir gerenciar interfaces e endereços
    IP.
-   **RF04:** O sistema deve permitir cadastrar e acompanhar chamados
    técnicos.
-   **RF05:** O sistema deve registrar manutenções.
-   **RF06:** O sistema deve registrar verificações de dispositivos
    autorizados.
-   **RF07:** O sistema deve gerar alertas de indisponibilidade conforme
    regras configuradas.
-   **RF08:** O sistema deve disponibilizar relatórios.
-   **RF09:** O sistema deve controlar permissões por perfil.
-   **RF10:** O sistema deve registrar atividades importantes para
    auditoria.

## 10. Requisitos não funcionais

-   **RNF01:** A interface deve ser responsiva.
-   **RNF02:** As senhas devem ser armazenadas com hash seguro.
-   **RNF03:** As rotas protegidas da API devem exigir autenticação.
-   **RNF04:** Os dados recebidos devem ser validados no servidor.
-   **RNF05:** O acesso às funcionalidades deve respeitar as permissões
    do usuário.
-   **RNF06:** O código deve ser organizado e documentado.
-   **RNF07:** O banco deve manter integridade referencial.
-   **RNF08:** Funcionalidades críticas devem possuir testes
    automatizados.

## 11. Segurança e boas práticas

-   Armazenar senhas com bcrypt, nunca em texto puro.
-   Utilizar tokens de autenticação com expiração e validação adequada.
-   Aplicar middleware de autenticação e autorização.
-   Utilizar consultas SQL parametrizadas ou ORM com proteção contra
    injeção.
-   Validar entradas no backend.
-   Armazenar segredos e credenciais em variáveis de ambiente.
-   Não versionar arquivos `.env`.
-   Registrar atividades administrativas relevantes.
-   Restringir o monitoramento a redes e dispositivos autorizados.
-   Proteger a comunicação entre o agente Python e a API.

O monitoramento será realizado em laboratório próprio ou em ambientes
para os quais a equipe tenha autorização explícita. Não serão realizadas
varreduras indiscriminadas em redes de terceiros.

## 12. Cronograma estimado

Previsão inicial de 8 semanas, com até 2 semanas adicionais para
integração, correções e apresentação.

  -----------------------------------------------------------------------
  Período                             Entregas principais
  ----------------------------------- -----------------------------------
  Semana 1                            Requisitos, identidade visual, DER,
                                      arquitetura e GitHub

  Semana 2                            Estrutura React/Express, MySQL e
                                      autenticação

  Semana 3                            Cadastro e gestão de equipamentos

  Semana 4                            Interfaces, endereços IP, segmentos
                                      e VLANs

  Semana 5                            Chamados, responsáveis e histórico
                                      de manutenção

  Semana 6                            Agente Python, conectividade,
                                      latência e alertas

  Semana 7                            Dashboard, gráficos, relatórios e
                                      auditoria

  Semana 8                            Testes, correções, Docker,
                                      documentação e demonstração

  Semanas 9--10                       Margem para aperfeiçoamento e
                                      integração, se necessário
  -----------------------------------------------------------------------

O cronograma é uma estimativa e poderá ser ajustado conforme a
disponibilidade da dupla e a complexidade encontrada.

## 13. Estratégia de desenvolvimento e Git

Será utilizado um repositório compartilhado no GitHub, com branches para
funcionalidades e revisão por pull request.

Fluxo sugerido:

``` text
main
  |
  └── develop
        |
        ├── feature/dashboard
        ├── feature/equipment
        ├── feature/network
        ├── feature/maintenance
        ├── feature/monitoring
        └── feature/auth
```

### Regras de colaboração

-   Não enviar alterações diretamente para `main`.
-   Criar uma branch para cada funcionalidade.
-   Abrir pull requests para integrar alterações.
-   Revisar o código um do outro.
-   Resolver conflitos antes da integração.
-   Manter tarefas e problemas registrados no GitHub Projects.
-   Fazer commits pequenos e descritivos.

### Exemplos de mensagens de commit

``` text
feat: implement equipment registration
feat: add network monitoring agent
fix: correct IP validation
docs: update database architecture
test: add authentication tests
```

## 14. MVP e evolução

### Primeira versão --- MVP

-   [ ] Login e autenticação.
-   [ ] Dashboard inicial.
-   [ ] Cadastro e consulta de equipamentos.
-   [ ] Cadastro de interfaces e endereços IP.
-   [ ] Gestão básica de chamados.
-   [ ] Primeira versão do monitoramento.
-   [ ] Controle de usuários e permissões.
-   [ ] Integração com o banco de dados.

### Segunda versão --- evolução

-   [ ] Monitoramento mais avançado.
-   [ ] Alertas automáticos configuráveis.
-   [ ] Relatórios exportáveis.
-   [ ] Auditoria completa.
-   [ ] Melhorias de segurança.
-   [ ] Docker e implantação.
-   [ ] Melhorias de usabilidade e desempenho.

## 15. Identidade visual

Direção visual inicialmente sugerida:

-   Tema claro.
-   Branco como cor de fundo.
-   Azul como cor principal.
-   Azul-escuro para navegação e elementos de destaque.
-   Layout administrativo com menu lateral.
-   Cards de indicadores.
-   Tabelas com filtros e pesquisa.
-   Gráficos objetivos.
-   Interface adaptável para desktop, tablet e celular.

A identidade visual definitiva será validada pela dupla antes da
implementação.

## 16. Portfólio e apresentação

O projeto deverá ser apresentado como um produto de software, incluindo:

-   README atualizado.
-   Descrição do problema e dos objetivos.
-   Tecnologias utilizadas.
-   Diagrama da arquitetura.
-   Diagrama do banco de dados.
-   Capturas de tela da aplicação.
-   Instruções de instalação e execução.
-   Documentação da API.
-   Dados de demonstração, sem informações reais ou sensíveis.
-   Vídeo curto demonstrando os principais fluxos.
-   Créditos e descrição das contribuições individuais.

### Competências demonstradas

**Desenvolvimento Full Stack:**

-   React e construção de interfaces.
-   Node.js e APIs REST.
-   Autenticação e autorização.
-   Modelagem e consultas SQL.
-   Integração entre serviços.
-   Testes e versionamento.

**Redes de Computadores:**

-   Arquitetura de redes.
-   Endereçamento IP.
-   VLANs e segmentação.
-   Monitoramento de conectividade.
-   Latência e disponibilidade.
-   Integração de infraestrutura com software.
-   Automação com Python.

## 17. Critérios de conclusão

O InfraManager poderá ser considerado pronto para a primeira
apresentação profissional quando:

-   Os fluxos principais do MVP estiverem funcionais.
-   Frontend, backend e banco estiverem integrados.
-   Usuários e permissões forem respeitados.
-   O monitoramento funcionar em ambiente autorizado de demonstração.
-   Os principais fluxos possuírem testes.
-   A documentação permitir que outra pessoa configure e execute o
    projeto.
-   Os dois desenvolvedores conseguirem explicar a arquitetura e suas
    contribuições.

------------------------------------------------------------------------

## 18. Próximos passos

1.  Confirmar a identidade visual e as tecnologias definitivas.
2.  Criar o repositório compartilhado no GitHub.
3.  Criar o quadro de tarefas do projeto.
4.  Elaborar os requisitos detalhados.
5.  Desenhar o DER e a topologia de rede.
6.  Preparar o ambiente local de desenvolvimento.
7.  Iniciar a implementação do MVP.

**InfraManager --- Gestão Inteligente de Infraestrutura**

Projeto colaborativo de desenvolvimento Full Stack e Redes de
Computadores, criado para aprendizado prático e construção de portfólio
profissional.
