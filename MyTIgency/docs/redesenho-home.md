# Redesenho da home — o que muda, o que fica

Resultado da entrevista de 27/11/2026, feita depois do estudo das réplicas (`frankenstein-myt/`: melon,
Locomotive, Basement, rejouice). Ainda é só o plano: nada foi implementado.

**Método:** o mesmo do site da Dra. Lívia.

1. **Esqueleto:** a ordem das seções.
2. **Peças:** para cada seção, um trecho de uma réplica (ou uma mistura).
3. **Conteúdo:** a peça recebe o conteúdo da MyT.
4. **Estilo único:** só no fim tudo vira um estilo só. A estética final ainda não está decidida; vamos trabalhá-la juntos.

**Foco agora:** só a página principal. Outras páginas ficam para depois (ver "Depois").

## Fatos novos

- **A MyT agora é só o Thiago.** O site fala em **primeira pessoa** ("eu"), como a melon, que também é estúdio de uma
  pessoa. Tudo o que diz "nós dois", "2 pessoas", "miguel & thiago" ou mostra duas fotos precisa mudar.
- **Existe um trabalho real para mostrar:** o site da Dra. Lívia.
- `PRODUCT.md` e `DESIGN.md` estão desatualizados (falam em duas pessoas, entre outras coisas). Servem de histórico, não de regra.

## Esqueleto da home nova

```
0. Pré-loader ............ frase a frase (rejouice)
1. Header
2. Hero .................. "Funcionar é comum. Vencer é raro."
3. Ponte ................. janela de vídeo com o site da Lívia
4. Trabalhos ............. 1 case real: Dra. Lívia
5. Serviços .............. site novo · loja online · refazer site · identidade visual
6. Eu .................... sem gerente de conta, sem terceirizar, sem intermediários
7. Porta do manifesto .... [ texto ]                     [ PC + cursor ]
                                  │ clicou no PC: mergulho na tela
                           ┌─ DENTRO DO PC ─────────────────────────────┐
                           │ S3 → S4 → S5 → S6 → tela do Windows / CRT  │
                           │ → zoom-out na mesa (refeita) → convite     │
                           └────────────────────────────────────────────┘
                                  │ a saída leva ao contato
8. Rodapé (fica) → Contato (fica)
```

Quem não entra no PC desce direto da porta para o rodapé. O manifesto deixa de ser obrigatório: hoje ele ocupa
~27 telas (85% da home em 1440).

## Seção por seção

### 0. Pré-loader
- **Sai:** o "Carregando..." com ASCII.
- **Entra:** o pré-loader da rejouice: uma frase que aparece palavra por palavra e a tela que desce revelando o site.
  A frase ainda não foi escolhida.

### 1. Header
- **Celular:** fica como está (você gosta muito).
- **Menu:** fica como está, no desktop e no celular.
- **Desktop, base melon:** a barra passa a `mix-blend-mode: difference` depois que a hero sai.
- **Desktop, peças de outras réplicas:** palavras que embaralham no hover (Locomotive) e botão de som (Basement).
- **Som:** só sons de interface (clique, a tecla ENTER da S6, o PC ligando, o chiado do CRT, as cordas da S5). Começa desligado.

### 2. Hero
- **Fica:** a frase "Funcionar é comum. Vencer é raro."
- **Sai:** o logo ASCII 3D, a fonte mono e o layout atual (título à esquerda, parágrafo à direita).
  Você sentiu a hero sem impacto; ela é a primeira impressão e define se o site parece premium.
- **Entra (base melon):** gradiente vivo ondulado em WebGL, wordmark gigante subindo letra a letra com brilho
  (`color-dodge`), a frase e um relógio de Betim.

### 3. Ponte hero → Trabalhos (rejouice)
- Janela de vídeo com parallax mostrando o site da Lívia rodando.
- O cursor vira "Play" e o vídeo abre girando em tela cheia.
- O vídeo é uma gravação de tela do site dela (desktop e celular), que eu mesmo posso fazer.

### 4. Trabalhos
- Um case: o site da Dra. Lívia.
- **Formato:** hover da aba Insights da melon (uma onda vermelha neon passa pelo item e troca a foto) com a imagem
  abrindo pixelada da Locomotive.
- **Sai:** os três `[ CASE 0x ]` de placeholder.

### 5. Serviços (Frankenstein)
- Lista da Locomotive ("Featured work", já replicada em `frankenstein-myt/src/replicas/locomotive-top`).
- Uma linha grande por serviço; no hover as letras embaralham e uma imagem abre despixelando no meio da linha.
- **Serviços:** os mesmos do formulário de contato (site novo, loja online, refazer site, identidade visual).
- **Sai:** os cartões "Design / Engenharia / Produto" e "Duas pessoas. Um único time."

### 6. Eu
- **Mensagem (vem da S2):** "Sem gerente de conta, sem terceirizar, sem intermediários: quem conversa com você é quem
  desenha e programa." Fica fora do PC para quem não entrar no manifesto também ler.
- **Peças:**
  - parágrafo grande da seção "about" da melon: palavra por palavra, do borrado para o nítido, com a sua foto no meio da frase e o fundo mudando de tom;
  - glifos da MyT no meio do texto (Locomotive).

