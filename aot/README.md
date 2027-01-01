# Attack on Titan — Eren • Atualizações TZR

Site de atualizações do jogo do Francês (celular + TV Android).

- Página: `index.html` (mostra a versão atual e o botão de baixar)
- Manifesto que o jogo lê: `update.json`
  https://raw.githubusercontent.com/diashenrique795-web/Teste/main/aot/update.json
- APK hospedado no Google Drive do Francês (link público de leitura,
  mesmo arquivo sempre — conteúdo substituído a cada versão).

## Como o jogo atualiza
Ao abrir, o jogo lê o `update.json`. Se o `versionCode` de lá for maior
que o instalado, aparece **ATUALIZAR** no menu. Tocando, ele baixa o APK
dentro do jogo (barra de progresso, confere o SHA-256) e abre o instalador
do Android. Instala por cima: moedas, aprimoramentos, HUD e esquadrão ficam.
Na primeira vez o Android pede permissão pra instalar pelo jogo.

## Publicar uma versão nova
```
tools/publish_update.sh "notas da versão"
```
Isso: substitui o APK no Drive (mesmo link), gera o `update.json` novo
(versionCode/versionName do AndroidManifest, tamanho, SHA-256) e sobe
`aot/update.json` + `aot/index.html` pra este repositório.
