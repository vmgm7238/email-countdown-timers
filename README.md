# Contagem regressiva email marketing: como colocar no e-mail passo a passo, funciona no Outlook e no Apple Mail? (tipos de timer e todos os planos do Sendtric)

Uma contagem regressiva em email marketing é uma imagem GIF gerada em tempo real por um servidor, e você adiciona ao e-mail colando um pequeno código HTML num bloco de código da sua plataforma. O assinante não só lê que a oferta acaba em breve: vê o relógio correndo. Neste guia, você vai ver como o timer funciona por dentro, onde colar o código em cada plataforma, o que acontece no Outlook antigo e no Apple Mail (aí há pegadinhas), os quatro tipos de timer e a tabela completa de planos do Sendtric, o gerador que a avaliação do EmailToolTester de agosto de 2026 elegeu como escolha principal entre os timers testados.

> **Resumo rápido:** para uma promoção com data e hora marcadas, o plano **Free do Sendtric** já resolve: timer clássico, **10.000 visualizações por mês** e sem marca d'água dentro desse limite. Se você precisa de timer evergreen para automações, isso só aparece a partir do plano Micro; mensagem de "oferta encerrada" a partir do Standard. 👉 [ver os planos e preços atuais do Sendtric](https://sendtric.com/pricing?via=794S6q)

## Como um timer de contagem regressiva funciona dentro do e-mail

Clientes de e-mail não executam JavaScript, então o cronômetro precisa ser uma imagem. O gerador entrega um trecho de HTML com uma tag `<img>` apontando para uma URL dinâmica. Quando alguém abre o e-mail, o cliente pede a imagem ao servidor do gerador, o servidor calcula o tempo restante naquele instante e devolve um GIF novo com a contagem correta. Por isso o timer funciona em praticamente qualquer cliente que exiba imagens e não depende de um ESP específico.

Uma "visualização" é contada toda vez que a imagem do timer é carregada, normalmente uma por abertura de e-mail. Essa é a unidade que os planos cobram, então é ela que você precisa estimar antes de escolher.

## Passo a passo: do gerador até o teste de envio

1. **Abra o gerador e crie o timer.** No Sendtric, o tipo padrão é a contagem até uma data e hora, que é o que a maioria das campanhas usa.
2. **Defina data, horário e fuso horário.** Escolha o momento exato do fim da oferta e o fuso (por exemplo, horário de Brasília). O timer conta até esse instante para todos, independentemente de onde estejam.
3. **Escolha idioma e design.** Cores de fundo, dos rótulos e dos dígitos, fonte e links.
4. **Copie o código.** Você recebe um snippet HTML curto com a imagem do timer.
5. **Cole no seu e-mail.** Cada plataforma tem um lugar próprio para isso (lista abaixo).
6. **Envie um teste** e confira no computador e no celular antes de disparar.

Onde colar o código, por plataforma:

- **Klaviyo:** um bloco de HTML em campanhas ou fluxos. A Klaviyo não tem timer nativo, então o caminho oficial dela é criar o timer numa ferramenta de terceiros e colar o embed num bloco de HTML, apagando o código que já estiver lá.
- **Mailchimp:** bloco de Código no editor.
- **HubSpot:** módulo de HTML personalizado.
- **Brevo:** bloco HTML no editor de arrastar e soltar.
- **ActiveCampaign:** bloco de HTML personalizado.
- **RD Station e outras:** qualquer bloco de HTML ou de código. Se o editor só aceitar imagens, confira se ele não baixa e hospeda a imagem por conta própria (explico por que isso quebra o timer mais abaixo).

## Os quatro tipos de timer (e qual usar em cada caso)

Os termos variam de ferramenta para ferramenta, mas na prática existem quatro tipos:

**Clássico (prazo fixo).** Todos os assinantes contam até a mesma data. É o formato de uma Black Friday, um lançamento ou uma liquidação: "a oferta termina sexta, 27 de novembro, às 23:59, horário de Brasília". No Sendtric, é o único tipo do plano Free.

**Evergreen (por assinante).** Cada pessoa tem o próprio prazo, que começa na primeira vez que ela abre o e-mail. O código inclui `?id={subscriber_id}`, que você substitui pela tag de personalização da sua plataforma (ID ou e-mail do contato). Se esquecer de fazer essa substituição, o timer reinicia a cada abertura e vira mentira, não urgência. É o formato de um cupom de boas-vindas válido por 48 horas após o cadastro. No Sendtric, o "Start on Open (Perpetual Evergreen)" está disponível a partir do plano **Micro**.

**Estático.** Conta sempre a mesma duração a cada abertura, por exemplo 15 minutos, para copies de "tempo limitado" que não dependem de uma data. Menos comum, mas útil em situações pontuais.

