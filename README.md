# Relatório mensal por cliente: planilha de atendimentos + n8n + IA

Automação que lê a planilha de atendimentos de uma assistência técnica, usa IA para escrever o relatório do mês de **cada cliente** e envia um **e-mail separado para cada um**, com o total, a lista de serviços e os pendentes em destaque. Tudo com um clique.

> ⚠️ **Aviso:** todos os dados deste projeto são 100% fictícios, gerados com IA. Empresas, valores, atendimentos e e-mails (`seu-email+c01@exemplo.com`) não são reais.

---

## O problema

O projeto nasceu de um pedido real que encontrei no GetNinjas:

> *"Preciso achar uma solução para gerar o relatório de cada cliente que tenho. Os dados estão em 1 planilha de Excel. Toda vez que preciso emitir o relatório…"*

É uma dor comum em empresas pequenas: os dados já estão na planilha, mas todo fim de mês alguém precisa filtrar cliente por cliente, somar os valores, escrever o texto e mandar o e-mail, um por um.

Para simular o caso, criei a **VOLTEX Assistência Técnica**, que atende **5 empresas** com contrato de manutenção mensal e registrou **27 atendimentos** em novembro.

## A solução

- A **planilha** calcula sozinha, para cada cliente, a quantidade de atendimentos, o total em R$ e quantos estão pendentes.
- O **n8n** passa por um cliente de cada vez: busca só os atendimentos dele, a **IA** escreve o relatório seguindo um molde fixo e o **Gmail** envia para o e-mail daquele cliente.
- Se o cliente tiver algum serviço **pendente**, o e-mail mostra o valor dentro do total e um bloco de **Atenção** explicando qual serviço está pendente.

## Como funciona

![Fluxo no n8n](prints/fluxo-n8n.png)

1. **Iniciar manualmente:** um clique dispara o fluxo no fechamento do mês.
2. **Ler clientes:** busca a aba `CLIENTES` no Google Sheets, um item por cliente.
3. **Para cada cliente:** o *Loop Over Items* (lote de 1) faz o fluxo tratar um cliente por vez.
4. **Ler atendimentos do cliente:** busca na aba `ATENDIMENTO` só as linhas com o ID daquele cliente.
5. **Juntar atendimentos:** o *Aggregate* junta todas as linhas num pacote só, para a IA ler o mês inteiro do cliente de uma vez.
6. **Escrever relatório (IA):** a IA recebe os números prontos da planilha e a lista de serviços e escreve o texto no molde.
7. **Enviar relatório por e-mail:** o Gmail envia com o assunto `Relatório de Novembro - <Empresa>` e o fluxo volta para o próximo cliente.
8. **Aviso de erro:** se qualquer nó falhar, um segundo workflow manda um e-mail avisando a falha.

## Destaques

- **A conta é da planilha e o texto é da IA:** os números saem de `CONT.SES` e `SOMASES`, e o prompt manda a IA **nunca recalcular**. Isso evita que a IA erre conta ou invente valor.
- **IA e Gmail dentro do loop:** cada texto e cada e-mail ficam presos ao cliente da rodada, então o relatório de um cliente nunca vai para o e-mail de outro.
- **Gabarito como prova:** a aba `GABARITO` guarda os valores esperados de cada cliente (com `PROCX`), e os e-mails recebidos foram conferidos contra ela.
- **Pendentes sem invenção:** se a descrição não explica por que o serviço está pendente, a IA escreve "não informado", em vez de criar um motivo.
- **Fórmulas à prova de crescimento:** os intervalos usam coluna inteira (`$B:$B`), então um atendimento novo entra na conta sem mexer na fórmula.
- **Monitoramento:** workflow de erro ligado ao fluxo principal.

## Prints

**E-mail com pendente:** TeleConecta, 8 atendimentos, R$ 240 pendentes dentro do total
![E-mail C04](prints/email-c04.png)

**E-mail com pendente:** Lan House Ponto Gamer, o cliente com mais atendimentos no mês (10)
![E-mail C01](prints/email-c01.png)

**E-mail sem pendência:** Neurônio Labs, tudo em dia
![E-mail C05](prints/email-c05.png)

**Aba CLIENTES:** o cadastro e os totais do mês, calculados por fórmula
![Aba CLIENTES](prints/planilha-clientes.png)

**Aba ATENDIMENTO:** um atendimento por linha, com data, equipamento, descrição, valor e status
![Aba ATENDIMENTO](prints/planilha-atendimentos.png)

**Aba GABARITO:** os valores esperados, para conferir os e-mails
![Aba GABARITO](prints/planilha-gabarito.png)

**Aba LEIA-ME:** como usar a planilha
![Aba LEIA-ME](prints/planilha-leiame.png)

## O prompt

O prompt foi escrito em partes: papel, números prontos com rótulos, regras e um molde fixo. As expressões `{{ }}` são do n8n e puxam os dados do cliente da rodada atual.

