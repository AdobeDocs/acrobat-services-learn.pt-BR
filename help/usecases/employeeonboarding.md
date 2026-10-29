---
title: Modernização da integração do funcionário
description: Saiba como modernizar a integração de funcionários com [!DNL Adobe Acrobat Services] APIs
feature: Use Cases
role: Developer
level: Intermediate
type: Tutorial
jira: KT-10203
thumbnail: KT-10203.jpg
exl-id: 0186b3ee-4915-4edd-8c05-1cbf65648239
TQID: https://experienceleague.adobe.com/cyfUGCD0CzmV6M4TiC9ZpYBrOpqHGgmwK8ByVYqSDbE
product_v2:
  - id: acdc2bde-2937-4877-90d9-031dd66278c9
    internal-label: Acrobat Services
feature_v2:
  - id: b1809bd0-a86b-4991-8083-2e3b517fc3b8
    internal-label: Acrobat Services APIs
  - id: c4d07275-6387-4756-8bf7-681e581ffd27
    internal-label: Use cases
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 0110d2606056220c4236fe2f0e3afbfc112746e7
workflow-type: tm+mt
source-wordcount: 1564
ht-degree: 1%

---

# Modernização da integração do funcionário

![Banner do herói do caso de uso](assets/usecaseemployeeonboardinghero.jpg)

Em uma grande organização, a integração de funcionários pode ser um processo grande e lento. Normalmente, há uma mistura de documentação personalizada com material de chapa que deve ser apresentado e assinado por um novo funcionário. Essa mistura de material personalizado e chapa requer várias etapas, dispensando um tempo valioso das pessoas envolvidas no processo. O [!DNL Adobe Acrobat Services] e o Acrobat Sign podem modernizar e automatizar essa abordagem, liberando o pessoal de RH para tarefas mais importantes. Vejamos como isso é alcançado.

## O que são [!DNL Adobe Acrobat Services]?

