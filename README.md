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
- Importar folhas antigas por foto: leitura automática com Gemini (chave própria, salva só no aparelho) ou copiando o comando para outra IA e colando a resposta
- Metas configuráveis (as iniciais são referências comuns, não orientação médica)

## Dados
Tudo fica salvo apenas no navegador do aparelho (localStorage). Não há servidor nem login. Faça backup periodicamente.

Nenhum dado pessoal fica neste repositório. Para carregar medições antigas, use "Restaurar backup" com um arquivo .json gerado pelo próprio app.

## Instalar no celular
Abra o link no Chrome (Android) ou Safari (iPhone) → menu → "Adicionar à tela inicial".

## Tecnologia
Um único `index.html` (HTML + CSS + JS puro), sem build. Hospedado no GitHub Pages.
