# Como publicar (tarefa automatica do botao PUBLICAR NAS TVs)
Repo: emanoelmartins33-lgtm/tv-sir-mustache-feed, branch main.
1. getstate do painel tv-sir-mustache; gerar playlist.json formato APK.
2. Midia nova/alterada: exportar do painel, video -> MP4 H.264 Main 720x1280
   faststart, imagem -> JPG max 1080x1920 q82; base64 texto em media/<arquivo>.b64.
3. Push com conector GitHub push-files (UTF-8, max 16MiB/push): push 1
   playlist+version+README+imagens; depois 1 push por video; APK so em versao nova.
4. Verificar curl na URL raw (200 + publishedAt novo) e HEAD nas midias.
5. reportpublishresult no_ar ou erro com causa.
Limite real comprovado 17/12/2026: push_files retorna HTTP 413 com arquivo
.b64 acima de ~5,2MB (5,15MB passou, 5,87MB falhou), apesar do teto de
16MiB do snapshot. Video: recomprimir ate o .b64 ficar <=5,0MB
(binario <=~3,7MB; ex. H.264 Main 720x1280 CRF 28-32, maxrate 520-1100k
conforme duracao, AAC 48-64k, faststart) e 1 video por push.
PADRAO VERTICAL (17/12/2026, correcao final do Emanoel, foto confirma):
todas as TVs sao fisicamente VERTICAIS (em pe na parede) e o conteudo
fica na VERTICAL, em pe e inteiro (fit-center, sem esticar/deitar).
Toda playlist publicada leva orientation=vertical em todas as TVs.
Video novo: manter 720x1280 sem rotacao nos metadados (nao girar o arquivo).
LINKS NA TV (v16/2.5, 17/12/2026): item kind=instagram/youtube/vimeo/url
(ou qualquer src http que nao seja imagem/video direto) abre em WebView
tela cheia fit-center (reel 9:16 em pe e inteiro na TV vertical), tempo
= seconds do item ou padrao da TV, minimo 15s. Link nao baixa p/ cache:
publicar so o item na playlist.json, sem midia .b64. Reel do Instagram:
src https://www.instagram.com/reel/<codigo>/embed/ (app tenta autoplay
mudo; se a plataforma barrar, mostra a capa do embed).
INSTAGRAM = VIDEO INTEIRO (17/12/2026, Emanoel rejeitou embed/capa/botoes):
link de Instagram (reel/post) NUNCA vai como embed. Na publicacao, baixar
o video com ~/workspace/tools/yt-dlp (instalar de github yt-dlp releases se
sumir), converter crop-fill 720x1280 (scale increase + crop, setsar=1, sem
deformar, sem bordas laterais), H.264 Main faststart, .b64 <=5,0MB, e
publicar como kind=video media/reel-<codigo>.mp4.b64 igual aos outros.
Se o download falhar, reportar erro no painel em vez de publicar embed.
AUTOSTART (v17/2.6, 17/12/2026): app abre sozinho ao ligar a TV Box
(BOOT_COMPLETED/QUICKBOOT/LOCKED_BOOT + espera 4s + wake lock +
notificacao full-screen como plano B no Android 10+; reabre apos
atualizar o app via MY_PACKAGE_REPLACED). Se uma box nao abrir:
abrir o app 1x apos instalar (nunca "forcar parada") e liberar
"inicializacao automatica/autostart" p/ TV Sir Mustache nas
configuracoes da box, se existir essa opcao.
QUALIDADE DE VIDEO (17/12/2026, Emanoel achou ruinzinha e pediu melhorar):
padrao novo p/ todo video publicado: 2 passes libx264 preset slow, tune
film, profile Main L4.0, 720x1280 crop-fill lanczos + unsharp leve,
aq-mode=3, bitrate calculado p/ encher o limite (binario ~3,65MB,
.b64 ~4,9MB <=5,0MB), faststart. Audio AAC mono 48k (antes 128k stereo
roubava bitrate do video). FPS: 25 no maximo (fonte 30/60 reduz p/ 25;
video longo >45s pode ir p/ 20fps) antes de baixar qualidade visual.
Nunca recomprimir a partir de copia ja comprimida: usar fonte original
(upload do painel ou rebaixar o reel com yt-dlp). Arquivo novo ganha
sufixo de versao novo (v3, v4...) p/ TV baixar de novo sem cache velho.
ROTACAO (v18/2.7, 17/12/2026, Unidade III outra TV Box): alguns firmwares
IGNORAM portrait e entregam janela paisagem 1920x1080 -- conteudo deitava
na TV em pe. App gira o stage interno -90 automaticamente se a janela vier
paisagem (dimensoes trocadas); MENU > Girar tela alterna automatico/-90/+90
(persistido) se a TV estiver montada pro outro lado. TVs que ja entregam
retrato nao mudam nada.

ARTES 9:16 (17/12/2026, Emanoel): toda arte da playlist e vertical compridinha 1080x1920 tela cheia estilo Instagram Stories, sem arte quadrada/4:5 com bordas. Arte quadrada que subir: refazer/estender p/ 9:16 mantendo logo/identidade/textos exatos antes de publicar (ex.: Indicou Ganhou e Corte Ilimitado refeitas 17/12).
