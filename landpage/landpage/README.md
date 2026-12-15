# Landing page do Lume

Extraia o ZIP e abra `landpage/index.html` no navegador. Não é necessário instalar dependências ou compilar.

A pasta contém a página completa, estilos e animações no HTML, fotos locais, retratos da equipe, imagens do painel, fonte Sora, vídeos e os anexos dos botões de documentação. Os caminhos são relativos, então a pasta pode ser copiada para outro computador ou hospedagem estática.

Para usar um servidor local, execute nesta pasta:

```bash
python -m http.server 8766 --bind 127.0.0.1
```

Acesse http://127.0.0.1:8766/. Para abrir o tema claro, use http://127.0.0.1:8766/?tema=claro.

As fotos externas foram copiadas da Unsplash, mantendo os créditos: Righteous Gustavo (engenheira na refinaria) e Ana Lucia Videira (técnicos na indústria). A fonte Sora também está incluída localmente.

Os anexos em `docs/` são cópias de leitura da documentação vinculada pela página. O painel React e seus serviços pertencem ao repositório completo do Lume.
