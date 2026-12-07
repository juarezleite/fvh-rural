# FVH Rural — PWA

Aplicativo web instalável para planejar produção de forragem verde hidropônica.

## Arquivos
- `index.html`: aplicativo e cálculos.
- `manifest.webmanifest`: configura a instalação como aplicativo.
- `sw.js`: cache para funcionamento offline após o primeiro acesso.
- `icons/`: ícones da aplicação.

## Publicar no GitHub Pages
1. Entre no repositório `fvh-rural`.
2. Envie **todo o conteúdo desta pasta**, mantendo a pasta `icons`.
3. Em **Settings → Pages**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
5. Aguarde a publicação. O endereço normalmente será `https://SEU-USUARIO.github.io/fvh-rural/`.

## Instalar no Android
1. Abra o endereço publicado no Chrome.
2. Aguarde carregar uma vez com internet.
3. Abra o menu ⋮ e escolha **Instalar app** ou **Adicionar à tela inicial**.

## Observações
- Os dados são guardados localmente no navegador/dispositivo por `localStorage`.
- Limpar os dados do navegador pode apagar os dados do aplicativo. Use **Exportar resumo CSV** para guardar os cálculos.
- O funcionamento offline começa depois que os arquivos forem carregados e armazenados em cache.
- Os consumos por animal, rendimento, água, bandejas e custos são editáveis. Os valores iniciais foram recuperados da planilha FVH e devem ser ajustados à realidade da propriedade.
- O cálculo é de dimensionamento, não substitui orientação nutricional/zootécnica.
