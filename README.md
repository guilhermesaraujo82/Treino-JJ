# Treino JJ — aplicativo web instalável

## O que está incluído
- Registro de sessões A/B/C em ciclos de 4 semanas.
- Meta de 12 sessões por ciclo: 4 A, 4 B e 4 C.
- Cronômetro, data, carga, repetições e observações.
- Relatório de duração média e comparação de cargas.
- Histórico acumulado entre ciclos.
- Armazenamento local no navegador e exportação/importação de backup JSON.
- PWA: pode ser instalado na tela inicial do iPhone e funcionar offline depois da primeira abertura.

## Como publicar gratuitamente
O app precisa estar em um endereço HTTPS para ser instalado como app no iPhone. Este pacote contém os arquivos prontos, mas não está hospedado publicamente.

Uma opção simples:
1. Crie uma conta no GitHub e um repositório público chamado `treino-jj`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Em Settings > Pages, escolha Deploy from a branch, selecione `main` e `/ (root)`.
4. Aguarde a publicação. O GitHub fornecerá um endereço HTTPS.
5. No iPhone, abra esse endereço no Safari > botão Compartilhar > Adicionar à Tela de Início.

## Importante sobre os dados
Os registros são salvos no armazenamento local do Safari. Eles não sincronizam automaticamente entre aparelhos e podem ser apagados se os dados do site forem removidos. Exporte o backup JSON periodicamente e antes de trocar de aparelho. Para restaurar, use Histórico > Importar backup.

## Histórico inicial
O aplicativo já inclui os dois registros recuperados da ficha anterior, ambos datados de 11/12/2026: Treino A (45 min) e Treino B (40 min). O Treino C parcialmente marcado não foi considerado concluído.
