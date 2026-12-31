![Fire Emblem: Genealogia da Guerra Santa · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: Genealogia da Guerra Santa (PT-BR)

Tradução de **Fire Emblem: Genealogy of the Holy War** (*Seisen no Keifu*, Super
Famicom, Nintendo e Intelligent Systems, 1996), o quarto da série, para o português do
Brasil. Feita pelo **Setor 16** a partir do japonês: o jogo só saiu no Japão.

A história atravessa duas gerações. Sigurd, filho do duque de Chalphy, sai para salvar
uma amiga de infância e acaba no meio de uma guerra entre reinos. Os casais que se
formam no caminho decidem quem luta na segunda metade, quando os filhos assumem.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

> **Aviso:** O jogo ainda não foi zerado com a tradução. Três capítulos foram jogados em um New Nintendo 3DS, sem problema até aqui; quase todas as conversas e narrações foram abertas uma a uma no emulador. Também não foi testado em um Super Nintendo de verdade. Qualquer bug, é só avisar: [abra uma issue](../../issues).

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e alguns
prints. Nenhuma ROM é distribuída: você aplica o patch na sua própria ROM japonesa.

## Construída sobre o Lil' Nordion

O texto em português é nosso, escrito a partir do japonês. **O programa e parte dos
gráficos não são:** vêm do [Lil' Nordion 1.01](https://github.com/Miacidae/Lil-Nordion-Public),
a tradução em inglês feita por LilinaGaming, Miacis, NMC, ThePsyShyster, Ultimage e
Tchuu. São deles, entre outras coisas, as letras de largura variável, a ROM ampliada
para 8 MB e as folhas de menu que redesenhamos em português. O trabalho deles, por sua
vez, parte do Project Naga, de BookOfHolsety e DDSTranslation.

## O que foi traduzido

- Todo o texto do jogo: 1.518 cenas e mensagens, do prólogo ao capítulo final, com as
  conversas de casais, as falas de batalha e de morte, os epílogos, as lojas e a vidente.
- O japonês decide os fatos. O inglês do Lil' Nordion serviu para comparar.
- Filhos e substitutos têm falas diferentes, como no original.
- Nomes de itens, armas, classes, habilidades, lugares e as descrições de cada item.
- Gráficos com texto: tela-título, frases da abertura, cronologia, mapa-múndi, cartões
  de capítulo, menus, lojas, painel de batalha, genealogia divina e avaliação final.

## O mesmo padrão em toda a série

Itens, armas, magias, classes e siglas seguem um glossário só, comum a todas as
traduções de Fire Emblem do Setor 16. Quem jogou uma se acha nas outras:

- [Nova Trácia](https://github.com/setor16ptbr/nova-tracia) (Super Famicom), que se passa
  no meio da segunda geração deste jogo
- [A Espada do Selo](https://github.com/setor16ptbr/fire-emblem-a-espada-do-selo-ptbr) (GBA)
- [A Espada Ardente](https://github.com/setor16ptbr/fire-emblem-a-espada-ardente-ptbr) (GBA)
- [As Pedras Sagradas](https://github.com/setor16ptbr/fire-emblem-as-pedras-sagradas-ptbr) (GBA)
- [Dragão das Sombras](https://github.com/setor16ptbr/fire-emblem-dragao-das-sombras-ptbr) (DS)
- [Novo Mistério do Emblema](https://github.com/setor16ptbr/fire-emblem-novo-misterio-do-emblema-ptbr) (DS)

O que existe no Fire Emblem Heroes, o único jogo da série com tradução oficial em
português do Brasil, segue quase sempre o nome dele. As decisões de tradução estão na
seção 5 do [LEIAME.txt](LEIAME.txt).

## Prints

| | | |
|:---:|:---:|:---:|
| ![Tela-título](docs/img/prints/01-titulo.png)<br>Tela-título | ![Diálogo](docs/img/prints/06-dialogo.png)<br>Diálogo | ![Batalha](docs/img/prints/09-batalha.png)<br>Batalha |
| ![Narração](docs/img/prints/04-narracao.png)<br>Narração | ![Genealogia divina](docs/img/prints/13-genealogia.png)<br>Genealogia divina | ![Previsão de combate](docs/img/prints/08-previsao.png)<br>Previsão de combate |
| ![Cronologia](docs/img/prints/03-cronologia.png)<br>Cronologia | ![Fala em batalha](docs/img/prints/10-fala-de-batalha.png)<br>Fala em batalha | ![Dados da unidade](docs/img/prints/12-perfil.png)<br>Dados da unidade |

Os 14 prints estão em [docs/img/prints](docs/img/prints).

## Como aplicar

Você precisa da ROM japonesa **Fire Emblem - Seisen no Keifu (Japan)**, sem header e sem
nenhum patch:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.sfc`, 4.194.304 bytes) | `DC0D8CF9` | `90f0bdeaf0151899f96281258fcb30899fbd0d44` |
| Traduzida v1.0 (8.388.608 bytes) | `B2673814` | `17c64582eacc6ccfe0ed71e2fb8ed9e953433a57` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. Uma ROM já traduzida, inclusive a do Lil' Nordion, **não**
serve. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic):** tradução e revisão do texto com japonês e inglês lado a lado;
  gráficos, ferramentas, montagem do patch e testes em emulador.
- **Direção e revisão humana (Epion, Setor 16):** decisões de nomes, tom e tratamento, e
  aprovação das correções nas falas.

## Créditos

**Setor 16**

- **Epion:** tradução, direção do projeto e revisão.

**Equipe do Lil' Nordion 1.01**, base do programa e de parte dos gráficos

- **LilinaGaming:** direção, tradução, gráficos e testes.
- **Miacis:** montagem, edição, inserção e gráficos.
- **NMC:** tradução, localização e testes.
- **ThePsyShyster:** tradução e localização.
- **Ultimage:** hacking e desmontagem do FE4.
- **Tchuu:** logo.

**Project Naga**, base do Lil' Nordion

- **BookOfHolsety:** roteiro em inglês.
- **DDSTranslation:** programa.

A fonte de diálogo do Lil' Nordion parte da EBMain, de **null**.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE), que não alcança
o que é da equipe do Lil' Nordion. Fire Emblem e todo o conteúdo do jogo pertencem aos
seus donos (Nintendo e Intelligent Systems). Esta é uma tradução de fã, sem fins
lucrativos e sem relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: Genealogy of the Holy War* (Super
Famicom, Japan only) by Setor 16, released as *Genealogia da Guerra Santa*. The script
was translated from Japanese. **The program and part of the graphics come from Lil'
Nordion 1.01**, the English translation by LilinaGaming, Miacis, NMC, ThePsyShyster,
Ultimage and Tchuu, itself based on Project Naga (BookOfHolsety and DDSTranslation).
Download the BPS patch from [Releases](../../releases/latest) and apply it to the clean,
unheadered Japanese ROM (CRC32 `DC0D8CF9`), not to a ROM already patched. Made with AI
assistance (Claude) under human direction and review. The game has not been played from start to finish with the patch yet. Three chapters were played on a New Nintendo 3DS, with no problems so far; almost all conversations and narration were opened one by one in an emulator. It has not been tested on a real Super Nintendo either. No ROM is included.
