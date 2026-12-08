Relatório mensal por cliente com n8n + IA

O fluxo lê uma planilha de atendimentos, monta o relatório do mês de cada cliente com IA e envia um e-mail separado para cada um. Tudo automático, com um clique.

Todos os dados são fictícios: empresas, valores, atendimentos e e-mails (seu-email+c01@exemplo.com).

Fluxo no n8n

O problema

O projeto nasceu de um pedido real que vi no GetNinjas:

"Preciso achar uma solução para gerar o relatório de cada cliente que tenho. Os dados estão em 1 planilha de Excel. Toda vez que preciso emitir o relatório…"

É uma dor comum em empresas pequenas: os dados já estão na planilha, mas alguém precisa abrir, filtrar cliente por cliente, somar, escrever o texto e mandar o e-mail. Para simular o caso, criei a VOLTEX Assistência Técnica, que atende 5 empresas com contrato de manutenção mensal e registrou 27 atendimentos em novembro.

O que o fluxo faz
Iniciar manualmente: um clique dispara o fluxo.
Ler clientes: lê a aba CLIENTES do Google Sheets.
Para cada cliente (Loop Over Items, um por vez): cada volta do loop cuida de um cliente.
Ler atendimentos do cliente: busca na aba ATENDIMENTO só as linhas daquele cliente.
Juntar atendimentos: o Aggregate transforma as várias linhas em um único item.
Escrever relatório (IA): um modelo da OpenAI escreve o texto seguindo um molde fixo.
Enviar relatório por e-mail: o Gmail manda o e-mail para o endereço do cliente e o fluxo volta para o próximo.

A IA e o Gmail ficam dentro do loop de propósito. Assim, cada texto e cada e-mail ficam ligados ao cliente daquela volta, e não tem como o relatório de um ir para o e-mail de outro.

A regra principal: a conta fica na planilha, a IA só escreve

Modelos de linguagem erram conta. Por isso nenhum número é calculado pela IA:

a aba CLIENTES calcula a quantidade de atendimentos, o total em R$ e os pendentes com CONT.SES e SOMASES;
o prompt recebe esses números prontos, com rótulos, e a ordem "nunca recalcule";
a IA só transforma os números em texto, seguindo um molde.
Prova: a aba GABARITO

Antes de confiar na automação, montei a aba GABARITO com os valores esperados para cada cliente (usando PROCX) e conferi os e-mails recebidos contra ela.

Gabarito

Resultado: os e-mails

Três casos diferentes:

Cliente	Situação	Print
C01, Lan House Ponto Gamer	10 atendimentos, com 1 pendente	email-c01
C04, TeleConecta	8 atendimentos, com 1 pendente	email-c04
C05, Neurônio Labs	2 atendimentos, sem pendência	email-c05

E-mail do cliente C01

A planilha
Aba	O que tem
LEIA-ME	Explicação da planilha e de como usar
CLIENTES	Cadastro, contrato e os totais do mês (calculados por fórmula)
ATENDIMENTO	Um atendimento por linha: data, equipamento, descrição, valor e status
GABARITO	Valores esperados, para conferir os e-mails

Aba CLIENTES Aba ATENDIMENTO

O prompt

Escrevi o prompt em partes: papel, números prontos, regras e um molde fixo. As expressões {{ }} são do n8n e puxam os dados do cliente da volta atual.

text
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

O que aprendi ajustando:

Condição perto da linha do molde. Quando a regra do "(inclui R$ … pendente)" estava longe do molde, a IA escrevia "(inclui R$ 0,00)" para quem não tinha pendente.
Trava contra inventar. Sem o "se a descrição não disser o motivo, não invente um", a IA criava justificativas para os pendentes.
E-mail em texto puro. No Gmail, o tipo Text mantém as quebras de linha do molde, que no modo HTML somem.
Aviso de erro

O fluxo tem um Error Workflow ligado nas configurações (workflows/erro-automacao.json). Se qualquer nó falhar, chega um e-mail avisando qual fluxo e qual nó quebrou. Assim a falha não passa despercebida no fim do mês.

Como rodar
Suba o arquivo relatorio-clientes.xlsx no Google Drive e abra como Google Sheets.
Troque os e-mails da aba CLIENTES pelo seu. Com o + (seu-email+c01@gmail.com), todos os relatórios chegam na sua caixa.
No n8n, importe os dois arquivos da pasta workflows/ (Import from File).
Crie as credenciais de Google Sheets, OpenAI e Gmail e selecione-as nos nós.
Nos nós do Google Sheets, aponte para a sua planilha.
No fluxo principal, abra Settings → Error Workflow e escolha o fluxo de erro.
Clique em Execute workflow.
Ferramentas
n8n (cloud): Loop Over Items, Aggregate, Google Sheets, OpenAI, Gmail, Error Workflow
Google Sheets: CONT.SES, SOMASES, PROCX
OpenAI (GPT): só para escrever o texto
Uso de IA neste projeto
Feito por mim: o fluxo no n8n, as fórmulas, o gabarito, o prompt e os testes até os e-mails baterem com o gabarito.
Com apoio do Claude (IA): explicações de conceitos (loop, Aggregate, expressões), revisão do meu trabalho, a formatação visual da planilha, a aba LEIA-ME e o rascunho deste README, que revisei.