**Dinâmico (por parâmetros de URL).** O prazo sai de parâmetros na URL da imagem, como `?date=2026-11-01T10:00-03:00&duration=604800`, que termina sete dias depois de 1º de novembro às 10h, horário de Brasília. Combinado com tags de personalização, cria prazos individuais em escala, como um teste grátis que expira sete dias após o cadastro. No Sendtric, esse recurso ("Start on Email Send") existe apenas nos planos **Power e Enterprise**.

Se a sua campanha tem data marcada, o tipo clássico do plano gratuito já cobre o caso: 👉 [criar um timer de teste no Sendtric](https://sendtric.com/free-countdown-timer-generator?via=794S6q)

## Compatibilidade: o que funciona de verdade no Gmail, no Outlook e no Apple Mail

No Gmail (web, iOS e Android), no Outlook.com e no novo Outlook, no Yahoo Mail, na AOL e no Samsung Email, o GIF anima e atualiza a cada carregamento. O que pede atenção são dois casos:

**Outlook antigo para desktop no Windows (versões 2007, 2010 e 2013).** Essas versões não reproduzem GIFs e mostram apenas o primeiro quadro. A boa notícia: o primeiro quadro mostra o tempo restante correto, então o leitor vê um número válido, só sem animação. É por isso que o controle do primeiro quadro importa na hora de criar o timer.

**Apple Mail.** Aqui os materiais mais divulgados exageram. A Apple explica que a Mail Privacy Protection pode baixar conteúdo remoto em segundo plano, independente de o leitor ter aberto a mensagem. O resultado: a primeira imagem carregada pode ser anterior ao momento em que a pessoa realmente abre o e-mail, e o timer mostra um horário desatualizado. A própria documentação da Klaviyo alerta para esse comportamento. Duas consequências práticas: o número de visualizações não serve como prova confiável de abertura, e vale configurar uma alternativa para o Apple Mail. No Sendtric, o "Hide Timer Apple Mail" existe a partir do Micro, e a imagem ou GIF reserva para o Apple Mail só nos planos Power e Enterprise: 👉 [conferir o tratamento de Apple Mail em cada plano](https://sendtric.com/pricing?via=794S6q)

## Quatro erros que estragam o timer

**Enviar o timer como arquivo de imagem no Klaviyo.** Se você faz upload da imagem, a Klaviyo baixa o arquivo e passa a servir a própria cópia. Essa cópia não consulta mais o servidor do gerador, então o timer congela. A solução é colar o código HTML num bloco de código, nunca enviar a imagem como anexo ou upload.

**Não configurar o estado de expiração.** O que a pessoa vê quando abre o e-mail depois do prazo? Um gerador bom permite definir uma imagem substituta, uma mensagem como "A oferta acabou" ou um redirecionamento; um gerador ruim exibe um 00:00:00 congelado sem contexto. Isso importa mais do que parece: segundo um levantamento da Litmus, 1 em cada 6 e-mails de marketing não chega à caixa de entrada no prazo, então uma parte relevante das aberturas acontece atrasada. No Sendtric, a mensagem e a imagem de expiração entram no plano Standard.

**Escolher o fuso horário errado.** Se o tempo restante vier errado, o primeiro lugar para olhar é o fuso selecionado na criação: o timer conta até aquele instante daquele fuso. E mantenha o mesmo prazo na landing page e no e-mail; evite dizer "hoje à noite" para um público espalhado por regiões diferentes.

**Depender só da imagem.** O timer é um apoio visual com limites. Escreva o prazo também em texto comum ("termina sexta à meia-noite") e preencha o texto alternativo da imagem com algo útil, como "A oferta termina sexta". Se a imagem for bloqueada ou parar, o texto segura a mensagem.

## Planos do Sendtric: tabela completa

| Plano | Visualizações | O que muda na prática | Preço | Onde assinar |
| --- | --- | --- | --- | --- |
| **Free** | 10.000/mês | Timer clássico com data e hora, 1 fonte padrão, sem evergreen, sem mensagem de expiração, sem analytics. Marca d'água só se passar do limite | Grátis | [testar o plano Free](https://sendtric.com/free-countdown-timer-generator?via=794S6q) |
| **Micro** | 150.000/mês (anual: 1,8 milhão) | 900+ fontes, templates, timer evergreen por abertura, ocultar timer ao expirar, ocultar no Apple Mail, imagens de fundo personalizadas, analytics de 6 meses | no site | [assinar o Micro](https://sendtric.com/pricing?via=794S6q) |
| **Standard** | 1.000.000/mês (anual: 12 milhões) | Tudo do Micro + imagem e mensagem de expiração, fundos transparentes, estilos motion e timer vertical, count-up | no site | [assinar o Standard](https://sendtric.com/pricing?via=794S6q) |
| **Power** | 5.000.000/mês (anual: 60 milhões) | Tudo do Standard + evergreen por envio (start on send), eventos dinâmicos personalizados, imagem/GIF reserva para Apple Mail, analytics com histórico completo | no site | [assinar o Power](https://sendtric.com/pricing?via=794S6q) |
| **Enterprise** | Praticamente ilimitadas | Fontes personalizadas além das 900+, histórico completo, somente planos anuais | no site | [falar sobre Enterprise](https://sendtric.com/pricing?via=794S6q) |

Todos os planos têm CDN global e nenhum limite de taxa de requisições. Os preços cobrados não estão expostos na tabela pública de recursos, então confirme o valor de cada plano na página oficial antes de fechar: 👉 [ver os preços na página de planos do Sendtric](https://sendtric.com/pricing?via=794S6q)

As escolhas reais entre planos se resumem a três saltos. Do Free para o Micro, você compra evergreen, fontes e a opção de esconder o timer vencido; é o salto obrigatório para quem roda automações. Do Micro para o Standard, você compra o tratamento de expiração (mensagem ou imagem no lugar do 00:00:00). O Power só faz sentido se você precisa do evergreen disparado no envio (não na abertura) ou de fallback para o Apple Mail.

## Sendtric serve para você? (e quando outra ferramenta faz mais sentido)

O Sendtric é um gerador de timers de contagem regressiva para e-mail, com foco em ser leve e rápido de instalar: o código é um `<img>` que funciona em qualquer plataforma, e a versão gratuita entrega um timer de marca neutra para campanhas de prazo fixo. Para lojas e times pequenos que rodam promoções sazonais e querem urgência sem instalar mais nada, é o caminho mais curto.

Ele não é a escolha certa em três situações. Primeiro, se você quer evergreen no plano gratuito: o Free do Sendtric só faz timer com data fixa, e os concorrentes são melhores nesse ponto. Segundo, se você precisa de mensagem de expiração gastando pouco: no Sendtric isso exige Standard, enquanto o EmailCountdownTimer.com inclui mensagem de expiração nos planos pagos a partir de US$6/mês e o Tickvio tem plano gratuito com 20.000 visualizações/mês e sem marca. Terceiro, se a prioridade é o menor atrito com a Klaviyo: a documentação oficial da Klaviyo usa o MailTimers como exemplo de ferramenta de terceiros.

Outros nomes que aparecem nas mesmas buscas, só como referência: o CountdownMail tem plano gratuito com visualizações ilimitadas mas com a marca deles no timer (remover custa US$7/mês, limitado a 100.000 visualizações/mês); o Mailchimp cita MotionMail, Sendtric e CountdownMail como exemplos de ferramentas de terceiros com personalização de cores, fontes e fundo.

## Perguntas rápidas

**Funciona no Gmail?** Sim. No Gmail web, iOS e Android o GIF anima e atualiza a cada abertura, porque a imagem é pedida de novo ao servidor a cada carregamento.

**A contagem regressiva é grátis?** No Sendtric, sim: o plano Free dá 10.000 visualizações por mês com timer de prazo fixo e sem marca d'água dentro do limite. Os planos pagos são cobrados conforme a página oficial.

**Por que meu timer não anima no Outlook?** As versões antigas do Outlook para Windows (2007, 2010 e 2013) não reproduzem GIFs e exibem só o primeiro quadro. O tempo mostrado continua correto; falta apenas a animação. Teste em mais de um cliente antes de disparar.

**Por que o timer mostra um horário errado no Apple Mail?** A Mail Privacy Protection da Apple pode baixar as imagens em segundo plano, antes de a pessoa abrir o e-mail, então o que aparece pode estar desatualizado. A mitigação é esconder o timer no Apple Mail (a partir do Micro no Sendtric) ou mostrar uma imagem reserva (Power e Enterprise), e manter o prazo escrito em texto.

## Regra final de escolha

Promoção pontual com data e hora marcadas e lista pequena? Timer clássico no plano Free dá conta. Automações de boas-vindas, carrinho abandonado ou teste grátis? Você precisa de evergreen, então Micro ou acima. Se a taxa de aberturas atrasadas pesa no seu funil, o tratamento de expiração do Standard evita mostrar um 00:00:00 sem contexto. Power é para quem opera em escala e quer fallback no Apple Mail ou evergreen por envio.

Antes de fechar, confirme duas coisas: o preço atual de cada plano na página de planos, e a sua estimativa de visualizações. A conta é simples: uma lista de 50 mil contatos com 40% de abertura consome mais de 20 mil visualizações por envio, porque cada carregamento da imagem vale uma visualização. Se o número estourar o plano, o timer não para, mas pode exibir marca d'água dependendo das condições do plano, então vale calibrar antes da Black Friday.

👉 [escolher o seu plano do Sendtric](https://sendtric.com/pricing?via=794S6q)
