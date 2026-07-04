# Sakura-Quiz 🌸

Quiz interativo de **partículas japonesas (助詞) — nível JLPT N5**, em um único arquivo HTML, sem dependências de build.

**▶ Jogar:** https://isherlott.github.io/Sakura-Quiz/

## Funcionalidades

- **502 questões** validadas por script (50+ por partícula): は・が・を・に・で・と・も・の・から/まで・か/や
- **Rodadas configuráveis** (20 / 50 / 100 / todas) com amostragem estratificada — cobertura balanceada entre categorias em qualquer tamanho, ordem e alternativas embaralhadas
- **Timer com progressão**: 15s por questão, +5s por acerto (máx 30s)
- **Segunda chance**: estourou o tempo? Prorrogação automática de +15s com tradução revelada (acerto vale 15 pts). Ativar a tradução voluntariamente antecipa a segunda chance: timer vai para 20s e o acerto vale 50 pts
- **Pontuação com combo**: 100 pts sem dica, 50 com dica, bônus de sequência de +10 por nível (até +50)
- **Furigana automático** via `<ruby>`, com dicionário de ~230 entradas e resolução de leituras múltiplas (日本/日曜日, 書きます/図書館, 話します/電話, お茶/喫茶店…) — cobertura de 100% dos kanjis validada
- **Métricas persistentes**: domínio por partícula (alto/médio/baixo) acumulado entre rodadas, sparkline de evolução, histórico e recorde de combo — via `localStorage`
- **Sons** de acerto/erro/alerta em WebAudio puro, sem assets
- **Layout mobile dedicado** (≤500px): opções empilhadas, tela em 100dvh e botão de avançar fixo na barra inferior
- Botão de desistir com confirmação e reset de métricas

## Stack

HTML + CSS + JavaScript vanilla, em um único `index.html`. Deploy via GitHub Actions → GitHub Pages.

## Rodando localmente

Basta abrir o `index.html` no navegador. Nenhum servidor necessário.

---

冬の花 — 春は近いです。 🌸
"# Sakura-Quiz" 
