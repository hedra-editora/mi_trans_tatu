# *A mulher que virou tatu* (mi_trans_tatu) — revisão de fechamento

**Estado em 5 ago. 2026:** onze emendas aplicadas e **staged** (só os `.tex`; o
commit é do Luan). Compila igual ao `HEAD` — 48 pp, zero `Missing character`, os
mesmos 27 overfull/underfull. Restam **oito pontos de decisão**, todos abaixo.

Livro bilíngue caxinauá/português, 48 pp, ilustrado. Foi o mais limpo da
triagem mecânica da coleção: zero sinais.

---

## 1. Emendas aplicadas (staged)

| # | Onde | Antes → depois | Por quê |
|---|------|----------------|---------|
| 1.1 | `PRETAS.tex:9` | "Capistrano de Abreu (**1953**--1927)" → "(**1853**--1927)" | nasceria 26 anos depois de morrer; Capistrano viveu 1853-1927 |
| 1.2 | `TEXTO.tex:39` | "eskani kiaki.**H**awen" → "kiaki. Hawen" | espaço comido no caxinauá, como o "Apartir" do yvyrupa |
| 1.3 | `TEXTO.tex:502` | "tatu **—** disse o caçador" → "tatu **---** disse" | único travessão em caractere literal; os outros dois (l. 216 e 434) usam `---` |
| 1.4 | `CAXINAUA.tex:17` | "**Sequência** consonântica ... **grafado** *ch*" → "**A sequência** ... **grafada** *ch*" | concordância; e os outros três itens da lista começam com artigo ("A vogal", "A consoante", "A consoante") |
| 1.5 | `CAXINAUA.tex:11` | "pronunciado com a língua plana**\_**e o som sai de trás" → "plana**,** e o som sai" | sem a vírgula, coordena um sintagma preposicionado com uma oração de sujeito próprio |
| 1.6 | `NOTA.tex:5` | "plantar as sementes, **que** leva cerca de seis meses" → "**o que** leva" | o relativo não tinha antecedente e discordava de "sementes" |
| 1.7 | `NOTA.tex:10` | "**Ao comer** o milho verde, ..., a família ... reclama" → "**Como a velha come** o milho-verde, ..." | quem come o milho-verde é a velha, não a família — o sujeito do infinitivo estava solto. De quebra, dá antecedente ao "ela" de "por ela não deixar" |
| 1.8 | `NOTA.tex:10` | "milho verde" → "milho-verde" | única ocorrência sem hífen; as treze do `TEXTO.tex` são hifenizadas |
| 1.9 | `NOTA.tex:17` | "em **12** terras indígenas" → "em **doze**" | norma da casa: por extenso até dezenove. Confere com "cerca de trinta grupos" e "quase oito mil" no mesmo capítulo |
| 1.10 | `NOTA.tex:23` | "onde **são alfabetizados** somente em caxinauá" → "onde **se alfabetiza** somente" | não havia sujeito; a impessoal evita inventar um |
| 1.11 | `PRETAS.tex:5` | "cultura e língua **C**axinauá" → "**c**axinauá" | o livro reserva a maiúscula para o povo e usa minúscula para a língua em todas as outras seis ocorrências |
| 1.12 | `FEITO.tex:11` | "afluente do **m**uru" → "do **M**uru" | dentro do mesmo título "Ibuaçu" está em maiúscula; e "rio Muru" aparece em `FEITO.tex:6` e `PRETAS.tex:9` |

---

## 1b. Segunda rodada — decisões que o Luan mandou aplicar (05/08)

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.13 | `PRETAS.tex:9` | "Em 1914 **registrou**, pela primeira vez, a língua e o modo de vida caxinauá junto com dois jovens" → "Em 1914 **publicou**, pela primeira vez, a língua e o modo de vida caxinauá, **registrados** junto com dois jovens". Resolve o conflito com o `FEITO.tex`, que põe o trabalho com os dois jovens "no início do século \textsc{xx}" e a publicação em 1914 |
| 1.14 | `NOTA.tex:20` | "**No Peru,** e na região do rio Purus, **no Peru** e no Brasil, as mulheres e crianças" → "**No Peru** e na região do rio Purus, **tanto no lado peruano quanto no brasileiro**, as mulheres e **as** crianças". Tira a vírgula indevida, o "no Peru" repetido e completa o paralelismo dos artigos |
| 1.15 | `TEXTO.tex:551` | "O caçador disse ao **seu filho** que estava chorando" → "ao **filho da velha**, que estava chorando". Em português "seu filho" lia como filho do caçador; o caxinauá diz "**Hawen** bake" e a página seguinte mostra o menino com saudade da mãe, que é a velha. A vírgula também desfaz a segunda ambiguidade (quem chorava) |
| 1.16 | `CAXINAUA.tex:23-26` | glosas em itálico → entre aspas ("*Baka*, que significa ``peixe''"), como já fazia a l. 29 e como faz o resto da coleção |
| 1.17 | `FEITO.tex:23` | "apresentar **suas língua e cultura**" → "**sua língua e sua cultura**" |

---

## 2. Decisões ainda abertas

Os itens **a**, **b**, **c**, **g** e **h** da lista original foram resolvidos em
05/08 e estão em 1.13-1.17. O que segue é o que continua aberto — e os três
dependem de grafia caxinauá ou de decisão de diagramação, não de gramática.

**d. `TEXTO.tex:560` × `:569` — "ruu" × "Huu".**
O português diz que o tatu chamou o filho "gritando *ruu*"; o caxinauá da
mesma página grafa "*Huu* aka". Pode ser adaptação da onomatopeia ao português
ou troca de *h* por *r*. Não mexi — é grafia de língua indígena, e a lição do
hup manda perguntar.

**e. `TEXTO.tex:326-335` — fala dentro de fala.**
Aqui a fala relatada dentro da fala virou travessão novo ("--- Mamãe, coma
milho-verde!\break E respondi:\break --- Vou comer, sim."), com o mesmo sinal
da fala que a contém. Na p. 24 (l. 558) a mesma situação está em itálico
("*Vou buscá-lo*, disse a si mesma"). Duas soluções para o mesmo caso no mesmo
livro. Uniformizar pelo itálico seria o mais limpo, mas mexe na quebra de
linha da página — por isso não toquei.

**f. `CAXINAUA.tex:29` — "taka--da".**
`--` compõe meia-risca. Se era hífen, é `taka-da`; se era só a palavra, é
`takada`. Como é palavra caxinauá, não decidi.

---

## 3. Falsos alarmes — não "corrija"

- **Reduplicações do caxinauá** (`uka uka`, `ndai ndai` e afins nos outros
  livros) — recurso da língua, não palavra repetida.
- **`PRETAS.tex:3` — "Caxinauá" com `a`+U+0301** em vez de `á` pré-composto.
  Já registrado no `REIMPRESSAO-MI.md`. Invisível no impresso; importa só para
  busca e EPUB.
- **"milho seco" sem hífen** ao lado de "milho-verde" com hífen — está certo:
  *milho-verde* é entrada lexicalizada, *milho seco* não.
- **`CAXINAUA.tex:3` — "catorze consoantes".** Conferido: a lista traz
  exatamente catorze, e o *x* aparece mesmo logo depois do *s*, como o texto
  anuncia.
- **Blocos comentados no `TEXTO.tex`** — são o texto pré-diagramação, em
  `\begin{verse}`. Trazem "batata doce"/"milho verde" sem hífen e a data velha;
  não foram tocados de propósito.
