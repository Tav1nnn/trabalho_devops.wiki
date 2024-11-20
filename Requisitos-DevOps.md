# Trabalho de Disciplina - DevOps: Estrutura para Realização

## Título do Trabalho: Criação de Ambiente Monitorado com Pipeline CI/CD

Objetivo: Implementar e configurar um ambiente completo de aplicação web com monitoramento e pipeline de CI/CD. Utilizar ferramentas como Jenkins, Prometheus e Grafana, configurando um fluxo automatizado desde o desenvolvimento até a visualização de métricas.

**Data de Entrega: 02 de dezembro**

Etapas do Trabalho

1. Configuração do Repositório Git
   - Crie um repositório chamado “Trabalho_DevOps_[RA]”.
   - Suba todos os arquivos de configuração utilizados no projeto (Dockerfiles, docker-compose.yml, arquivos do Prometheus e Grafana, Jenkinsfile).
   - Faça commits frequentes e mostre o progresso. Cada passo do trabalho deve ser documentado no repositório.

2. Implementação da Aplicação Web
   - Utilize a aplicação web desenvolvida em Flask, contendo um banco de dados MariaDB.
   - Adicione uma funcionalidade de cadastro de aluno. Esta funcionalidade deve ser simples e conter campos básicos como nome e RA.
   - Crie um arquivo de teste unitário para cadastrar um aluno e verificar se os dados foram armazenados corretamente no banco de dados.

3. Configuração da Pipeline no Jenkins
   - Configure o Jenkinsfile no repositório Git para automatizar o processo.
   - Estruture a pipeline em etapas:
     - Baixar código do Git: Jenkins deve clonar o repositório para iniciar o processo.
     - Rodar Testes: Jenkins deve rodar o teste criado para a aplicação web.
     - Build e Deploy: Jenkins deve realizar o build da aplicação, criar as imagens Docker, subir o ambiente completo e garantir que o monitoramento esteja funcionando.

4. Configuração do Monitoramento com Prometheus e Grafana
   - Prometheus: Configure o Prometheus para coletar métricas da aplicação web e do banco de dados MariaDB. 
   - Grafana: Crie uma dashboard no Grafana para visualizar as métricas da aplicação, incluindo o número de acessos à aplicação web e consultas ao banco de dados.
   - Inclua os arquivos de configuração do Grafana (datasources e dashboards) no repositório Git, garantindo que as dashboards sejam configuradas via arquivos de configuração.

5. Entrega Final
   - Certifique-se de que o ambiente está funcionando completamente: aplicação web, banco de dados, Prometheus, Grafana e Jenkins, com o monitoramento funcional, incluindo as dashboards ao subir o ambiente.
   - Enviar o link do repositório através do AVA para avaliação.

### Critérios de Avaliação

- Avaliação pelo Professor: O professor irá subir o ambiente e avaliá-lo, então garanta que tudo esteja configurado para rodar conforme solicitado.
- Trabalho em Grupo: No caso de trabalho em grupo, os commits de todos os membros devem ser comprovados no repositório, caso contrário, o mesmo não receberá nota completa.

- Commit Frequente: Demonstrar progresso contínuo no repositório. Commits devem ser feitos de forma consistente, mostrando a evolução do projeto desde a configuração inicial até a finalização. Serão avaliadas a frequência e a qualidade das mensagens dos commits.

- Pipeline Completa: Pipeline deve contemplar download do código, teste, build e deploy. Serão avaliadas a automação das etapas, a execução correta dos testes e o uso do Jenkins para garantir a integração contínua sem erros.

- Funcionalidade do Ambiente: Todos os componentes devem estar funcionando corretamente (Flask, MariaDB, Prometheus, Grafana). Serão avaliados o funcionamento da aplicação web, a conexão com o banco de dados, e a integridade do ambiente ao ser provisionado.

- Dashboard no Grafana: Visualização clara e configurada das métricas da aplicação. A dashboard deve apresentar as métricas de número de acessos, consultas ao banco de dados e outras métricas relevantes. A configuração das dashboards deve ser realizada via arquivos de configuração, e será avaliada a clareza e organização das visualizações.

- Monitoramento Funcional: O monitoramento deve estar totalmente funcional, exibindo dados de acesso e métricas em tempo real. Será avaliado se o Prometheus está coletando corretamente as métricas e se o Grafana está exibindo essas informações de forma clara e acessível.

- Teste Unitário do Cadastro de Aluno: Deve haver um teste unitário para a funcionalidade de cadastro de aluno, verificando se os dados foram armazenados corretamente no banco de dados. Será avaliada a cobertura do teste, a clareza do código e se o teste está integrado na pipeline do Jenkins.

- Documentação no Repositório: O repositório deve conter um README detalhado, explicando como configurar e rodar o ambiente, incluindo dependências e instruções de uso. Será avaliada a clareza das instruções e a facilidade de compreensão para quem for utilizar o projeto.
- Pipeline Completa: Pipeline deve contemplar download do código, teste, build e deploy.
- Funcionalidade do Ambiente: Todos os componentes devem estar funcionando corretamente (Flask, MariaDB, Prometheus, Grafana).
- Dashboard no Grafana: Visualização clara e configurada das métricas da aplicação.

Não serão aceitos trabalhos onde o progresso não for comprovado via commits frequentes no repositório GIT.