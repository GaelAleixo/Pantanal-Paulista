# Pantanal Paulista

Site oficial da **Região Turística Pantanal Paulista**, que reúne 14 municípios do noroeste paulista. Apresenta o território, seus atrativos naturais, eventos, pesca esportiva, esportes náuticos e oportunidades para empresas.

**Site no ar:** <https://gaelaleixo.github.io/Pantanal-Paulista/>

Projeto de Extensão **"Soluções Web para o Mercado Real"**, do IFSP Birigui.

---

## Sumário

- [Páginas](#páginas)
- [Recursos](#recursos)
- [Municípios](#municípios)
- [Eventos](#eventos)
- [Documentação](#documentação)
- [Tecnologias](#tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Publicação](#publicação)
- [Configuração](#configuração)
- [Executar localmente](#executar-localmente)
- [Identidade visual](#identidade-visual)
- [Acessibilidade e segurança](#acessibilidade-e-segurança)

---

## Páginas

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Início | `index.html` | Banner em carrossel, apresentação da região e atalhos para as demais páginas. |
| Descubra | `paginas/descubra.html` | Vídeo, mapa interativo, planejamento da visita, os 14 municípios, natureza e carrossel de espécies. |
| Experiências e Eventos | `paginas/experiencias.html` | Eventos e destaques com filtros por categoria e botão para divulgar um evento. |
| Circuito de Pesca Esportiva | `paginas/pesca.html` | Informações e fotos sobre a pesca esportiva. |
| Esportes Náuticos | `paginas/esportes-nauticos.html` | Informações e fotos sobre os esportes náuticos. |
| Para Empresas | `paginas/empresas.html` | Parcerias, investimento e formulário "Fale com o nosso time". |

## Recursos

- **Mapa interativo** (Google Maps) com um pin para cada município. Ao selecionar um pin ou o botão da cidade, o mapa centraliza e abre um balão com o atalho "Saiba mais" para o texto do município. Se o mapa não carregar, entra um mapa simples de apoio e os botões continuam funcionando.
- **Planeje sua visita:** o visitante escolhe o município e abre uma busca no Google Maps por **onde ficar** (hospedagem) ou **onde comer** (restaurantes), sempre com resultados atualizados.
- **Municípios:** cartões com foto, dados e botão "Ver no Google Maps". A lista pode ser recolhida e expandida.
- **Natureza e espécies:** seção sobre a biodiversidade, com carrossel de espécies da fauna e da flora.
- **Vídeo** institucional na página Descubra, com link alternativo para o YouTube.
- **Eventos e Destaques:** lista que combina o que vem da planilha de aprovação com atividades fixas, filtrável por categoria.
- **Divulgar um evento:** botão que leva a um formulário do Google. Os eventos só aparecem depois de aprovados.
- **Fale com o nosso time:** formulário de contato para empresas, com envio por e-mail.
- **Layout responsivo:** menu para celular, cartões em uma coluna em telas pequenas e rodapé adaptável.

## Municípios

Andradina, Bento de Abreu, Castilho, Guaraçaí, Ilha Solteira, Itapura, Lavínia, Mirandópolis, Murutinga do Sul, Pereira Barreto, Rubiácea, Sud Mennucci, Suzanápolis e Valparaíso.

As fotos ficam em `Imagens Cidades/`. As coordenadas do mapa e as buscas de hospedagem e restaurantes estão em `paginas/descubra.js`.

## Eventos

Os eventos com data são cadastrados por um **Google Forms**, caem em uma **Planilha Google** e só aparecem no site quando a coluna **Aprovado** recebe "Sim". Fluxo:

1. Quem organiza o evento preenche o formulário (botão "Divulgar um evento").
2. A resposta chega à planilha. A equipe revisa e marca **Aprovado = Sim**.
3. A cada publicação, um script (`.github/scripts/gerar_eventos.py`) lê a planilha, mantém apenas os eventos **aprovados e com data futura**, limpa os textos e gera `paginas/eventos.json`.
4. A página de Experiências lista esses eventos e remove automaticamente os que já passaram.

Detalhes:

- A exclusão por data é **automática**: passada a data final, o evento deixa de ser exibido.
- Categorias com filtro: **Feiras**, **Festivais Gastronômicos** e **Cursos**. Outras categorias aparecem em "Todos".
- O endereço da planilha **não é exposto** no site: ele fica em um segredo do GitHub e só o script o utiliza.
- No HTML ficam apenas atividades permanentes, sem data (por exemplo, a Feira da Lua, às quartas-feiras).

Colunas esperadas na planilha: `Carimbo de data/hora`, `Nome do Evento`, `Categoria`, `Data de início`, `Data de término`, `Local`, `Descrição do evento`, `Link para mais informações`, `Aprovado`.

## Documentação

Dois manuais acompanham o projeto e foram entregues à empresa:

- **Manual de Atualização do Site** (Google Docs): guia passo a passo para a pessoa responsável por manter o site, mesmo sem saber programar. Cobre contas e acessos, edição pelo navegador, receitas (aprovar eventos, editar textos de municípios, trocar fotos, incluir ou remover município, vídeo, menu e rodapé, buscas de hospedagem e restaurantes, formulários), chaves e integrações, publicação automática, rotina de manutenção, solução de problemas, segurança e privacidade, glossário e anexos com modelos de código, checklists e endereços.
- **[Manual de Marca (PDF)](docs/Manual-de-Marca-Pantanal-Paulista.pdf)** (também em Google Slides): identidade visual do site, com logo e favicon, paleta de cores e contrastes, tipografia, layout e espaçamento, iconografia, componentes, voz e conteúdo, imagens e acessibilidade.

O Manual de Marca está na pasta [`docs/`](docs/). O Manual de Atualização fica no Google Drive do projeto, compartilhado com a empresa; para consultar, solicite o link à equipe responsável.

## Tecnologias

- **HTML5, CSS3 e JavaScript** puro, sem frameworks e sem etapa de build.
- **Google Maps JavaScript API** (marcadores avançados e janelas de informação).
- **Google Forms e Planilhas Google** para o cadastro e a aprovação de eventos.
- **Formspree** para o formulário de contato.
- **Lucide** (ícones) e fontes do sistema (Georgia; Arial apenas na página Para Empresas).
- **Python 3** para gerar a lista de eventos na publicação.
- **GitHub Actions** e **GitHub Pages** para a publicação.
- **Dependabot** para manter as ações do GitHub atualizadas.

## Estrutura do repositório

```
.
├── index.html                  Página inicial
├── index.js                    Carrossel do banner
├── style_index.css             Estilos da página inicial
├── paginas/
│   ├── descubra.html           Mapa, municípios, natureza e espécies
│   ├── experiencias.html       Eventos e destaques
│   ├── pesca.html              Circuito de pesca esportiva
│   ├── esportes-nauticos.html  Esportes náuticos
│   ├── empresas.html           Para empresas e contato
│   ├── descubra.js             Mapa, buscas e municípios
│   ├── experiencias.js         Filtros e lista de eventos
│   ├── empresas.js             Comportamento da página Para Empresas
│   ├── menu.js / menu.css      Menu do cabeçalho
│   ├── seguranca.js            Proteções de navegação
│   ├── style_*.css             Estilos de cada página
│   ├── config.example.js       Modelo da configuração local
│   └── img/                    Imagens das páginas internas
├── img/                        Banners, natureza, espécies, logo e favicon
├── Imagens Cidades/            Foto de cada município
└── .github/
    ├── workflows/pages.yml     Publicação automática
    ├── scripts/gerar_eventos.py  Gera a lista de eventos aprovados
    └── dependabot.yml          Atualização das ações do GitHub
```

Arquivos gerados na publicação e **não versionados**: `paginas/config.js` e `paginas/eventos.json`.

## Publicação

O site é publicado no **GitHub Pages** pelo fluxo **"Publicar site (GitHub Pages)"** (`.github/workflows/pages.yml`), que roda:

- a cada **commit na branch `main`**;
- de forma **agendada** (a cada hora, em tese; na prática, algumas vezes ao dia), o que mantém os eventos aprovados atualizados;
- **manualmente**, em **Actions → Publicar site (GitHub Pages) → Run workflow**.

Em cada execução, o fluxo:

1. cria `paginas/config.js` com os dados de configuração, a partir dos segredos;
2. gera `paginas/eventos.json` com os eventos aprovados;
3. adiciona um código de versão aos arquivos de estilo e script, para os navegadores não usarem cópias antigas;
4. remove arquivos internos (`.git`, `.github`, `config.example.js`, `.gitignore`);
5. publica o resultado.

## Configuração

Nenhuma chave ou endereço privado fica no código. Os valores abaixo são cadastrados em **Settings → Secrets and variables → Actions** do repositório:

| Nome | Tipo | Uso |
| --- | --- | --- |
| `GOOGLE_MAPS_API_KEY` | Secret | Chave da Maps JavaScript API. Deve ser restrita ao endereço do site e a essa API. |
| `EVENTOS_FORM_URL` | Secret | Endereço do Google Forms usado no botão "Divulgar um evento". |
| `EVENTOS_CSV_URL` | Secret | Endereço CSV da planilha de respostas, publicada na web. |
| `GOOGLE_MAPS_MAP_ID` | Variable (opcional) | ID de mapa para estilização. Sem ele, o mapa usa o padrão. |

Em **Settings → Pages**, a fonte de publicação deve ser **GitHub Actions**.

Sem a chave do Maps, a página Descubra exibe um mapa simples de apoio. Sem o formulário, o botão "Divulgar um evento" fica oculto.

## Executar localmente

O site é estático. Para visualizar no computador:

```bash
python -m http.server 8000
```

Abra <http://localhost:8000/>. Para ver o mapa com os pins, copie `paginas/config.example.js` para `paginas/config.js` e preencha a chave (esse arquivo é ignorado pelo Git). Sem `eventos.json`, a página de Experiências mostra apenas as atividades fixas.

## Identidade visual

| Elemento | Valor |
| --- | --- |
| Verde-pantanal (cor da marca) | `#1B4332` |
| Verde-profundo | `#143024` |
| Creme | `#F5F1E8` |
| Texto | `#222222` e `#4B5563` |
| Tipografia | Georgia (Arial apenas na página Para Empresas) |
| Logo | `img/logo-black.png` (fundos claros) e `img/logo-white.png` (fundos escuros) |

As regras completas estão no **Manual de Marca**.

## Acessibilidade e segurança

- Textos alternativos nas imagens, foco visível e contrastes verificados.
- Política de segurança de conteúdo (CSP) em cada página, que limita de onde o site carrega scripts, estilos, mapas e formulários.
- Links externos com `rel="noopener"` e iframes com restrições de execução.
- Formulário de contato com campo oculto contra robôs e limites de tamanho nos campos.
- Texto dos eventos exibido sempre como **texto simples** (sem HTML), e links aceitos apenas com `http` ou `https`.
- Segredos fora do repositório; ações do GitHub fixadas por código de versão.

---

**Contato:** contato@pantanalpaulista.tur.br · [Instagram @rtpantanal](https://www.instagram.com/rtpantanal/)
