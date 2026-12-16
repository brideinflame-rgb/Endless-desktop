# Endless Desktop

*(Português do Brasil logo abaixo / Brazilian Portuguese below)*

![The endless desktop: windows in an endless row, and the overview](https://raw.githubusercontent.com/brideinflame-rgb/Adaptive-Windows/main/screenshot/endless-desktop.gif)

![The settings panel](https://raw.githubusercontent.com/brideinflame-rgb/Adaptive-Windows/main/screenshot/settings-panel.gif)

## English

Four tools in one mod. Each one works on its own and can be turned on or off:

| Part | Like | What it does |
|---|---|---|
| **Automatic grid** | Komorebi | Windows arrange themselves on each monitor, with fluid animations |
| **Endless desktop** | niri | The primary monitor becomes a window into a huge ultrawide desktop made of screen-sized segments |
| **Focus border** | Tacky Borders | A colored, optionally animated border around the active window |
| **Mouse** | AltSnap | Alt + drag to move or resize any window, plus a radial menu for the grid |

![The automatic grid and the focus border](https://raw.githubusercontent.com/brideinflame-rgb/Adaptive-Windows/main/screenshot/overview.gif)

It runs in its own `windhawk.exe` process (a Windhawk tool mod), not inside Explorer, so a problem in
it cannot take down the taskbar.

### Settings panel

Every setting is in a panel of its own, applied live. Open it with:

- the **tray icon** (right-click it to turn the four parts on or off),
- **Win + Ctrl + Alt + S**,
- the **gear** in the top right corner of the overview.

The panel is in English, Portuguese, Spanish, French, German, Italian and Simplified Chinese
(*General → Language*, or the same as Windows). Settings that don't apply to your current choices turn gray and say why. *Backup and defaults* saves
everything to a file and brings it back, has a *Help* page that explains every setting in plain words,
and can open empty test windows to try the mod without touching your real ones. The same settings are also in Windhawk; what you change in
the panel sits on top of them, and changing a setting in Windhawk later makes Windhawk's value count
again.

### Endless desktop

- Every segment has **its own grid and layout** (Win + Ctrl + G changes the one in view).
- **Segments can be narrower than the screen** (three quarters, two thirds, half, a third): you then see
  more than one at a time, and new windows go to the one under the mouse.
- **Smooth scrolling:** set *Scrolling stops* to a window's edge or wherever it stops, and the wheel moves
  the view continuously, the window at the edge sliding out little by little.
  The desktop then becomes an endless row of columns: new windows go to the end of the row, and in the
  overview the arrows pick windows, **Shift + arrows** move the picked one along the row, **Shift + Home/End**
  send it to the start or the end, and dragging a window drops it exactly between two others.
  Like in niri, a column can hold several windows: **Win+Ctrl+Shift + ←/→** put the window into the
  neighboring column or take it out of its column, **↑/↓** move it up or down in it, and in the overview
  dropping a window on the middle of another stacks them.
- **New windows** open in the segment on screen; there is always an empty segment at the end. By default
  they open on the monitor with the mouse (*Grid → New windows open*), even if the app (like Chrome)
  would put them next to its last window.
- **Maximizing** a window gives it a segment of its own, right after the current one. With smooth
  scrolling it goes to the end of the row instead (the others close the gap), whichever way it was
  maximized.
- With smooth scrolling, **the last window of the row follows the view**: it fills up to the right edge
  of the screen, gets smaller step by step (whole screen, ⅔, ⅓…) as you scroll back, and grows again as
  you come back to it. Clicking its taskbar icon takes you to it at full width.
- **Two or three columns:** *Grid → Layout* has *Two columns side by side* (half the screen each) and
  *Three columns side by side* (a third each).
- **Minimized windows come back** in the segment on screen.
- **Overview:** hold **Win + Ctrl + Alt** and tap **← / →**: the screen zooms out and shows every
  segment. Release the keys to dive into the chosen one.
- **Organize:** **Win + Ctrl + Alt + ↑** opens the overview locked: drag windows between segments,
  **G** changes a segment's layout, **Enter** dives in, **Esc** goes back.
- **Alt+Tab** takes you to the window's segment; a window outside the grid comes into the segment on
  screen.

Segments live on the primary monitor; the other monitors keep a normal grid. When the mod is turned
off, every window comes back.

### Shortcuts

| Shortcut | Action |
|---|---|
| Win + Ctrl + Alt + S | Settings panel |
| Win + Ctrl + Alt + ← / → | Overview / previous or next segment |
| Win + Ctrl + Alt + ↑ | Overview to organize |
| Win + Ctrl + Alt + Shift + ← / → | Send the window to the previous / next segment |
| Win + Ctrl + Alt + Home | Back to the first segment |
| Shift + wheel, touchpad, middle button drag | Slide the desktop |
| Win + Ctrl + G | Change the layout |
| Win + Ctrl + T | Take the window out of the grid / put it back |
| Win + Alt + F | One window at a time |
| Win + Alt + arrows | Swap the window with its neighbor (smooth scrolling: ←/→ move its column, ↑/↓ change its width) |
| Win + Ctrl + Shift + arrows | Smooth scrolling: ←/→ put the window into the next column or take it out, ↑/↓ move it within the column |
| Win + Alt + Home | Rearrange everything |
| Win + Ctrl + Alt + Shift + 1 / 2 / 3 | Save the current arrangement |
| Win + Ctrl + Alt + 1 / 2 / 3 | Bring a saved arrangement back |
| Win + Ctrl + Alt + P | Presentation mode: the view stays where it is |

All of them can be changed in the panel (click one and press the new keys). If a combination is already
registered by Windows or by another program (Win + Alt + ↑, for example), the mod takes it over while it
runs, and the Windhawk log lists which ones. Win + Ctrl + T is also PowerToys' *Always On Top* shortcut;
change one of them if you use both.

### Good to know

- Six animation styles (Fluid, Smooth, Quick, Glide, Soft bounce, none); only Soft bounce goes past the spot.
- Works with **MacOS Minimize Animation** and **Windows Animations**: the genie lands right where the
  window will be.
- Each app's minimum size is respected; if a layout doesn't fit, the automatic one is used.
- Drag a window edge to resize it in the grid; drop a window on another to swap them.
- **Arrangements:** save up to three (coding, research, admin…) and bring them back later, also from the
  tray menu. Windows are recognized by their program; programs that aren't open are skipped.
- **Presentation mode** (Win + Ctrl + Alt + P or the tray menu): while screen sharing, the desktop doesn't
  slide, so the audience doesn't see the view jump.
- **Small windows** (*Grid*): set a size and anything smaller (Blip, mini players, pickers) floats instead
  of taking a column. Secondary windows of an app (owned windows) can also join the grid if you want.
- The mouse gesture key can be Alt, Win or Ctrl + Alt (*Mouse*), for apps that already use Alt + drag.
- **If you also use AltSnap or AltDrag**, turn off *Mouse* here or change the gesture there.
- **Endless Desktop is the new version of Adaptive Windows** (same mod, new name). Its settings are
  organized in a new way, so after updating from Adaptive Windows 1.0 they start from the defaults.
- Apps can be kept out of the grid (*Grid*) or pinned to the screen (*Endless desktop*).
- Windows running as administrator may refuse to move; they float after a few tries.
- **Files it creates:** only the panel's icon, once, in the mod's own storage folder (Windhawk removes it
  with the mod), and backups where you save them. The mod does not go online.

### Community
Join the **Windhawk Mods by Thiago** Discord server for news, help and to share your setup:

**[Join on Discord](https://discord.gg/RVXwxDtMPS)**

---

## Português (Brasil)

Quatro ferramentas num mod só. Cada uma funciona sozinha e pode ser ligada ou desligada:

| Parte | Como o | O que faz |
|---|---|---|
| **Grade automática** | Komorebi | As janelas se organizam sozinhas em cada monitor, com animações fluidas |
| **Área de trabalho sem fim** | niri | O monitor principal vira uma janela para uma área de trabalho ultrawide enorme, feita de trechos do tamanho da tela |
| **Borda da janela em foco** | Tacky Borders | Uma borda colorida, animada se você quiser, em volta da janela ativa |
| **Mouse** | AltSnap | Alt + arrastar para mover ou redimensionar qualquer janela, e um menu radial para a grade |

Ele roda no seu próprio processo `windhawk.exe` (um mod-ferramenta do Windhawk), fora do Explorer,
então um problema nele não derruba a barra de tarefas.

### Painel de configurações

Todas as configurações ficam num painel próprio, e valem na hora.
Abra por:

- o **ícone na bandeja** (com o botão direito, liga ou desliga as quatro partes),
- **Win + Ctrl + Alt + S**,
- a **engrenagem** no canto de cima da visão afastada.

O painel está em português, inglês, espanhol, francês, alemão, italiano e chinês simplificado
(*Geral → Idioma*, ou igual ao Windows). O que não se aplica às suas escolhas fica cinza e diz o motivo. *Backup e padrões* salva tudo num
arquivo e traz de volta, tem uma página de *Ajuda* que explica cada opção em palavras simples e abre
janelas de teste vazias para experimentar o mod sem mexer nas suas janelas de verdade. As mesmas configurações também estão no Windhawk; o que você muda no painel
fica por cima delas, e mudar uma configuração no Windhawk depois faz o valor do Windhawk voltar a
valer.

### Área de trabalho sem fim

- Cada trecho tem **a sua grade e o seu layout** (Win + Ctrl + G troca o do trecho à vista).
- **Trechos podem ser mais estreitos que a tela** (três quartos, dois terços, meia tela, um terço): aí
  você vê mais de um por vez, e janelas novas vão para o que está sob o mouse.
- **Rolagem contínua:** em *A rolagem para*, escolha a borda de uma janela ou onde parar, e a roda move a
  visão sem saltos, com a janela da beirada saindo aos poucos.
  A área vira uma fila sem fim de colunas: janelas novas vão para o fim da fila e, na visão afastada, as
  setas escolhem janelas, **Shift + setas** andam com a escolhida na fila, **Shift + Home/End** a mandam
  para o começo ou o fim, e arrastar uma janela a solta exatamente entre duas outras.
  Como no niri, uma coluna pode ter várias janelas: **Win+Ctrl+Shift + ←/→** põem a janela na coluna
  vizinha ou a tiram da coluna, **↑/↓** a sobem ou descem nela, e na visão afastada soltar uma janela no
  meio de outra empilha as duas.
- **Janelas novas** abrem no trecho que está na tela; sempre há um trecho vazio no fim. Por padrão elas
  abrem no monitor do mouse (*Grade → Janelas novas abrem*), mesmo que o app (como o Chrome) fosse
  colocá-las perto da última janela dele.
- **Maximizar** uma janela dá a ela um trecho só dela, logo depois do atual. Na rolagem contínua ela vai
  para o fim da fila (as outras fecham o espaço), seja qual for o jeito de maximizar.
- Na rolagem contínua, **a última janela da fila acompanha a visão**: ela ocupa até a beira direita da
  tela, diminui aos poucos (tela toda, ⅔, ⅓…) quando você volta pela fila e cresce de novo quando chega
  nela. Clicar no ícone dela na barra de tarefas leva até ela na largura da tela.
- **Duas ou três colunas:** em *Grade → Layout* há *Duas colunas lado a lado* (metade da tela cada) e
  *Três colunas lado a lado* (um terço cada).
- **Janelas minimizadas voltam** no trecho que está na tela.
- **Visão afastada:** segure **Win + Ctrl + Alt** e toque **← / →**: a tela se afasta e mostra todos
  os trechos. Solte as teclas para mergulhar no escolhido.
- **Organizar:** **Win + Ctrl + Alt + ↑** abre a visão afastada travada: arraste janelas entre
  trechos, **G** troca o layout de um trecho, **Enter** mergulha, **Esc** volta.
- **Alt+Tab** leva até o trecho da janela; uma janela fora da grade vem para o trecho que está na
  tela.

Os trechos ficam no monitor principal; os outros monitores têm uma grade normal. Ao desligar o mod,
todas as janelas voltam.

### Atalhos

| Atalho | Ação |
|---|---|
| Win + Ctrl + Alt + S | Painel de configurações |
| Win + Ctrl + Alt + ← / → | Visão afastada / trecho anterior ou próximo |
| Win + Ctrl + Alt + ↑ | Visão afastada para organizar |
| Win + Ctrl + Alt + Shift + ← / → | Mandar a janela para o trecho anterior / próximo |
| Win + Ctrl + Alt + Home | Voltar ao primeiro trecho |
| Shift + roda, touchpad, arrastar com o botão do meio | Deslizar a área de trabalho |
| Win + Ctrl + G | Trocar o layout |
| Win + Ctrl + T | Tirar a janela da grade / devolver |
| Win + Alt + F | Uma janela por vez |
| Win + Alt + setas | Trocar a janela de lugar com a vizinha (rolagem contínua: ←/→ andam com a coluna, ↑/↓ mudam a largura) |
| Win + Ctrl + Shift + setas | Rolagem contínua: ←/→ põem a janela na coluna vizinha ou a tiram dela, ↑/↓ a sobem ou descem na coluna |
| Win + Alt + Home | Reorganizar tudo |
| Win + Ctrl + Alt + Shift + 1 / 2 / 3 | Salvar o arranjo atual |
| Win + Ctrl + Alt + 1 / 2 / 3 | Trazer de volta um arranjo salvo |
| Win + Ctrl + Alt + P | Modo apresentação: a visão fica parada onde está |

Todos podem ser trocados no painel (clique num deles e aperte as teclas novas). Se uma combinação já
estiver registrada pelo Windows ou por outro programa (como Win + Alt + ↑), o mod a assume enquanto
estiver rodando, e o log do Windhawk diz quais. Win + Ctrl + T também é o atalho do *Sempre visível* do
PowerToys; troque um deles se usar os dois.

### Bom saber

- Seis estilos de animação (Fluida, Suave, Rápida, Deslizar, Quique suave, sem animação); só o Quique suave passa do ponto.
- Funciona com o **MacOS Minimize Animation** e o **Windows Animations**: o genie termina exatamente
  onde a janela vai ficar.
- O tamanho mínimo de cada app é respeitado; se um layout não couber, o automático é usado.
- Arraste a borda de uma janela para redimensioná-la na grade; solte uma janela sobre outra para
  trocá-las de lugar.
- **Arranjos:** salve até três (programar, pesquisar, administrativo…) e traga de volta depois, também
  pelo menu da bandeja. As janelas são reconhecidas pelo programa; programas fechados são pulados.
- **Modo apresentação** (Win + Ctrl + Alt + P ou o menu da bandeja): ao compartilhar a tela, a área de
  trabalho não desliza, e quem assiste não vê a visão pular.
- **Janelas pequenas** (*Grade*): defina um tamanho e o que for menor (Blip, mini players, seletores) fica
  solto em vez de ocupar uma coluna. Janelas secundárias de um app também podem entrar na grade se quiser.
- A tecla dos gestos do mouse pode ser Alt, Win ou Ctrl + Alt (*Mouse*), para apps que já usam Alt + arrastar.
- **Se você também usa o AltSnap ou o AltDrag**, desligue o *Mouse* aqui ou troque o gesto lá.
- **O Endless Desktop é a nova versão do Adaptive Windows** (o mesmo mod, com outro nome). As
  configurações foram reorganizadas, então quem atualiza do Adaptive Windows 1.0 começa pelos padrões.
- Apps podem ficar fora da grade (*Grade*) ou fixos na tela (*Área sem fim*).
- Janelas rodando como administrador podem se recusar a mover; elas ficam soltas depois de algumas
  tentativas.
- **Arquivos que ele cria:** só o ícone do painel, uma vez, na pasta de armazenamento do próprio mod (o
  Windhawk apaga junto com o mod), e os backups onde você salvar. O mod não acessa a internet.

### Comunidade
Entre no servidor do Discord **Windhawk Mods by Thiago** para ver as novidades, tirar dúvidas e mostrar o seu desktop:

**[Entrar no Discord](https://discord.gg/RVXwxDtMPS)**
