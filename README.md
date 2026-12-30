# Treino JJ — versão 2

## Atualizações
- Barra de navegação fixa inferior com Treinar, Relatórios e Histórico.
- Tela inicial para escolher A, B ou C; cada treino abre em uma tela própria.
- Cronômetro persistente: usa timestamps, então continua contando com o app em segundo plano ou com a tela bloqueada. Pausar, retomar, finalizar e salvar a sessão.
- Ao salvar, o tempo final é registrado automaticamente.
- Mantém a mesma chave localStorage `treinoJJ.v1` da versão anterior, preservando o histórico que já está no navegador.

## Atualizar no GitHub Pages
1. Descompacte este ZIP.
2. No repositório do GitHub, substitua os arquivos antigos pelos arquivos desta versão (index.html, sw.js, manifest.webmanifest e ícones).
3. Faça Commit changes.
4. Aguarde a publicação.
5. No iPhone, abra o site no Safari e atualize a página. Se ainda aparecer a versão antiga, feche e reabra o Safari ou remova o atalho antigo e adicione novamente depois de confirmar a atualização.

## Dados e cronômetro
O histórico continua salvo localmente no Safari. O cronômetro ativo é salvo separadamente no armazenamento local e calcula o tempo decorrido a partir do relógio do aparelho, portanto não depende de o JavaScript ficar executando enquanto a tela está bloqueada. Exporte backups periodicamente.
