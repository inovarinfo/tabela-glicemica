# Tabela Glicêmica

Mini app web para controle de glicemia: tabela por dia e horário (como a folha de papel), médias, histórico, gráfico e exportação.

**Abrir o app:** https://inovarinfo.github.io/tabela-glicemica/

## Recursos
- Tabela dias × horários (jejum, 2h após café, almoço, 2h após almoço, janta, 2h após janta, dormir, madrugada) — toque na célula para lançar/editar
- Insulina (UI) e observação por medição
- Médias geral, em jejum e por horário; % no alvo; nº de hipoglicemias; mín./máx.; HbA1c estimada (GMI)
- Filtro de período: 7, 14, 30, 90 dias ou tudo
- Gráfico com a faixa-alvo
- Histórico com busca
- Exportar: CSV (Excel), resumo em texto para o médico/WhatsApp, imprimir/PDF
- Backup e restauração (JSON) para trocar de celular
- Importar folhas antigas por foto, com assistente passo a passo: ensina a criar a chave grátis do Gemini na primeira vez, lê a foto sozinho e mostra a prévia para conferir antes de salvar (ou usa o ChatGPT/outra IA, sem chave)
- Abre sem internet depois da primeira visita (service worker; rede primeiro, cache como reserva)
- Metas configuráveis (as iniciais são referências comuns, não orientação médica)

## Dados
Tudo fica salvo apenas no navegador do aparelho (localStorage). Não há servidor nem login. Faça backup periodicamente.

Nenhum dado pessoal fica neste repositório. Para carregar medições antigas, use "Restaurar backup" com um arquivo .json gerado pelo próprio app.

## Instalar no celular
Abra o link no Chrome (Android) ou Safari (iPhone) → menu → "Adicionar à tela inicial".

## Tecnologia
Um único `index.html` (HTML + CSS + JS puro, sem bibliotecas nem fontes externas), `manifest.webmanifest` e `sw.js`. Sem build. Hospedado no GitHub Pages.

## Privacidade da leitura por foto
Pelos termos atuais do Gemini API, na cota gratuita o Google pode usar e revisar com pessoas o conteúdo enviado, e pede que não se envie informação sensível ou pessoal. Com faturamento ativo (serviço pago), o conteúdo não é usado para melhorar os produtos. O app avisa isso na tela da chave.
