# Como publicar (tarefa automatica do botao PUBLICAR NAS TVs)
Repo: emanoelmartins33-lgtm/tv-sir-mustache-feed, branch main.
1. getstate do painel tv-sir-mustache; gerar playlist.json formato APK.
2. Midia nova/alterada: exportar do painel, video -> MP4 H.264 Main 720x1280
   faststart, imagem -> JPG max 1080x1920 q82; base64 texto em media/<arquivo>.b64.
3. Push com conector GitHub push-files (UTF-8, max 16MiB/push): push 1
   playlist+version+README+imagens; depois 1 push por video; APK so em versao nova.
4. Verificar curl na URL raw (200 + publishedAt novo) e HEAD nas midias.
5. reportpublishresult no_ar ou erro com causa.
