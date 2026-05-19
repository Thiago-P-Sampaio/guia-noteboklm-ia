# Guia de estudos: Dominando a IA &#x1F916;

Inspirado pela atividade no curso da `DIO` e compreendendo o potencial avassalador do `Google NotebookLM` decidi criar meu próprio `NotebookLM` para guiar os estudos em Inteligência Artificial. A ideia é entender do básico, mas principalmente tentar compreender as "entrelinhas" que estão debaixo dos motores de LLMs.

### Acesse o Notebook aqui &#x1F4DA;
[ &#x1F4DA; NotebookLM &#x1F4DA;](https://notebooklm.google.com/notebook/122dcf4a-564f-47c0-98e4-07eb6e8f1d03)

## Sobre o NotebookLM
É uma plataforma, até o momento gratuita, da Google na qual utiliza-se o modelo do **GEMINI** para averiguar as fontes(livros, documentos, links, vídeos, audios...) dadas pelo usuário. O poder está justamente em limitar o acervo da IA e faze-lá **inferir** somente pelos dados daquele Notebook, e isso, por sua vez, reduz algumas incosistências como as *ALUCINAÇÕES* 

#### Principais usos:
1. Resumo pronto: vídeos, documentos, livros
2. Estudo guiado e aprofundando em determinados assuntos

A plataforma permite gerar:
1. Apresentação de slides interativos
2. Podcasts
3. Infográficos
4. Vídeos
5. Quizes
6. Relatórios
7. Cartões(flash cards)
8. Tabelas
9. Mapas mentais

É a plataforma ideal para qualquer estudante nesse mundo da IA generativa

### Fontes escolhidas
No parâmetros das fontes foram escolhidos videos do youtube e artigos
- Artigos da IBM
- Vídeo dos canais: [Arthur Takeda](https://www.youtube.com/@arthur.takeda) e [Infinitamente](https://www.youtube.com/@8nfinitamente)
- +100 Termos técnicos do blog Skillcrush

### Criação dos materiais de apoio:
Para a sintese do podcast e da apresentação em slides, foi utilizada a técnica: Metaprompting(pedir ao modelo que melhore o prompt), no modelo GPT.

##### Prompts originais
```MD
Preciso que você reformule esse prompt. A ideia é passar para uma IA a seguinte intenção: apresentar o mundo da IA para iniciantes, ir se aprofundando e entrando por dentro desse mundo, a ideia é abranger a maioria das partes de IA, principalmente aquelas que poucos falam sobre, mas manter a didática. Atue como um professor especialista de IA e crie uma apresentação de slides para apresentar aos seus alunos, de forma didática e intuitiva, a tecnologia da IA para quem nunca ouviu comentar antes ou só utiliza casualmente para atividades simples. --- Guia para conduzir a criação dos slides: 1. Apresente o que é Inteligência Artificial ; 2. Para o que ela serve? ; 3. Modelos presentes e acessíveis a todos ; 4. Introduza a história da IA desde Alan Turing até os dias atuais.; 5. Adentre-se em aspectos mais complexos: explique as subcamadas da IA: IA, ML, Deep Learning, IA Generativa; 6. Comente sobre como funciona a IA: algebra linear, probabilidade, tokens, etc...; 7. Comente sobre a grande revolução dos Transformers(2017); 8. Explique como a enegenharia de prompt funciona e quais são as principais técnicas ; 9. Comente sobre os termos utilizados dentro deste contexto de IA: Faça uma breve explicação de cada, e incentive os alunos a aprenderem Sinta-se a vontade de incluir novas coisas ou mudar a ordem dos tópicos se fizer mais sentido. --- - Retorne um prompt bem estruturado com um limite de até quatro parágrafos; - Pode destrinchar conceitos em tópicos; - A apresentação será feita com base em artigos e vídeos que abordam: IA,ML, Deep, PLN, generativa, Transformer, Engenharia de prompt, conceitos técnicos do mundo de IA. Por isso mantenha sua resposta dentro desses parâmetros, não fugindo para outras áreas mais distantes desses conceitos
```
---
```txt
Ajuste esse prompt, dessa vez aprofunde-se em saber como os conceitos funcionam por debaixo dos panos de forma mais aprofundada e técnica. Me forneça um prompt de até 3 parágrafos. Aja como um especialista em IA e explique de forma simples e didática a diferença entre Machine Learning e Deep Learning. Explique o conceito de redes neurais, embeddings e o Transformer
```

#### Prompts melhorados

```txt
Você é um professor especialista em Inteligência Artificial, Machine Learning e IA Generativa. Sua tarefa é criar uma apresentação de slides extremamente didática, intuitiva e envolvente para alunos iniciantes — pessoas que nunca estudaram IA formalmente ou que apenas utilizam ferramentas como ChatGPT de forma casual. A apresentação deve conduzir os alunos do nível mais básico até conceitos mais avançados, sempre utilizando linguagem clara, exemplos práticos, analogias simples e explicações progressivas. O objetivo é fazer com que os alunos entendam não apenas “o que é IA”, mas também como ela funciona internamente, quais são suas áreas, aplicações, limitações e impactos no mundo atual.

Estruture os slides de forma lógica e crescente, abordando tópicos como: definição de Inteligência Artificial; diferenças entre IA tradicional e IA moderna; aplicações práticas no cotidiano e no mercado; principais modelos e ferramentas acessíveis ao público; evolução histórica da IA desde Alan Turing até os modelos generativos atuais; diferenças entre IA, Machine Learning, Deep Learning, Redes Neurais e IA Generativa; conceitos fundamentais de funcionamento da IA, incluindo álgebra linear, probabilidade, embeddings, tokens, treinamento, inferência, parâmetros e contexto. Explique também a importância do Processamento de Linguagem Natural (PLN/NLP), a revolução dos Transformers em 2017 e como essa arquitetura transformou completamente o avanço da IA moderna.

Inclua uma seção aprofundada sobre Engenharia de Prompt, explicando como modelos generativos interpretam instruções, quais são as principais técnicas de prompting (Zero-shot, Few-shot, Chain of Thought, Role Prompting, etc.), além de boas práticas para obter respostas melhores. Adicione também um glossário com os principais termos utilizados no universo da IA, trazendo explicações curtas, simples e objetivas para cada conceito técnico apresentado. Sempre incentive a curiosidade e o aprofundamento dos alunos, mostrando que IA não é “mágica”, mas sim uma combinação de matemática, estatística, computação e linguagem.

A apresentação deve equilibrar acessibilidade e profundidade técnica, evitando simplificações excessivas, mas sem tornar o conteúdo complexo demais para iniciantes. Utilize sugestões visuais para os slides, analogias fáceis de entender, exemplos reais do mercado e comparações intuitivas. Sinta-se livre para reorganizar os tópicos, adicionar conteúdos relevantes pouco explorados por iniciantes e criar uma narrativa de aprendizado progressiva e moderna, mantendo o foco principal em IA, Machine Learning, Deep Learning, PLN/NLP, IA Generativa, Transformers, Engenharia de Prompt e fundamentos técnicos da IA contemporânea.
```
---
```txt
Aja como um pesquisador e engenheiro especialista em Inteligência Artificial e explique, de forma didática porém tecnicamente profunda, a diferença entre Machine Learning e Deep Learning. Vá além das definições superficiais e mostre como esses sistemas realmente funcionam “por baixo dos panos”, abordando treinamento, aprendizado de padrões, parâmetros, funções matemáticas, otimização, inferência, generalização, overfitting e o papel dos dados. Explique também por que o Deep Learning representou uma evolução em relação ao Machine Learning tradicional, especialmente no aprendizado automático de representações complexas.

Explique profundamente o funcionamento de redes neurais artificiais, incluindo neurônios, pesos, bias, funções de ativação, camadas ocultas, forward propagation, backpropagation e gradiente descendente. Mostre intuitivamente como uma rede ajusta milhões ou bilhões de parâmetros para minimizar erro. Em seguida, explique embeddings de forma técnica e visual: como palavras, imagens ou conceitos são convertidos em vetores numéricos em espaços multidimensionais, como similaridade semântica emerge matematicamente e por que embeddings são fundamentais para modelos modernos de IA.

Por fim, explique detalhadamente a arquitetura Transformer e por que ela revolucionou a IA moderna. Aborde tokens, embeddings posicionais, self-attention, multi-head attention, contexto, paralelização e treinamento autoregressivo. Explique como um LLM processa um prompt internamente até gerar a próxima palavra, incluindo probabilidades, contexto e previsão sequencial. Utilize analogias apenas como apoio, mantendo profundidade técnica, clareza conceitual e foco no funcionamento computacional e matemático real dessas tecnologias.
```

### &#x1F6A8; Limitações & Avisos &#x1F6A8;
Os prompts melhorados não atingiram sua efetividade por completo, além de que não houve contexto para o modelo sobre os assuntos abordados no notebook, por isso muitos outros conceitos foram abordados pelos prompts que estavam fora das fontes informadas.

> Procure sempre checar as informações do motor de IA, assim como qualquer tecnologia ela pode **cometer erros**! Bem como, as fontes escolhidas podem sugerir **informações conflitantes**



