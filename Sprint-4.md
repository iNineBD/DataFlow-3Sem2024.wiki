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


