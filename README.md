# Projeto Lume

Landing page estática do Lume, com imagens, vídeos, fonte Sora e animações incluídos no repositório. Não precisa de instalação ou compilação.

Site: **https://anacelia1827.github.io/Projeto-Lume/**

## GitHub Pages

Em **Settings → Pages → Build and deployment**, use:

- **Source:** Deploy from a branch.
- **Branch:** `main`.
- **Folder:** `/ (root)`.

O `index.html` fica na raiz. O arquivo `.nojekyll` permite publicar os arquivos estáticos diretamente. Novos commits na `main` atualizam o site automaticamente.

Todos os caminhos dos recursos são relativos e funcionam no endereço `/Projeto-Lume/`, inclusive as páginas em `docs/`. O modo claro é o padrão. Use o botão de tema ou acrescente `?tema=escuro` ao endereço para abrir o modo escuro.

## Abrir localmente

Abra `index.html` no navegador ou execute na raiz:

```bash
python -m http.server 8766 --bind 127.0.0.1
```

Acesse http://127.0.0.1:8766/.

## Arquivos

- `index.html`: página, estilos e animações.
- `img/`: fotos, retratos da equipe e imagens do painel.
- `fonts/`: fonte Sora local.
- `media/`: vídeos.
- `docs/`: documentação do painel e recomendações do projeto.

Créditos das fotos: Righteous Gustavo e Ana Lucia Videira / Unsplash. Os anexos são cópias de leitura; a aplicação do painel e seus serviços pertencem ao repositório completo do projeto.
