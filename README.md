# Dark Studio AI — Free Edition

Aplicativo web/PWA para planejar e editar vídeos verticais no celular. Não utiliza backend próprio nem API paga. Os projetos ficam no armazenamento local do navegador.

## Recursos
- Projetos e backup JSON
- Estrutura local de roteiro e divisão automática em cenas
- Storyboard com duração, legenda e imagem por cena
- Importação local de imagens e narração
- Prévia vertical em canvas com movimentos (pêndulo, zoom e circular)
- Linha do tempo e legendas
- Renderização de vídeo via Canvas + MediaRecorder
- Conversão opcional para MP4 via FFmpeg.wasm (carregado de CDN na primeira utilização)
- PWA instalável e cache dos arquivos do app

## Publicar gratuitamente no GitHub Pages
1. Crie um repositório público no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
5. Aguarde a publicação e abra a URL fornecida pelo GitHub Pages no celular.
6. No Chrome Android, menu ⋮ → **Adicionar à tela inicial** ou **Instalar app**.

## Uso
- Crie um projeto e adicione o assunto e roteiro.
- Use “Criar estrutura” para gerar um esqueleto editável (não é IA generativa; não inventa fatos).
- “Dividir em cenas” organiza o texto em blocos.
- Importe imagens e áudio. Associe uma imagem a cada cena.
- Configure movimento, transição e legendas no Editor.
- Exporte. Para maior compatibilidade, comece com 720p / 24 FPS.

## Limitações honestas
- O app não gera imagens, voz ou roteiros com um modelo de IA. Ele organiza e edita conteúdo localmente, sem custo de API.
- A captura de áudio durante a renderização depende do suporte do navegador. O áudio importado é reproduzido e encaminhado à trilha quando permitido.
- A primeira conversão MP4 baixa FFmpeg.wasm de um CDN público; requer internet. O processamento ocorre no aparelho e pode consumir muita RAM/bateria. Se falhar, o app oferece o WebM capturado como alternativa.
- A qualidade, duração máxima e estabilidade dependem do aparelho e navegador. Mantenha a aba aberta durante a renderização.
- O armazenamento local do navegador pode ser limpo pelo sistema. Exporte backups JSON regularmente. O backup atual contém dados das mídias e pode ficar grande.
- GitHub Pages hospeda apenas os arquivos estáticos; não há processamento de vídeo no GitHub.

## Privacidade
Arquivos e projetos são armazenados localmente no navegador. Ao usar o recurso de conversão MP4, os arquivos de runtime do FFmpeg são baixados do CDN indicado no código. O aplicativo não envia mídia para um servidor próprio.

## Licença
MIT — adapte e modifique conforme necessário.