<details>
<summary><b>Ver o prompt completo</b></summary>

```text
Papel - Você é uma empresa de assistência técnica chamada Voltex, sua missão é enviar um resumo para o cliente de contrato abaixo, um breve resumo de fechamento

Abertura - Comece o texto cumprimentando pelo nome da empresa do nosso cliente - {{ $('Para cada cliente').item.json.Empresa }}. Nunca mostre nenhum ID de cada uma das empresas.

Resumo do mês, no topo - Aqui é onde terá o texto de resumo do mês, onde você irá listar a quantidade de pedidos, o total que a empresa precisa pagar e no final o status, se está pendente ou se já está ok. Use exatamente esses números -
Valor mensal do contrato - {{ $('Para cada cliente').item.json['Valor mensal do contrato'] }}
Quantidade de atendimentos - {{ $('Para cada cliente').item.json['Qtd. atendimentos'] }}
Total (R$) - {{ $('Para cada cliente').item.json['Total (R$)'] }}
nunca recalcule nenhum dos dados e não some o valor do contrato com o total, são itens diferentes.
O "Total (R$)" inclui os pendentes junto, mostre algo como - "Total dos atendimentos: R$ X (inclui o serviço pendente de R$ Y)"

Pendentes EM DESTAQUE - Se houver algum status como pendente, aponte-o e diga o por quê está pendente, sinalizar o que gerou esse status, se a descrição não disser o motivo, não invente um. Caso não tenha, diga que está tudo normal, em dia.

Lista de serviços - Aqui você irá fazer uma linha por atendimento, equipamento, a data de cada serviço e no final o que foi feito, presente da descrição.

Fechamento - Uma despedida curta e cordial. Com o nome da empresa ( Voltex ) e a assinatura, que seria o nome da empresa.

Regras - sem asterisco, sem markdown, sem inventar dado

Formato - Olá, [nome da empresa]!

Seu resumo de novembro:
Pedidos: [quantidade]
Total: R$ [valor] (inclui R$ [valor pendente] em status pendente) só escreva o trecho entre parênteses se houver pendente

Atenção: [status pendente e motivo] ou "Nenhuma pendência este mês, tudo em dia."

Lista de serviços:
[data] - [equipamento] - [descrição]

Obrigado pela parceria,
VOLTEX Assistência técnica.

o que está entre colchetes deve ser preenchido com os dados, e o resto do texto deve ser mantido igual

planilha com os dados - {{ JSON.stringify ($json.data) }}
```

</details>

**O que aprendi ajustando o prompt:**

- **Condição perto do molde:** quando a regra do "(inclui R$ … pendente)" ficava longe da linha do molde, a IA escrevia "(inclui R$ 0)" para quem não tinha pendente.
- **Trava contra inventar:** sem o "se a descrição não disser o motivo, não invente um", a IA criava justificativas para os pendentes.
- **E-mail em texto puro:** no Gmail, o tipo `Text` mantém as quebras de linha do molde, que no modo HTML somem.

## Como rodar

1. Baixe `relatorio-clientes.xlsx` e suba no Google Drive como **Planilhas Google**.
2. Na aba `CLIENTES`, troque os e-mails pelo seu. Com o `+` (`seu-email+c01@gmail.com`), todos os relatórios chegam na sua caixa.
3. No n8n, importe `workflows/relatorio-por-cliente.json` e `workflows/erro-automacao.json` (menu **⋯ → Import from file**).
4. Conecte as suas credenciais: **Google Sheets**, **OpenAI** e **Gmail**.
5. Nos nós **Ler clientes** e **Ler atendimentos do cliente**, escolha a sua cópia da planilha.
6. No workflow de erro, troque `seu-email@exemplo.com` pelo seu e-mail.
7. No workflow principal, em **⋯ → Settings → Error Workflow**, escolha o workflow de erro.
8. Clique em **Execute workflow**.

## Tecnologias

- Google Sheets (CONT.SES, SOMASES, PROCX, formatação condicional)
- n8n (Manual Trigger, Google Sheets, Loop Over Items, Aggregate, OpenAI, Gmail, Error Trigger)
- OpenAI
- Gmail

## Uso de IA neste projeto

- Os dados da planilha foram **gerados com IA**.
- O acabamento visual da planilha e a aba LEIA-ME foram aplicados por um **agente de IA (Claude) conectado ao Google Sheets**, e o texto deste README foi redigido com ajuda dele.
- As fórmulas, o gabarito, o fluxo no n8n, o prompt e os testes foram feitos por mim.

## Demonstração 

- Clique para ver em tela cheia, para melhora da qualidade


https://github.com/user-attachments/assets/b51cb39d-324a-4dfb-ae54-f233f9eb799d



---

Feito por **Davi William de Pina**.
