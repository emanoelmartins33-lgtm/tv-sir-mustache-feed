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
RADIO SIR MUSTACHE (17/12/2026, pedido do Emanoel): radio sincronizada
dentro do painel tv-sir-mustache (aba Radio), nao na TV, nao Spotify.
Grade fixa em radio/radio.json (anchorUtc 2026-12-18T03:00:00Z =
18/12 00:00 America/Sao_Paulo, loop 4586,203s = 76,4min, 24 musicas
blues/jazz/rock leve 80/90/pop-rock em ingles/instrumental, licenca PD/CC, +
4 slots de vinheta com fundo musical: assinatura 2x, Barato do Dia 1x,
geral rotativa 1x, ~a cada 18min). Audios MP3 em radio/*.mp3.b64
(base64 texto, mesmo canal das TVs, cada .b64 <=5,0MB).
Sincronia: posicao=(agora-anchor) mod loopSec; player baixa o .b64 do
slot atual, decodifica p/ Blob e da play seekado no offset; unidade que
abre tarde entra no ponto que ja toca. Vinheta Barato: variante pelo dia
da semana America/Sao_Paulo no inicio do slot (seg Cone Hindu 60->30;
ter Sobrancelha na Cera 35->25; qua Limpeza de Pele Profunda 50->25;
qui Combo Depilacao Nariz e Orelha 50->35; sex Relaxamento 80->50;
sab/dom generica). Vinheta geral rotaciona por loop-index. Assinatura:
400 assinantes, corte ilimitado, planos a partir de R$89,99/mes, assina
numa unidade e corta nas 3.
Trocar/adicionar musica ou vinheta: preparar MP3 normalizado ~-16 LUFS,
medir duracao exata (ffprobe), gerar radio/<arquivo>.mp3.b64, ajustar
slots/duracoes/loopSec no radio/radio.json (manter anchor), push em
lotes <=~12MB (limite 16MiB/push, 413 acima de ~5,2MB/arquivo),
verificar raw. Creditos CC BY/BY-SA ficam no radio.json (attribution)
e devem aparecer no painel. Fontes locais: ~/workspace/radio-sir-mustache/
(musicas/ + vinhetas/ + manifests).
ARTES PEQUENAS REMOVIDAS (17/12/2026, Emanoel: "as artes que estao
pequenas pode tirar, deixa so as que voce arrumou"): Assinatura 4:5
(media 1 bundled assinatura.webp) e Indicou Ganhou quadrada (media 11
blob PNG 1254x1254) foram APAGADAS da biblioteca do painel. No lugar,
media 21 = Assinatura Club Mustache 1080x1920 e media 22 = Indicou,
Ganhou! 50% OFF 1080x1920, nas 3 TVs nas posicoes originais (assinatura
primeira, indicou apos Barato sexta), selecao por TV intacta
(TV1 13, TV2 15, TV3 15 itens). Playlist publicada aponta pras
compridinhas media/assinatura-9x16-v2.jpg.b64 e
media/media-11-9x16-v2.jpg.b64; proxima publicacao pelo painel exporta
media 21/22 (tambem 9:16) -- nunca voltar pras versoes pequenas.

Ajuste 17/12/2026 noite: rock pesado fora (Big Rock, Cut and Run,
Exhilarate, Volatile Reaction, Dirt Rhodes, Intractable) -> rock leve
estilo anos 80/90 em ingles/instrumental (Cool Rock, Wallpaper,
RetroFuture Clean, Montauk Point, Walking Along, Crinoline Dreams,
Kevin MacLeod CC BY 4.0). Genero na grade: 'rock leve 80/90'.

VINHETAS ANIMADAS (17/12/2026, Emanoel aprovou e pediu voz mais animada):
todas as 11 vinhetas regravadas com locutor mais energetico (velocidade
110), mesmo texto, fundo funk/jazz animado com ducking, duracao EXATA
igual a anterior (grade/loop/anchor inalterados). Arquivos novos
radio/vinheta-*-animada.mp3.b64; radio.json version 3 aponta pra eles.
Fontes locais em ~/workspace/radio-sir-mustache/vinhetas/*-animada.mp3.

VINHETAS PRONUNCIA (17/12/2026, Emanoel: pronuncia saiu errada, quer bem
certinho "Radio Sir Mustache"): todas as 11 vinhetas regravadas com a
mesma voz animada (velocidade 110), mesmos textos e duracao de slot
(grade/loop/anchor inalterados), fundo funk/jazz animado com ducking.
Correcao: no texto enviado ao TTS, "Sir Mustache" vai grafado foneticamente
"Sâr Mâstéchi" pra voz falar o nome certinho e separado; texto exibido/
manifest continua "Sir Mustache". Arquivos novos
radio/vinheta-*-pronuncia.mp3.b64; radio.json version 4 aponta pra eles.
Fontes locais em ~/workspace/radio-sir-mustache/vinhetas/*-pronuncia.mp3.

TRANSICAO DIRETA VINHETA->MUSICA (17/12/2026, Emanoel: acabou a voz ja
troca pra musica, sem tempo parado/silencio): slots de vinheta encurtados
pra maior variante do grupo (assinatura 16,591s; Barato 10,409s; geral
11,5s; loop 4579,472s, anchor mantido, sincronia igual). Todo arquivo de
vinheta agora dura exatamente o slot: intro 0,25s, voz, e ao acabar a voz
o fundo funk/jazz sobe em volume cheio ate emendar na proxima musica --
nenhum silencio entre vinheta e musica (conferido silencedetect -45dB).
Arquivos radio/vinheta-*-pronuncia-direta.mp3.b64; radio.json version 5.

VINHETAS NOME CERTO (17/12/2026, Emanoel: nome ainda errado, quer bem
certinho "Sir Mustache"): grafia fonetica na voz pt-BR nao resolveu.
Nova tecnica: frase em pt-BR (locutor animado, velocidade 110; assinatura
118, quinta 120, identificacao 128 p/ caber no slot) com o nome EMENDADO
de TTS em INGLES ("Sir Mustache!", language en, velocidade 105-115) da
MESMA voz-base (vdc_12430 pt-BR + en americano) p/ casar timbre, crossfade
35ms, nivel casado. Fundo jazz (Jazz Brunch) com ducking sidechain, voz
entra 0,25s, fundo sobe ao fim da voz e emenda na musica, sem silencio
(silencedetect -45dB), -16 LUFS, TP ~-2,1. Duracao EXATA dos slots
(assinatura 16,591s; Barato 10,409s; geral 11,5s; grade/loop/anchor
inalterados). Arquivos radio/vinheta-*-nome-certo.mp3.b64; radio.json
version 6. Amostras de teste p/ aprovacao dele (nao publicadas):
~/workspace/radio-sir-mustache/vinhetas/teste-pronuncia-*.mp3
(a emenda mesma voz = escolhida; b emenda voz en animada; c grafia
"Sar Mastech"; d grafia "Ser Masteche"). Script:
vinhetas/build-nome-certo.py. Aprovacao final e do Emanoel ouvindo.

QUALIDADE MUSICAS HQ (17/12/2026, Emanoel: musicas antigas pareciam
vitrola, qualidade ruim): causa dupla -- as 24 musicas estavam a
80kbps MP3 (Walking Along 93kbps) e 4 eram gravacoes PD 1918-1925 de
78rpm (chiado/mono). radio.json version 7 (sobre a v6 das vinhetas
nome-certo, sem reverter vinheta nenhuma; anchor mantido, playlist TV
intacta): TODAS as gravacoes pre-1950/78rpm fora da grade, substituidas
por Kevin MacLeod CC BY 4.0 modernos -- Slow Burn (blues, inteira
228,78s), Bass Walker (jazz, inteira 161,544s), Fretless (blues,
original 336,1s cortado p/ 210,9s fade-out 4s), George Street Shuffle
(jazz, original 268,3s cortado p/ 178,6s fade-out 4s). Loop novo
4588,396s (so as 2 faixas inteiras mudaram duracao de slot; demais
slots e vinhetas identicos). As 20 mantidas foram REBAIXADAS das fontes
originais (incompetech/archive.org direto; originais 128-327kbps,
nunca re-encodar da copia 80kbps; onde o original era mais longo que o
slot, corte na duracao do slot com fade-out 3s, como ja era) e todas
re-encodadas MP3 stereo 44,1k ABR calculado p/ encher o canal
(binario ~3,4-3,65MB, .b64 <=4,87MB, teto 192kbps; medido
110-191kbps conforme duracao -- faixa longa nao cabe 320kbps no teto
de 5,0MB do .b64), loudnorm 2 passes medido ~-16 LUFS
(-16,5 a -15,8 medido). Arquivos novos radio/*-hq.mp3.b64 (sufixo
anti-cache); os antigos ficam no repo sem uso. Fontes originais em
~/workspace/radio-sir-mustache/fontes-originais-hq/, HQ em musicas-hq/
(+ encode-report.json), script encode-hq.py, manifest atualizado.
Hits comerciais continuam fora: sem licenca p/ hospedar.

VINHETAS ANIMADA-DIRETA (17/12/2026 noite, Emanoel aprovou com fogo a
vinheta-01-assinatura-animada.mp3 -- aquela voz/pronuncia estava boa;
emenda nome-certo e grafias foneticas foram rejeitadas): as 11 vinhetas
voltam a ser o audio EXATO *-animada (locutor animado pt-BR velocidade
110, texto puro "Sir Mustache", fundo funk/jazz com ducking), so com a
duracao ajustada ao slot atual (assinatura 16,591s; Barato 10,409s;
geral 11,5s) via atempo sem mudar pitch, groove final emendado nas
curtas, nenhum silencio >=0,4s (silencedetect -45dB), -16 LUFS.
Arquivos radio/vinheta-*-animada-direta.mp3.b64; radio.json version 8,
loop/anchor/sincronia inalterados. Script:
~/workspace/radio-sir-mustache/vinhetas/build-animada-direta.py.
Nao voltar pra emenda/grafia fonetica sem ele pedir.

VINHETA IDENTIFICACAO NOME APROVADO (17/12/2026 noite, Emanoel: identificacao
ficou errada, assinatura animada ficou correta): SO a identificacao foi
corrigida -- trecho "Sir Mustache" emendado do audio aprovado
vinheta-01-assinatura-animada-direta.mp3 (2.50-3.32s) nas duas ocorrencias
da identificacao (1.76-2.58s com +2dB e 9.72-10.58s esticado 0.82->0.86s),
crossfade 60ms, mesma voz animada/fundo funk/jazz, slot exato 11.5s, nenhum
silencio >=0.4s, -15,9 LUFS. Arquivo
radio/vinheta-06-identificacao-nome-aprovado.mp3.b64; radio.json version 9,
loop/anchor/sincronia inalterados. Script:
~/workspace/radio-sir-mustache/vinhetas/build-identificacao-nome-aprovado.py.
Conferencia das outras vinhetas vs assinatura aprovada (transcricao whisper
word-timestamps): boas-vindas, quinta e sexta leem "Sir Mustache" igual a
assinatura; produtos nao fala o nome; generica e agendamento leem "Ser
Mustache", segunda "Sermostash", terca "Surmustache", quarta "Sermoustache"
-- suspeitas, NAO alteradas (ele pediu so a identificacao); aguardar ele
ouvir/aprovar corrigir essas com a mesma emenda.

PADRAO NOME APROVADO NAS VINHETAS (17/12/2026 noite, Emanoel aprovou a
identificacao corrigida: "Isso mantem esse padrao"): PADRAO PERMANENTE --
toda vinheta que fala o nome usa o trecho "Sir Mustache" emendado do audio
aprovado vinheta-01-assinatura-animada-direta.mp3 (2.50-3.32s), crossfade
60ms, ganho casado pelo RMS do trecho original, mesma voz animada/fundo
funk/jazz, slot exato, nenhum silencio >=0.4s (sem pausa vinheta->musica),
~-15.9 LUFS. Nunca grafia fonetica nem emenda em ingles (rejeitadas).
Aplicado tambem nas 5 suspeitas: Barato generica (nome 0.90-1.80s),
agendamento (3.92-4.94s), segunda (2.30-3.26s), terca (2.16-3.06s),
quarta (1.98-2.80s) -- tempos whisper word-timestamps. Arquivos
radio/vinheta-*-nome-aprovado.mp3.b64; radio.json version 10,
loop/anchor/sincronia inalterados. Script:
~/workspace/radio-sir-mustache/vinhetas/build-padrao-nome-aprovado.py.
Transcricao de conferencia: agendamento/segunda/quarta leem "Sir Mustache";
generica "Sarmustache" e terca "Ser Mustache" no whisper (mesmo trecho
aprovado emendado; variacao do transcritor). Aprovacao final e do Emanoel
ouvindo.

RADIO V11 JAZZ/BLUES ANIMADOS + GROOVE (18/12/2026, Emanoel: jazz/blues
monotonos fora, animados 2000+, blues com hip hop e pegada Michael
Jackson): MJ original NAO entra (comercial sem licenca). Saem Slow Burn,
Bass Walker, Fretless, Porch Blues, Jazz Brunch, Guts and Bourbon,
Covert Affair, Backbay Lounge, Blue Sizzle, Five Card Shuffle. Entram
CC BY 4.0 Kevin MacLeod: Happy Happy Game Show (2016), Hustle (2011),
Whiskey on the Mississippi (2010), OctoBlues (2015, corte fade 210s),
Rocket Power (2016, blues groove/hip hop, funky drum machines),
Rollin at 5 (2014), Deuces (2017), Mining by Moonlight (2012),
Faster Does It (2011), Sidewalk Shade (2012) e, na pegada MJ,
Funky Chunk (2015, corte fade 210s) + Aces High (2010) funk/pop groove.
Mantidas George Street Shuffle e Boogie Party (animadas); rock leve
80/90, pop-rock e vinhetas aprovadas inalterados. Grade v11, 26 musicas
+ 4 slots vinheta, loop 5007,919s (83,5min), anchor inalterado
2026-12-18T03:00:00Z. HQ loudnorm ~-16 LUFS, .b64 <=5,0MB.
Pagina separada radio-sir-mustache tem grade/audios embutidos: atualizar
e republicar (share) a cada troca de grade; painel tv-sir-mustache idem
creditos. Tentativa Ketsa/Who da Illest (jazz hip hop CC BY FMA) nao
entrou: download FMA exigiu login; ficou o groove legal mais proximo.
