---
sidebar_position: 4
title: "Filas"
description: "As **Filas** organizam como as conversas entram no sistema e são distribuídas entre atendentes."
---

# Filas

As **Filas** organizam como as conversas entram no sistema e são distribuídas entre atendentes.

![alt text](img/image-1.png)

---

## Visão Geral

A aba **Visão Geral** dentro de **Usuários → Filas** apresenta um panorama em tempo real da distribuição de conversas na operação.

Ela permite acompanhar:

- Volume total de conversas
- Quantas estão aguardando atribuição
- Quantas já estão com atendentes
- Carga individual por atendente

### Indicadores Principais

No topo da tela são exibidos três cartões informativos:

#### Total de Conversas
Quantidade total de conversas ativas no momento.

Inclui:
- Conversas na fila
- Conversas atribuídas

#### Na Fila

Mostra quantas conversas estão:

- Aguardando atribuição
- Ainda não assumidas por atendentes

Essas conversas dependem do modo de distribuição configurado.

#### Atribuídas

Quantidade de conversas que já estão:

- Vinculadas a atendentes
- Em atendimento ativo

### Redistribuir Fila

Botão localizado no topo direito.

Permite redistribuir manualmente as conversas da fila com base nas regras configuradas.

Útil para:

- Rebalanceamento de carga
- Mudança de turno
- Correções operacionais
- Redistribuição em massa

O número ao lado do botão indica quantas conversas estão esperando um atendente.

O botão considera só as conversas que realmente esperam um humano (não as que a IA
está atendendo, nem grupos), com mensagem do cliente dentro da janela configurada
(24 horas por padrão), até 200 conversas por clique. Conversas mais antigas podem
ser assumidas manualmente.

### Carga por Atendente

A seção **Carga por Atendente** exibe como as conversas estão distribuídas entre os membros da equipe.

Para cada atendente são exibidos:

- Nome
- Email
- Status (Online / Offline)
- Quantidade de conversas atribuídas
- Disponibilidade

### Status do Atendente

O sistema indica:

- **Online** → disponível para novas conversas
- **Offline** → não está ativo no momento

### Conversas Ativas

Mostra o número de atendimentos simultâneos que o usuário está gerenciando.

Esse número deve respeitar os limites configurados na função (caso existam).

## Configurações de Distribuição

![alt text](img/image.png)

Possíveis modos de distribuição:

- Manual — atendentes pegam da fila
- Automático (quando habilitado)

### Algoritmo de Distribuição

Exemplo:

- Rodízio (distribuição equilibrada entre atendentes)

### Máximo de Conversas por Atendente

Define limite simultâneo de conversas por usuário. O limite vale para novas
atribuições: quem já está acima dele continua com as conversas que tem e só recebe
novas quando ficar abaixo do limite.

Recomendado: 10 a 20.

### Considerar Status Online

Distribui apenas para usuários online.

Quando todos os atendentes estão com a mesma quantidade de conversas, o **Rodízio**
alterna entre eles, começando por quem está há mais tempo sem receber uma conversa
automática.

## Distribuição automática

A distribuição automática vem **desligada**. Enquanto ela estiver desligada, nada
muda no seu atendimento. Para usar, ative **Distribuir conversas automaticamente**
com o modo de distribuição em **Automático** ou **Híbrido**. Todos os números abaixo
são sugestões que você ajusta.

Conversas que já estavam na fila antes de você ativar não são distribuídas. O recurso
só entrega conversas que chegarem depois da ativação e que tenham mensagem do cliente
dentro do período configurado.

### Quando entregar

- **Quando a IA passar para um atendente:** a conversa vai direto para um atendente
  disponível (online, abaixo do limite e com acesso ao canal e ao contato).
- **Quando chegar uma conversa nova sem IA:** conversas que a IA não vai atender
  também podem ser entregues automaticamente.
- **Só conversas com mensagem do cliente nas últimas N horas** (sugestão: 24).

Se ninguém estiver disponível, a conversa espera na fila e é entregue assim que um
atendente ficar livre, na ordem de chegada.

### Passar para outro atendente se ninguém responder

- **Tempo para responder** (sugestão: 10 minutos): se o atendente não enviar uma
  mensagem ao cliente nesse tempo, a conversa passa para outro atendente.
- **Máximo de trocas automáticas** (sugestão: 3): depois desse número de trocas, a
  conversa volta para a fila com o aviso **"Sem atendente — precisa de atenção"** e os
  supervisores da equipe são avisados.
- **Horário de atendimento:** o prazo pode contar só dentro dos dias e horários que
  você definir.

Na lista de conversas, o atendente vê o tempo restante ("Responda em 07:32").
Assumir, transferir ou devolver a conversa manualmente para o prazo.

### Carteira de consultores

Com a carteira ativada, o cliente atendido por um consultor volta para ele nas
próximas vezes.

- **Quem vira consultor:** quem respondeu primeiro ao cliente ou quem encerrou o
  atendimento.
- **Quando o cliente voltar:** a IA atende primeiro e entrega ao consultor, ou a
  conversa vai direto para o consultor.
- **Validade da carteira** (sugestão: 90 dias): sem atendimento do consultor nesse
  período, o cliente pode passar para outro consultor. Deixe vazio para nunca expirar.

Se o consultor estiver offline, no limite ou não responder a tempo, outro atendente
cobre o atendimento e o cliente continua na carteira do consultor. O consultor
aparece no painel do contato, no campo **Consultor**, e pode ser trocado por quem tem
permissão para transferir conversas.

### API pública

Tudo isso também está disponível na API pública: as configurações em
`/v1/distribution-settings`, o consultor do contato em `/v1/contacts` e o prazo e as
trocas de cada conversa em `/v1/conversations`.
