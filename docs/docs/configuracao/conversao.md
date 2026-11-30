---
sidebar_position: 14
title: "Hub de Conversão"
description: "Acompanhe a origem dos leads, formulários, atividade no site e conversões de anúncios."
---

# Hub de Conversão

O **Hub de Conversão** ajuda a entender de onde vêm os seus leads e como eles
interagem com a sua empresa antes e durante o atendimento.

## O que você pode fazer

- Visualizar os **envios de formulário** e filtrar leads por origem.
- Acompanhar a **atividade do contato no site** (páginas e ações).
- Organizar **listas de rastreamento** para segmentar contatos.
- Registrar **conversões de anúncios** e integrá-las com a Meta.

![Configuração das condições de conversão](./img/conversao-condicoes.png)

## Formulários

Os formulários capturam novos leads e os trazem para dentro da plataforma já
associados a um contato. Com o **mapeamento inteligente de campos**, os dados
enviados pelo formulário são reconhecidos e direcionados automaticamente para
os campos corretos do contato.

### Anexos após o envio

Na edição de um formulário, você pode adicionar até cinco arquivos para que o
visitante os receba na tela de confirmação depois de enviar os dados. Cada
arquivo pode ter até 20 MB. São aceitos PDF, imagens JPG, PNG, WebP e GIF,
documentos Word, planilhas Excel, apresentações PowerPoint e arquivos TXT ou
CSV.

Você pode definir um nome para o link de cada anexo. Confira a prévia do
formulário antes de publicá-lo para verificar a mensagem de confirmação e os
arquivos oferecidos. Se o formulário redirecionar o visitante para outra página
após o envio, a tela de confirmação com os anexos não será exibida.

### Tags por resposta

Na aba **Após o envio** de um formulário, o card **Adicionar tags** aplica
**tags para todos** que enviam o formulário e também **tags por resposta**:

1. Ligue **Adicionar tags**.
2. Em **Tags por resposta**, escolha um campo de múltipla escolha (por exemplo,
   "Interesse").
3. Para cada opção, escolha as tags que quem escolher aquela opção deve receber.
   Use **Adicionar outro campo** para mapear mais campos.

Exemplo: quem responder "Implante" recebe as tags "Implante" e "Quente"; quem
responder "Clareamento" recebe "Estética"; quem responder "Outro" não recebe
tag de resposta. Todos continuam recebendo as tags para todos.

- Campos do tipo caixa de marcar aparecem com uma única linha, **Marcado**: quem
  marcar a caixa recebe as tags escolhidas.
- Só aparecem tags já cadastradas. Para criar uma tag nova, use
  [Tags](./tags.md).
- Se uma opção mapeada for removida do formulário, ela sai do mapeamento ao
  salvar e o painel avisa você.
- Responder de novo com outra opção não remove as tags recebidas antes.
- As tags adicionadas por resposta disparam as automações de "Tag adicionada".

O mesmo painel aparece no passo de ações do mapeamento de
[Facebook Lead Ads](../facebook-lead-ads.md), usando as opções das perguntas de
múltipla escolha do formulário do Facebook.

## Listas de rastreamento

As listas de rastreamento permitem agrupar contatos a partir do comportamento
deles — útil para segmentar campanhas e medir resultados.

## Conversões de anúncios

O Hub de Conversão registra conversões originadas de anúncios e pode
sincronizá-las com a Meta, conectando o investimento em mídia ao resultado
real dentro do CRM.

### Condições avançadas

Nas integrações da Meta e do Google Ads, use **Condições avançadas** para enviar
uma conversão somente quando a negociação atender aos critérios comerciais.

Dentro de cada grupo, as condições são combinadas com **E**: todas precisam ser
verdadeiras. Use **Adicionar grupo OU** quando caminhos diferentes também devem
registrar a conversão. Por exemplo:

- está atualmente em **Proposta enviada** e tem a tag **Cliente premium**; ou
- passou por **Demonstração** e está atualmente em **Fechado ganho**.

Cada grupo pode considerar:

- a etapa atual da negociação;
- qualquer tag, todas as tags ou a ausência das tags selecionadas;
- qualquer etapa ou todas as etapas pelas quais a negociação já passou.

Uma regra sem grupos avançados continua funcionando apenas com os critérios
básicos já configurados. É possível criar até dez grupos por regra.

:::tip
Para acompanhar essas oportunidades no funil, veja a página de [Funil](../funil/funil.md).
:::