### 7. Porta do manifesto
- **Esquerda:** "Na MyTigency, acreditamos que um site não se apresenta. Ele conduz." (a frase da S1) + convite para entrar.
- **Direita:** o PC da S2 com a animação do cursor (a parte da S2 de que você gosta).
- **Entrada:** clicar no PC faz a câmera mergulhar na tela.
- **PC "vivo":** a ideia que você teve sobre o anel da Locomotive ("poderia conversar com o site") cabe aqui. O PC
  reage a quem está na página: olha para o cursor e inclina com a rolagem (testado no lab v12 da seção 6).

### Dentro do PC (o manifesto)

O texto continua o mesmo, em 7 frases: as duas primeiras ficam do lado de fora (porta e seção Eu), as outras cinco lá dentro.

| seção | fica | sai / muda |
|---|---|---|
| S1 | a frase (vai para a porta) | o visual inteiro (serifada, elipse, mão vermelha) |
| S2 | o PC + o cursor (vão para a porta); a mensagem vai para a seção Eu | celular, mão, sticker, "Nós conversamos e resolvemos tudo" |
| S3 (primeira cena lá dentro) | a tela, o traço, o cursor andando e a mancha preta abrindo a S4 (você gosta MUITO) | sai o botão "Ir para trabalhos"; saem a pílula "quem conversa com você" e as etiquetas; o cursor passa a ser o da S5/S6 (pixel com borda vermelha) desde o início |
| S4 | o olho, o selo, a faixa vermelha | saem a flor, as estrelas/brilhos e o ticket APROVADO; os glifos passam a vir do sistema novo |
| S5 | tudo (uma das melhores) | saem os textinhos de partitura/player ("partitura nº 05", "miguel & thiago", "faixa 05"); pode ganhar mais elementos que conversem com ela |
| S6 | tudo (você gosta muito) | a etiqueta "2 pessoas + café" (agora é só você) |
| Transição do PC | a tela do Windows e o efeito CRT | a mesa (simples demais) e os objetos dela; a palavra 3D atrás do PC não combina com a estética do site |

- **Mesa nova:** refeita no Blender, mais rica e com objetos com mais personalidade. A palavra do fim deixa de ser
  TRABALHOS: vira um convite para o contato (texto a definir), porque agora a saída do manifesto leva ao contato.
- **Decidi sozinho:** lá dentro precisa existir uma saída sempre à vista ("sair do manifesto") que faz o zoom-out e
  devolve a pessoa para a porta. O "pular manifesto" de hoje vira isso.

### 8. Rodapé e Contato
- São os seus favoritos e ficam.
- **A acertar por ser só você:**
  - a página de contato diz "quem lê somos nós dois" e mostra duas fotos;
  - "Feito com café e commits tardios" e outros textos precisam ser revistos.

### Sai da home
- A faixa de frases.
- Serviços (o atual) e Tecnologias.
- O Trabalhos com placeholders.

## Sistemas que atravessam o site inteiro

- **A "liga":** o que mais importa. O site não pode parecer um site diferente a cada seção (hoje são quatro mundos:
  hero mono/ASCII, S1–S2 colagem serifada, S3–S6 escuro com dither, PC/Windows). Candidatos aprovados, a escolher juntos:
  - gradiente vivo em dither: o da melon, desenhado com o pixel que a MyT já usa; é o seu favorito;
  - troca de tom de fundo entre seções;
  - pixel em toda transição de seção e de página.
- **Glifos:** uma fonte de glifos própria da MyT, como a Locomotive faz. Os desenhos da marca (olho, selo, carinha, seta,
  estrela...) redesenhados num estilo só e usados no meio dos textos do site inteiro, não só numa seção.
- **Texto:**
  - palavras subindo dentro de máscara (rejouice);
  - letras que começam num vermelho estourado e ficam visíveis (melon; ainda a estudar no espelho);
  - nada totalmente reto ou sem graça.
- **Imagens:** começam pixeladas e ficam nítidas ao rolar (seção Store da Locomotive).
- **Vídeo:** mais vídeo, no momento certo, alternando com o texto (rejouice).
- **Fonte:** você gosta muito da fonte da Locomotive, mas ela é própria deles e não pode ser usada. Na fase de estilo
  buscamos uma equivalente.

### Peças de que você gostou, ainda sem lugar
- Cards que entortam com a rolagem (melon).
- Imagem que segue o mouse (rejouice).
- Listras diagonais no hover, grade com hover e cases empilhando (Basement).

## Depois (fora desta fase)
- **Páginas novas:**
  - Trabalhos, no formato da The Line (thelinestudio.com/work): mosaico de vídeos, "Todos [n]", grade/lista. Fazer o REA e a réplica primeiro;
  - Sobre / Eu.
- **Depoimento da Dra. Lívia:** ainda não. Quando houver, entra no estilo da seção de depoimentos da melon.
- **Rodapé da rejouice** (frase grande + wordmark): você gostou; ver se acrescenta algo ao rodapé atual.
- **Documentos:** atualizar `PRODUCT.md` e `DESIGN.md` para a MyT de uma pessoa só.

## Próximos passos sugeridos
1. **Estudar no espelho da melon** (`frankenstein-myt`, porta 5191) o que ainda não foi replicado:
   - o header;
   - o hover dos Insights;
   - a letra vermelha estourada;
   - os cards que entortam;
   - o "about" com rosto.

   Replicar as que entram na home.
2. **Locomotive:** replicar as imagens pixeladas da Store.
3. **Gravar os vídeos** do site da Lívia (desktop e celular).
4. **Montar o Frankenstein da home** num lab separado: as peças empilhadas na ordem do esqueleto, com o conteúdo da MyT.
5. **Estilo único:** a liga, os glifos e as fontes.
