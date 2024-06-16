<h1 align="center">🚨Sprint-4 27/05/2024 a 16/06/2024</h1>

# 🎯Objetivos da Sprint

Desenvolver a funcionalidade de geração de arquivos YAML, permitindo que os usuários exportem configurações e dados estruturados de arquivos especificos de acordo com a etapa, de forma padronizada e legível. Isso visa melhorar a interoperabilidade e a facilidade de integração com outros sistemas, além de facilitar a automação de processos.

Desenvolver a funcionalidade de controle de usuário, permitindo a visualização dos logs de acesso, contendo registros de login e logout. Isso visa melhorar a segurança e o monitoramento do uso do sistema.

Implementar a opção de carregamento de arquivos DePara, facilitando a importação e a atualização das regras de negócio pelos parceiros. Com essa funcionalidade, espera-se agilizar a configuração e a manutenção das correspondências de dados.

# 📺Novas funcionalidades

## Geração de arquivos YAML

* A geração de arquivos YAML tem como principal objetivo facilitar a exportação, configuração e integração de dados e configurações do sistema de maneira estruturada e legível.
- O download dos arquivos YAML ficam disponivels durante a navegação, após clicar em um arquivo da Home, podendo escolher entre as etapas.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/9e8086e5-536c-4021-9caa-833a8f2bd179)

- Landing - Mostra a formatação de cada um dos metadados.

- Bronze - Mostra quais dos Hashs foram agrupados.

- Silver - Mostra e detalha todos DeParas dos seus respectivos metadados.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/262aff3f-3adc-4b83-9487-c2f6b6afc9eb)

## Carregamento de arquivo de configuração DePara

- O objetivo principal do carregamento de arquivos DePara é facilitar a importação e atualização das correspondências de dados (mapping). O termo "DePara" refere-se à correspondência de campos ou valores de um formato (De) para outro formato (Para), permitindo que os dados sejam transformados e utilizados de acordo com as necessidades específicas de cada parceiro.

### Beneficios 

- Flexibilidade: Permite aos usuários ajustar as correspondências de dados conforme necessário, adaptando-se a mudanças nos requisitos de negócios ou nos formatos de dados.

- Eficiência: Automatiza o processo de importação e configuração de correspondências, economizando tempo e reduzindo o esforço manual.

- Consistência: Garante que as regras de mapeamento sejam aplicadas de forma consistente em todo o sistema, reduzindo erros e melhorando a qualidade dos dados.

- Personalização: Permite que cada parceiro defina suas próprias regras de correspondência de dados, atendendo a requisitos específicos sem depender de um modelo fixo.

<hr>

- Clicando no Botão Dourado "Upload Arquivo", abre-se uma tela de configuração e envio de arquivo.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/8c530888-3e97-41ac-8b96-567b2cce05af)

- Na tela de configuração, escolha se o arquivo contém cabeçalho e o delimtador das colunas.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/c7fd7158-c8a3-4f3b-b495-2ebfca81a94b)

- Você sera redirecionado á tela de configuração dos DeParas, caso queira modificar algum metadado, após isso, clique em "Salvar" concluirá o processo. 

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/f75caa62-1c2a-4bda-8d3c-99a4b4851336)

## Log 

- Os logs são registros detalhados das atividades ocorridas dentro de um sistema. Eles são fundamentais para monitoramento, auditoria e análise de problemas. Neste contexto, abordaremos dois tipos de logs: o log de arquivos e o log de usuários.

### Log de Usuários

- O log de arquivos tem como objetivo registrar todas as alterações realizadas em arquivos específicos dentro do sistema. Isso inclui inserções, modificações e deleções, permitindo um rastreamento detalhado do histórico de mudanças. Este tipo de log é crucial para garantir a integridade dos dados e facilitar auditorias e diagnósticos de problemas.

- Na tela principal, o log do arquivo é acessado pela coluna "Histórico".

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/10d11027-d712-4435-833a-b7d491f75672)

- Abre-se o Histórico de Modificações contendo todos os registros detalhados do Arquivo.
- Tipos de Registros:
  - Usuario: Nome do Usuario que executou a ação
  - Estagio: Etapa onde o arquivo se encontrava no momento da ação ser executada
  - Ação: Tipo da ação executada, INSERIR, REPROVAR, APROVAR ou ALTERAR.
  - Observação: Especificação da ação executada
  - Data/Hora: A data e hora que a ação foi executada

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/f9d13d8a-7182-45ba-9416-3c9338cbd880)

### Log de Usuarios

- O log de usuários tem como objetivo monitorar e registrar todas as atividades de login e logout dos usuários no sistema. Este log é essencial para a segurança, permitindo a detecção de acessos não autorizados, auditoria de uso e monitoramento de padrões de acesso.

- Na tela principal, clique em "Controle de Usuário" no canto superior direito, somente o usuário Master tem acesso a esse controle.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/ac83d781-ebfe-4902-92b6-595e044018d9)

- Logo após, clique em "Log de Usuário".

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/33e9e8c4-2aa1-4f60-8321-a69c2d8fa249)

- Na proxima tela, contém uma lista com todos os Usuários cadastrados na aplicação, clique no nome do usuario escolhido.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/f2539d47-68e2-4ed3-8e86-4f26a43fca96)

- Assim entrará no Historico de Acesso do usuario, informando data e hora que foram feito o login de acesso e o logout de saída.

![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/c23219d9-1882-4460-a442-5ee8c02ed24d)

# 📝Conclusão da Sprint

Ao término desta sprint, atingimos todos os objetivos estabelecidos. Implementamos com sucesso a geração de arquivos YAML, permitindo que os usuários exportem configurações e dados de forma estruturada e legível.

Também concluímos a funcionalidade de logs de usuário e de arquivos, registrando todas as atividades de login, logout e mudanças nos arquivos. Isso melhora a segurança e o monitoramento do sistema.

Além disso, desenvolvemos a ferramenta de upload de arquivos de configuração, facilitando a importação de dados e correspondências de maneira eficiente e personalizada.

Essas melhorias tornam o sistema mais robusto, seguro e fácil de usar para nossos parceiros e administradores.

# 🗓️ClickUp [Clique aqui para saber mais](https://sharing.clickup.com/9014018291/l/h/6-901402031926-1/b8e3065e7467035)

# 📉Burndown

[![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/117841950/0ba5a86f-5ce2-4ece-8cfe-c26a889adba4)](https://1drv.ms/x/s!Am8LAnj9F_r0gUyu6ZSGFjramD91?e=Uu36lH)
