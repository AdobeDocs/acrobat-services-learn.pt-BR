---
title: Usando a API de Serviços do Adobe PDF para Arquivos de PDF de OCR
description: Com o OCR (reconhecimento óptico de caracteres), você pode desbloquear PDF digitalizados para extrair texto e criar arquivos pesquisáveis
feature: PDF Services API
role: Developer
level: Beginner
type: Tutorial
jira: KT-6677
thumbnail: KT-6677.jpg
exl-id: 61a9a2d1-94c3-41c2-8f90-a56a938ef245
TQID: https://experienceleague.adobe.com/5FjC4a9OBqfo7jiA1lHFkN5r1w2PtrG13T1qhpBJjis
product_v2:
  - id: acdc2bde-2937-4877-90d9-031dd66278c9
    internal-label: Acrobat Services
feature_v2:
  - id: b1809bd0-a86b-4991-8083-2e3b517fc3b8
    internal-label: Acrobat Services APIs
subfeature_v2:
  - id: c6f72a9c-54c4-4933-93c9-d7c656ff1f14
    internal-label: PDF Services API
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 0110d2606056220c4236fe2f0e3afbfc112746e7
workflow-type: tm+mt
source-wordcount: 626
ht-degree: 1%

---

# Uso da API de Serviços do Adobe PDF em arquivos de PDF de OCR

![Criar Imagem Herói do PDF](assets/OCR_hero.jpg)

Com o OCR (reconhecimento óptico de caracteres), você pode desbloquear PDF digitalizados para extrair texto e criar arquivos pesquisáveis. Usando nossas eficientes APIs baseadas em nuvem, integre o OCR em qualquer fluxo de trabalho de documento para obter a solução perfeita para arquivar, copiar texto e criar índices de documentos pesquisáveis. Crie arquivos pesquisáveis a partir de repositórios de PDF escaneados para desbloquear informações importantes e economizar tempo com rápida capacidade de pesquisa. Ou aplique o OCR aos seus PDF de digitalizações carregadas para permitir que sejam editados para uso em fluxos de trabalho de integração.

Os desenvolvedores podem começar em apenas alguns minutos com os arquivos de amostra prontos para execução fornecidos para OCR.

Neste tutorial, aborda as noções básicas de como executar sua primeira operação de OCR da API de serviços de PDF usando arquivos de amostra para as linguagens Node.js, Java e .Net.

## Etapa 1: Criar suas credenciais e configurar seu ambiente

Use os tutoriais de introdução abaixo para criar suas credenciais de API, baixar arquivos de amostra e configurar seu ambiente.

[Introdução à API de Serviços PDF e Java](gettingstartedjava.md)

[Introdução à API de Serviços PDF e .Net](gettingstartednet.md)

[Introdução à API de Serviços de PDF e ao Node.js](createpdffromhtml.md)

## Execute o exemplo de OCR fornecido nos arquivos de amostra

Nossa operação de OCR permite localidades em inglês por padrão, mas também fornece suporte para alemão, francês, dinamarquês e [outros idiomas](https://opensource.adobe.com/pdftools-sdk-docs/release/latest/howtos.html#ocr-with-explicit-language). O padrão é a localidade en-us.

Quando você passa opções com a operação de OCR incluindo o local específico, o método também aceita o parâmetro &#39;type&#39;, que tem duas opções:

* SEARCHABLE_IMAGE: modifica a imagem original durante o processo de limpeza (por exemplo, desloca-a) antes de colocar uma camada de texto invisível sobre ela. Esse tipo remove artefatos indesejados e pode resultar em um documento mais legível em alguns cenários.

* SEARCHABLE_IMAGE_EXACT: Garante que o texto seja pesquisável e selecionável. Esta opção mantém a imagem original e coloca uma camada de texto invisível sobre ela. Recomendado para casos que exigem o máximo de fidelidade para a imagem original.

**Java**

1. Abra um prompt de comando.

1. Mude os diretórios para o diretório de código de exemplo.

   Por exemplo, C:\Temp\PDFToolsAPI\adobe-dc-pdf-tools-sdk-java-samples>.

1. Execute o seguinte comando:

   `mvn -f pom.xml exec:java -Dexec.mainClass=com.adobe.platform.operation.samples.ocrpdf.OcrPDF`

Seu PDF será criado no diretório src/main/resources.

**.Net**

1. Abra um prompt de comando.

1. Mude os diretórios para o diretório de código de exemplo.

   Por exemplo, C:\Temp\PDFToolsAPI\adobe-dc-pdf-tools-sdk-NetSamples

1. Altere os diretórios novamente para o diretório OcrPDF.

1. Execute o seguinte comando:

   `dotnet run OcrPDF.csproj`

Seu PDF será criado no mesmo diretório.

**Node.js**

1. Abra um prompt de comando.

1. Mude os diretórios para o diretório de código de exemplo.

   Por exemplo, C:\Temp\PDFToolsAPI\adobe-dc-pdf-tools-sdk-node-samples

1. Execute o seguinte comando:

   `node src/ocr/ocr-pdf.js`

Seu PDF será criado no local designado na saída, que por padrão é o diretório de saída.

## Considerações finais

Com essas etapas simples usando os arquivos de amostra, você deve ter um exemplo de trabalho no qual é possível criar. Além do exemplo de OCR que usamos neste tutorial, há outro exemplo de OCR usando as opções de tipo e localidade aceitas discutidas anteriormente.

A partir daí, você pode simplesmente substituir os arquivos de entrada e saída localizados na amostra para usar seu próprio PDF a fim de finalizar sua prova de conceito para seu próprio caso de uso.

![Prova de Conceito](assets/OCR_poc.png)

## Recursos e próximas etapas

* Para obter ajuda e suporte adicionais, visite o fórum da comunidade de [[!DNL Acrobat Services] APIs](https://community.adobe.com/t5/document-cloud-sdk/bd-p/Document-Cloud-SDK?page=1&sort=latest_replies&filter=all) do Adobe

* Documentação [API de Serviços PDF](https://www.adobe.com/go/pdftoolsapi_doc)

* [Perguntas frequentes](https://community.adobe.com/t5/contentarchivals/contentarchivedpage/message-uid/10726197) sobre a API de Serviços PDF

* [Fale conosco](https://www.adobe.com/go/pdftoolsapi_requestform) em caso de dúvidas sobre licenciamento e preços
