# Anotações do bootcamp Riachuelo - Cibersegurança (DIO)

Diário de aprendizado do bootcamp, escrito com as minhas palavras enquanto estudo. Organizado por instrutor e tema.

## Felipe Aguiar — Hacking e história da IA

**Hacking** é o uso de técnicas criativas e especializadas para explorar, testar ou comprometer sistemas, redes, softwares ou dispositivos. Na segurança da informação, ele pode ser ilegal — quando feito sem autorização — ou legal e preventivo, quando usado para proteger sistemas.

Linha do tempo da IA:

- **1950 — Alan Turing:** o Jogo da Imitação (base do Teste de Turing)
- **1956 — John McCarthy:** surge o termo Inteligência Artificial
- **1966 — Joseph Weizenbaum:** chatbot ELIZA
- **1972 — Kenneth Colby:** chatbot PARRY
- **1984 — Hector:** chatbot da época
- **2011 — IBM Watson:** venceu o programa Jeopardy e popularizou a IA
- **2018 — GPT:** o modelo de linguagem por trás do ChatGPT
- **2022 — ChatGPT:** lançamento que levou a IA generativa ao público

Conceitos:

- **PLN:** Processamento de Linguagem Natural, a área que ensina máquinas a entender texto humano
- **LLM (Large Language Model):** grande modelo de linguagem
- **SLM (Small Language Model):** modelo de linguagem pequeno
- **Machine Learning (aprendizado de máquina):** a máquina aprende com matemática, probabilidade e parâmetros
- **Deep Learning (aprendizado profundo):** redes neurais com muitas camadas de conexões
- **IA Generativa:** cria coisas novas a partir da base de dados em que foi treinada
- **Ética:** o certo e o errado no uso e nas alterações feitas por IA
- **Cibersegurança e IA:** reconhecimento de padrões, análise com IA e identificação de conteúdos gerados

## Matheus Galhani — LLMs

LLMs são modelos de inteligência artificial treinados com grandes quantidades de textos para compreender, interpretar e gerar linguagem humana. Exemplos: ChatGPT, Gemini e Claude.

**Vantagens:**

- Rapidez: respondem em poucos segundos
- Produtividade: ajudam a realizar tarefas e economizar tempo
- Versatilidade: resumem, traduzem, escrevem e explicam
- Disponibilidade: podem ser usados a qualquer momento
- Facilidade: interação em linguagem natural

**Desvantagens:**

- Alto consumo de energia no treinamento e no funcionamento
- Impacto ambiental, dependendo da fonte de energia
- Consumo de água para resfriar os data centers
- Erros: podem gerar informações incorretas
- Privacidade: riscos ao compartilhar dados pessoais
- Dependência tecnológica: uso excessivo pode diminuir o pensamento crítico

Para memorizar: **LLMs = inteligência artificial especializada em linguagem humana.**

## Elidiana Andrade — Modelos de linguagem e tokens

**Como respondem de forma coerente:** usando probabilidades baseadas em padrões aprendidos no treinamento. Não consultam um banco de respostas prontas — geram a resposta na hora, calculando o que faz mais sentido depois do prompt.

**Tokens:** as unidades básicas de texto que o modelo processa. O texto é quebrado em pedacinhos — palavra inteira, pedaço de palavra, pontuação ou número — e cada token vira um número de identificação.

**Janela de contexto:** os tokens se acumulam nela e não são eliminados no uso normal. Só quando a janela enche é que os mais antigos saem para dar lugar aos novos, ou são resumidos pelo sistema.

## Aline Antunes — Componentes de um bom prompt

- **Instruções:** dizem o que o modelo deve fazer. Ex.: "Resuma o texto abaixo em três frases objetivas."
- **Conteúdo principal:** o material central a ser processado, como um texto, tabela ou documento.
- **Indicações:** orientam como gerar a resposta. Ex.: "Liste os pontos principais."
- **Formato de saída:** define a forma da resposta. Ex.: JSON, lista de tópicos, tabela ou texto corrido.
- **Conteúdo de suporte:** informações extras que ajudam na tarefa, como datas e preferências.
- **Restrições ou limitações:** colocam limites na resposta. Ex.: "Responda em até 50 palavras, sem inventar dados."
- **Contexto ou configuração:** define o papel do modelo e o cenário. Ex.: "Você é um assistente que explica tecnologia para iniciantes."
- **Exemplos (few-shot):** mostram pares de entrada e saída esperada, para o modelo imitar o comportamento e o formato.

Resumindo: um bom prompt combina o que fazer, com qual conteúdo, em qual formato e dentro de quais limites.

## Venilton Falvo Jr — Projeto prático

Instruções do projeto prático para portfólio: criar um segundo cérebro com IA no Gemini Notebook e documentar tudo em um repositório público no GitHub.

Meu projeto entregue: [segundo-cerebro-cortella](https://github.com/priscila-mattana/segundo-cerebro-cortella)

## Denilson Bonatti — Linux e Máquinas Virtuais

**Sistema operacional:** conjunto de software que administra e gerencia os recursos de um sistema, fazendo a interface entre o hardware e o usuário.

**Kernel:** a ponte entre o usuário e o hardware. É o núcleo do sistema operacional: conversa direto com processador, memória e disco, e organiza tudo o que os programas pedem — quem usa o processador agora, quanta memória cada programa ganha, como acessar o disco.

O Linux, tecnicamente, é só o kernel. O resto (telas e programas) vem junto nas distribuições. O kernel pode ser usado por qualquer pessoa e é mantido por uma comunidade de desenvolvedores. O Linux é muito utilizado por desenvolvedores de software.

**Distribuições (distros):** versões completas montadas em cima do kernel Linux, cada uma com visual e programas próprios.

- **Ubuntu:** mais amigável para quem está começando
- **Debian:** conhecida pela estabilidade
- **Kali Linux:** feita para testes de segurança, é a usada no bootcamp

**Sistemas embarcados:** computadores escondidos dentro de aparelhos, como TV, roteador, geladeira, carro e relógio. Muitos rodam Linux por ser leve e gratuito. "Embarcado" porque o sistema vai embutido no aparelho, não em um computador separado.

**Interface de código (CLI) e interface de design (GUI):**

- **CLI:** usar o computador por comandos escritos, no terminal. Rápido e preciso; é onde o profissional de segurança trabalha.
- **GUI:** usar pela tela visual, com janelas, ícones e botões. Windows e celular são assim.

**Modelo cliente-servidor:** um lado pede, o outro responde.

- **Cliente:** quem pede — celular, navegador, aplicativo
- **Servidor:** quem guarda as informações e responde, ligado 24 horas

Frase para guardar: **cliente pede, servidor responde.**

**Linux Desktop x Linux Server:** o mesmo Linux por baixo, muda o uso.

|  | Linux Desktop | Linux Server |
|---|---|---|
| Para quem | Pessoa usando no dia a dia | Empresas e sites na internet |
| Tela | Visual, com janelas e ícones (GUI) | Sem tela visual, só comandos (CLI) |
| Programas | Navegador, editor de texto, música | Site, banco de dados, e-mail |
| Foco | Facilidade de uso | Velocidade, estabilidade e segurança |
| Exemplo | Ubuntu no notebook | Ubuntu Server hospedando um site |

> O kernel é o motor, a distribuição é o carro montado, e a interface é como você dirige: por comandos escritos ou por botões na tela.
