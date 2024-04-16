<h1 align="center">🚨Sprint-1 25/03/24 a 14/04/2024</h1>

# 🎯Objetivos da Sprint
O objetivo da primeira Sprint é desenvolver uma funcionalidade abrangente e flexível de gestão de metadados, direcionada aos parceiros da landing zone, que permita carregar arquivos CSV ou XLS, visualizar, editar e excluir as informações, além de garantir o armazenamento organizado dos metadados em uma base central.

# 💡Diagrama de Entidade de Relacionamento (DER)
## Modelo Conceitual
![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/125521054/1950465b-b1b8-4184-a91d-a55f5a1c6f2e)

## Modelo Lógico
![image](https://github.com/iNineBD/DataFlow-3Sem2024/assets/125521054/c37c36f3-8442-41b2-8f5b-3f20878c417e)

# 📺Protótipos de Tela 

* A tela de apresentação da aplicação guarda todos os arquivos carregados e qual o status dos mesmos (status refere-se a etapa do processo que o arquivo esta sendo avaliado), a partir desta tela, podemos carregar novos arquivo, para realizar esta ação, basta clicar no botão "Importar novo arquivo" e arrastar o arquivo para fazer upload.
Ao receber um novo arquivo, a aplicação apresenta a tela  para tratamento das informações nele contidas. Os dados são separados e tratados por colunas, desta forma, o usuário deverá preencher as requisições da aplicação para dar continuidade ao processo. 
Caso não sejam feitos, a aplicação apresenta avisos de erro.
Quando finalizado, o arquivo passa para próxima etapa (Bronze Zone).

https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/0ad39d69-5da8-49c8-93be-5517d2085bd2 

## ❌Erros (Avisos)
* Este erro é apresentado quando o usuário tenta fazer upload de um arquivo vazio.

![Erro - Arquivo Vazio](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/dd69ae89-7655-4ecb-9e0a-dd97f91546a6)

* Este erro é apresentado quando o usuário tenta fazer upload de um arquivo em um formato não permitido

![Erro - Arquivos permitidos](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/3d722c6f-7f60-47f3-ae55-a737e2ae8601)

* Este erro é apresentado quando a aplicação não identifica os "cabeçalhos" do arquivo

![Erro - Header do arquivo nao identificado](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/624098c4-3d34-4120-b46e-dc188f8e03e2)

* Este erro é apresentado quando o usuário não preenche o campo "tipo" do metadado que foi listado como ativo

![Erro - Metadado com tipo nulo](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/a5113008-80c3-4e50-a954-30a26d3dbf6c)

* Este erro é apresentado quando o usuário não preenche o campo "tamanho Máximo" do metadado que foi listado como ativo

![Erro - Metadado do tipo TEXTO com tamanhoMaximo não inteiro](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/7333acfa-cf7f-4214-8e72-372f94f82c93)

# 📝Conclusão da Sprint
Ao término da primeira sprint, conseguimos alcançar todos os objetivos definidos nas user stories. Desenvolvemos com sucesso uma funcionalidade abrangente e flexível de gestão de metadados para os parceiros da landing zone.

Nossa equipe implementou com sucesso funcionalidades que permitem aos parceiros carregar arquivos CSV e XLS, visualizar, editar e excluir as informações conforme necessário. Além disso, garantimos um armazenamento organizado dos metadados em uma base centralizada.

# 🗓️ClickUp [Clique aqui para saber mais](https://sharing.clickup.com/9014018291/l/h/6-901402031898-1/593ce5b9097067b)

# 📉Burndown (Clique aqui para saber mais)

[![Imagem do WhatsApp de 2024-04-13 à(s) 21 52 53_66621fc5](https://github.com/iNineBD/DataFlow-3Sem2024/assets/127275110/db1fab89-6383-48a3-b837-6f3045f71806)](https://1drv.ms/x/s!Am8LAnj9F_r0gUNhCUxro9fZBKJa?e=dhh3cz)