[[!DNL Adobe Acrobat Services]](https://developer.adobe.com/document-services/homepage) são um conjunto de APIs relacionadas ao trabalho com documentos (e não apenas PDF). De modo geral, esse pacote de serviços se enquadra em três categorias principais:

* Primeiro, o conjunto de ferramentas dos [Serviços de PDF](https://developer.adobe.com/document-services/apis/pdf-services/). Esses são métodos “úteis” para trabalhar com PDF e outros documentos. Os serviços incluem itens como conversão de e para PDF, execução de OCR e otimização, mesclagem e divisão de PDF e assim por diante. É a caixa de ferramentas dos recursos de processamento de documentos.
* A [API de Extração de PDF](https://developer.adobe.com/document-services/apis/pdf-extract/) usa técnicas avançadas de IA/ML para analisar um PDF e retornar uma quantidade incrível de detalhes sobre o conteúdo. Isso inclui o texto, o estilo e as informações de posição, e também pode retornar dados tabulares no formato CSV/XLS, bem como recuperar imagens.
* Por fim, a [API de Geração de Documento](https://developer.adobe.com/document-services/apis/doc-generation/) permite que os desenvolvedores usem o Microsoft Word como um “modelo”, misturem-se com seus dados (de qualquer origem) e gerem documentos personalizados dinâmicos (PDF e Word).

Os desenvolvedores podem [se inscrever](https://documentcloud.adobe.com/dc-integration-creation-app-cdn/main.html) e experimentar todos esses serviços com uma avaliação gratuita. A plataforma [!DNL Acrobat Services] usa uma API baseada em REST, mas também oferece suporte a SDKs para Node, Java, .NET e Python (somente Extract no momento).

Embora não seja uma API, os desenvolvedores também podem usar a [API Incorporada de PDF](https://developer.adobe.com/document-services/apis/pdf-embed/) gratuita, que fornece uma experiência de visualização consistente e flexível de documentos com suas páginas Web.

## O que é o Acrobat Sign?

O [Acrobat Sign](https://www.adobe.com/br/acrobat/business/sign.html) é o líder mundial em serviços de assinatura eletrônica. É possível enviar documentos para assinatura usando vários fluxos de trabalho diferentes, incluindo várias assinaturas. O Acrobat Sign também é compatível com fluxos de trabalho que exigem assinaturas e informações adicionais. Todos esses recursos são compatíveis com um painel de controle eficiente com um sistema de criação flexível.

Assim como o [!DNL Acrobat Services], o Acrobat Sign tem uma [avaliação gratuita](https://www.adobe.com/br/acrobat/business/sign.html#sign_free_trial) que permite aos desenvolvedores testar o processo de assinatura por meio do painel e com uma API baseada em REST fácil de usar.

## Um cenário de integração

Vamos considerar um cenário real que demonstra como os serviços Adobe podem ajudar. Quando um novo funcionário se junta a uma empresa, ele precisa de informações personalizadas sob medida para sua função. Além disso, eles também precisam de material para toda a empresa. Por fim, eles devem demonstrar a aceitação das políticas corporativas assinando os documentos. Vamos dividir isso em etapas concretas:

* Primeiro, é necessária uma carta de apresentação personalizada que dê boas-vindas ao novo funcionário por nome. A carta deve conter informações sobre o nome, a função, o salário e o local do funcionário.
* A carta personalizada deve ser combinada com um PDF que contenha informações básicas de toda a empresa (pense em várias políticas de RH, benefícios etc.)
* Deve ser incluído um documento final que solicite a assinatura e a data do funcionário.
* Todos os itens acima devem ser apresentados como um documento enviado ao funcionário para assinatura.

Vamos entrar em detalhes sobre como fazer isso.

## Geração de documentos dinâmicos

A API de [geração de documento](https://developer.adobe.com/document-services/apis/doc-generation/) permite que os desenvolvedores criem documentos dinâmicos usando o Microsoft Word e uma linguagem de modelo simples, como base para gerar PDF e documentos do Word. Aqui está um exemplo de como isso funciona.

Vamos começar com um documento do Word que tem valores codificados. O documento pode ter o estilo que desejar, incluir gráficos, tabelas etc. Aqui está o documento inicial.

![Captura de tela do documento inicial](assets/onboarding_1.png)

A geração de documento funciona adicionando “tokens” a um documento do Word que é substituído pelos seus dados. Embora esses tokens possam ser inseridos manualmente, há um [suplemento do Microsoft Word](https://developer.adobe.com/document-services/docs/overview/document-generation-api/wordaddin/) que facilita essa tarefa. Abri-lo fornece uma ferramenta para autores definirem tags, ou conjuntos de dados, que podem ser usados no documento.

![Captura de tela do Document Tagger](assets/onboarding_2.png)

Você pode fazer upload das informações JSON de um arquivo local, copiar em texto JSON ou selecionar para continuar com os dados iniciais. Isso permite que você defina as tags de maneira ad hoc com base em suas necessidades específicas. Neste exemplo, apenas uma tag para nome, função, salário e local é necessária. Isso é feito usando o botão **Criar Marca**:

![Captura de tela da definição de uma marca](assets/onboarding_3.png)

Após definir a primeira tag, você poderá continuar a definir quantas forem necessárias:

![Captura de tela de marcas definidas](assets/onboarding_4.png)

Com as marcas definidas, você seleciona o texto no documento e o substitui pelas marcas quando apropriado. Neste exemplo, as tags são adicionadas para nome, função e salário.

![Captura de tela de marcas](assets/onboarding_5.png)

A geração de documentos não é compatível apenas com tags simples, mas também com expressões lógicas. O segundo parágrafo do documento tem texto que se aplica somente a pessoas na Louisiana. Você pode adicionar uma expressão condicional acessando a guia Avançado do Marcador de documento e definindo uma condição. Aqui está como você define uma condição de igualdade simples, mas observe que comparações numéricas e outros tipos de comparação também são suportados.

![Captura de tela de Condição](assets/onboarding_6.png)

Isso pode ser inserido e disposto ao redor do parágrafo:

![Captura de tela da condição no documento](assets/onboarding_7.png)

Para testar como isso funciona, selecione **Gerar documento**. Na primeira vez que você fizer isso, precisará fazer logon com uma Adobe ID. Após o logon, é apresentado o JSON padrão, que pode ser editado manualmente.

![Captura de Tela de Dados](assets/onboarding_8.png)

É gerado um PDF que pode ser visualizado ou baixado.

![Captura de Tela do PDF Gerado](assets/onboarding_9.png)

Embora o Document Tagger permita que você crie e teste rapidamente, uma vez concluído e em produção, você pode usar um dos SDKs para automatizar esse processo. Embora o código real seja diferente com base em necessidades específicas, aqui está um exemplo de como esse código é exibido no Node.js:

```js
 const PDFServicesSdk = require('@adobe/pdfservices-node-sdk');

const credentials =  PDFServicesSdk.Credentials
    .serviceAccountCredentialsBuilder()
    .fromFile("pdfservices-api-credentials.json")
    .build();

// Data would be dynamic...
let data = {
    "name":"Raymond Camden",
    "role":"Lead Developer",
    "salary":9000,
    "location":"Louisiana"
}

// Create an ExecutionContext using credentials.
const executionContext = PDFServicesSdk.ExecutionContext.create(credentials);

// Create a new DocumentMerge options instance.
const documentMerge = PDFServicesSdk.DocumentMerge,
    documentMergeOptions = documentMerge.options,
    options = new documentMergeOptions.DocumentMergeOptions(jsonDataForMerge, documentMergeOptions.OutputFormat.PDF);

// Create a new operation instance using the options instance.
const documentMergeOperation = documentMerge.Operation.createNew(options);

// Set operation input document template from a source file.
const input = PDFServicesSdk.FileRef.createFromLocalFile('documentMergeTemplate.docx');
documentMergeOperation.setInput(input);

// Execute the operation and Save the result to the specified location.
documentMergeOperation.execute(executionContext)
    .then(result => result.saveAsFile('documentOutput.pdf'))
    .catch(err => {
        if(err instanceof PDFServicesSdk.Error.ServiceApiError
            || err instanceof PDFServicesSdk.Error.ServiceUsageError) {
            console.log('Exception encountered while executing operation', err);
        } else {
            console.log('Exception encountered while executing operation', err);
        }
    });
```

Resumindo, o código configura credenciais, cria um objeto de operação e define a entrada e as opções e, em seguida, chama a operação. Finalmente, ele salva o resultado como um PDF. (Os resultados também podem ser exportados como Word.)

A geração de documentos oferece suporte a casos de uso muito mais complexos, incluindo a capacidade de ter tabelas e imagens totalmente dinâmicas. Consulte a [documentação](https://developer.adobe.com/document-services/docs/overview/document-generation-api/) para obter mais detalhes.

## Executando operações de PDF

A [API de Serviços PDF](https://developer.adobe.com/document-services/apis/pdf-services/) fornece um grande conjunto de operações “utilitárias” para trabalhar com PDF. Essas operações incluem:

* Criar PDF a partir de documentos do Office
* Exportando PDF para documentos do Office
* Combinação e divisão de PDF
* Aplicar OCR a PDF
* Definir, remover e modificar a proteção para PDF
* Excluir, inserir, reordenar e girar páginas
* Otimização de PDF por meio de compactação ou linearização
* Obtendo propriedades do PDF

Para esse cenário, o resultado da chamada de geração de documento deve ser mesclado com um PDF padrão. Essa operação é bastante simples com os SDKs. Veja um exemplo de em Node.js:

```js
const PDFServicesSdk = require('@adobe/pdfservices-node-sdk');
 
// Initial setup, create credentials instance.
const credentials = PDFServicesSdk.Credentials
    .serviceAccountCredentialsBuilder()
    .fromFile("pdfservices-api-credentials.json")
    .build();
 
// Create an ExecutionContext using credentials and create a new operation instance.
const executionContext = PDFServicesSdk.ExecutionContext.create(credentials),
    combineFilesOperation = PDFServicesSdk.CombineFiles.Operation.createNew();
 
// Set operation input from a source file.
const combineSource1 = PDFServicesSdk.FileRef.createFromLocalFile('documentOutput.pdf'),
      combineSource2 = PDFServicesSdk.FileRef.createFromLocalFile('standardCorporate.pdf');

combineFilesOperation.addInput(combineSource1);
combineFilesOperation.addInput(combineSource2);
 
// Execute the operation and Save the result to the specified location.
combineFilesOperation.execute(executionContext)
    .then(result => result.saveAsFile('combineFilesOutput.pdf'))
    .catch(err => {
        if (err instanceof PDFServicesSdk.Error.ServiceApiError
            || err instanceof PDFServicesSdk.Error.ServiceUsageError) {
            console.log('Exception encountered while executing operation', err);
        } else {
            console.log('Exception encountered while executing operation', err);
        }
    });
```

Esse código pega os dois PDF, os mescla e salva o resultado em um novo PDF. Simples e fácil! Consulte os [documentos](https://developer.adobe.com/document-services/docs/overview/pdf-services-api/) para obter exemplos do que pode ser feito.

## O processo de assinatura

Na parada final do processo de integração, o funcionário deve assinar um contrato declarando que leu e concorda com todas as políticas definidas no. O [Acrobat Sign](https://www.adobe.com/br/acrobat/business/sign.html) oferece suporte a vários fluxos de trabalho e integrações diferentes, incluindo um fluxo de trabalho automatizado por meio de uma [API](https://opensource.adobe.com/acrobat-sign/developer_guide/index.html). Em termos gerais, a parte final do cenário pode ser concluída da seguinte forma:

Primeiro, crie o documento que inclui o formulário que precisa ser assinado. Há várias maneiras de fazer isso, incluindo um visual criado no painel de usuários do Adobe Sign. Outra opção é usar o complemento Document Generation Word para inserir as tags para você. Este exemplo solicita uma assinatura e uma data.

![Captura de tela de um documento com marcas de assinatura](assets/onboarding_10.png)

Esse documento pode ser salvo como um PDF e, usando o mesmo método descrito acima, unido com todos os documentos. Esse processo cria um pacote coeso que contém uma saudação personalizada, documentação corporativa padrão e um ajuste de página final para assinatura.

O modelo pode ser carregado no painel do Acrobat Sign e, em seguida, usado para novos contratos. Usando a API REST, esse documento pode ser enviado ao funcionário potencial para solicitar sua assinatura.

![Captura de tela do documento assinado](assets/onboarding_11.png)

## Experimente

Tudo o que está descrito neste artigo pode ser testado agora. A [avaliação gratuita](https://documentcloud.adobe.com/dc-integration-creation-app-cdn/main.html) da API [!DNL Adobe Acrobat Services] atualmente fornece 1.000 solicitações gratuitas por um período de seis meses. A [avaliação gratuita](https://www.adobe.com/br/acrobat/business/sign.html#sign_free_trial) da Acrobat Sign permite enviar contratos com marca-d&#39;água para fins de teste.

Dúvidas? O [fórum de suporte](https://community.adobe.com/t5/acrobat-services-api/ct-p/ct-Document-Cloud-SDK) é monitorado diariamente por desenvolvedores de Adobe e pessoal de suporte. Finalmente, para se inspirar mais, certifique-se de pegar o próximo episódio de [Clipes de Papel](https://www.youtube.com/playlist?list=PLcVEYUqU7VRe4sT-Bf8flvRz1XXUyGmtF). Há reuniões ao vivo regulares com notícias, demonstrações e palestras com os clientes.
