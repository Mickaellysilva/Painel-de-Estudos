# Painel de Estudos

Painel pessoal para planejar e acompanhar estudos, feito em um único arquivo HTML, sem instalação e sem cadastro.

Ele organiza o planejamento por semana, com metas de 3 a 5 itens, sessões com resultado esperado e prioridade, e uma visão por dia com o registro do que foi feito. Uma sessão só conta como aprendizado comprovado quando a pessoa avalia a própria compreensão e explica o conteúdo com as próprias palavras, porque concluir uma atividade não garante que ela foi aprendida.

## Funcionalidades

- **Painel:** ritmo da semana (planejado e estudado em relação à disponibilidade), metas, sessões concluídas, compreensão média, tarefas pendentes e contadores de horas de extensão e horas complementares.
- **Semana:** metas semanais, calendário de 7 dias e tabela de sessões com dia, conteúdo, atividade, tempo, resultado esperado e prioridade. O painel avisa quando o planejado passa da disponibilidade.
- **Hoje:** para cada sessão, por que estudar, como estudar e como verificar o aprendizado, além do registro de status, tempo usado, compreensão (1 a 5), dificuldade e explicação com as próprias palavras.
- **Tarefas:** lista com área e prazo, com indicação de atraso.
- **Progresso:** tempo planejado e estudado, compreensão média e sessões comprovadas por área.
- **Dificuldades:** registro das dificuldades, com marcação de resolvida. As dificuldades anotadas nas sessões entram automaticamente.
- **Histórico:** ao encerrar a semana, ficam guardados o resumo, as pendências e a revisão (o que aprendeu, o que revisar e recomendações). As pendências não passam sozinhas para a semana seguinte, para que sejam reavaliadas.
- **Objetivos:** metas para 6 meses, 12 meses e para o mês, além das áreas de estudo, que podem ser editadas.

Tudo é editável, e o painel começa vazio: nenhum dado de exemplo é carregado.

## Como usar

**Online, com GitHub Pages**

1. Envie o arquivo `index.html` para a raiz do repositório.
2. Em **Settings > Pages**, escolha a branch principal e a pasta raiz.
3. Aguarde alguns minutos e abra o endereço indicado.

**Localmente**

Abra o arquivo `index.html` em qualquer navegador moderno. Não há dependências nem etapa de instalação.

## Seus dados

- Os dados ficam salvos **somente no navegador** de quem usa (localStorage). Nada é enviado a servidor algum.
- Cada navegador e cada aparelho tem os próprios dados, e eles **não sincronizam** entre si.
- Limpar os dados do navegador apaga o painel. Use **Baixar backup** com frequência e **Restaurar backup** para recuperar os dados ou levá-los para outro aparelho.
- Em um repositório público, qualquer pessoa pode abrir o painel, mas cada uma vê apenas o que digitou no próprio navegador.

## Tecnologia

HTML, CSS e JavaScript puros, em um único arquivo. A única dependência externa é a fonte *Plus Jakarta Sans*, do Google Fonts, que tem uma fonte de sistema como alternativa caso não carregue. O painel acompanha o tema claro ou escuro do dispositivo.
