# Prometeus 360 Pro

**Cobertura nacional. Limpeza de excelência. Inovação em cada detalhe.** Gestão de serviços de limpeza, de ponta a ponta. Uma app web (PWA) que funciona no telemóvel, no tablet e no computador, mesmo sem rede.

👉 **Abrir a demonstração:** https://vitormsgoncalves.github.io/prometeus-360/
Código do espaço de demonstração: `PROMETEUS-DEMO`

> Versão de demonstração. Todos os nomes, sítios, quantidades e indicadores são **fictícios**.

## O que faz

| Módulo | Para quê |
|---|---|
| **Plano de atividades** | Sítios → áreas → tarefas, com frequência diária, semanal, mensal ou trimestral, dia da semana e materiais. |
| **Hoje (execução no terreno)** | A auxiliar vê as suas áreas, marca as tarefas e conclui cada área. O progresso aparece em tempo real para o supervisor. |
| **Fotos com data e hora** | Cada foto “Antes / Depois” fica com **data, hora, sítio, área, nome do operador e GPS gravados na própria imagem**. Fotos antigas escolhidas da galeria ficam assinaladas. Pode exigir-se uma foto “Depois” para concluir a área. |
| **QR por área** | Gera e imprime um QR para cada área. Ao lê-lo com a câmara do telemóvel, a app abre logo nessa área. |
| **Inspeções e não conformidades** | Checklist de 7 critérios (1 a 5). Notas 1 ou 2 abrem automaticamente uma NC com prazo de 24 h ou 48 h, que se fecha com foto da correção. |
| **Stock, EPI e fardamento** | Quantidades, mínimos, consumos e entradas, alertas de rutura e pedido de reposição pronto a enviar. |
| **Ocorrências e pedidos** | Avarias, faltas de material, segurança e pedidos do cliente, com fotos. |
| **Painel e KPI** | Execução do plano, qualidade, NC no prazo, stock e semáforo de **risco de penalização** face às metas definidas. |
| **Relatório mensal** | Relatório pronto a imprimir ou guardar em PDF, com indicadores, tabelas e amostra fotográfica. |

## Perfis

- **Auxiliar de limpeza**: as suas áreas, tarefas, fotos e ocorrências.
- **Supervisor**: toda a equipa, inspeções, NC e stock.
- **Gestor de contrato**: painel, plano, metas, equipa e relatório.
- **Cliente**: painel, fotos, relatório e pedidos (só leitura, exceto pedidos).

Na demonstração pode mudar de perfil em **Mais → Mudar**.

## Como funciona por dentro

- Um único `index.html`, sem build. As bibliotecas (`supabase-js`, `qrcode-generator`) estão em `vendor/`.
- **Offline-first**: tudo é gravado no dispositivo e sincronizado com o Supabase quando há rede. As fotos esperam numa fila (IndexedDB) até haver ligação.
- Sincronização por **código de espaço de trabalho** através de funções RPC (`p360_pull`, `p360_push`). As fotos vão para o bucket de armazenamento `p360-fotos`.
- O botão “Experimentar sem internet” usa dados apenas locais.

## Para produção (próximos passos)

1. Contas individuais (Supabase Auth) com permissões por perfil, em vez do código partilhado.
2. Parametrizar os indicadores, as metas e a tabela de penalizações de cada contrato.
3. Exportar para Excel e enviar o relatório mensal por e-mail automaticamente.
4. Assinatura do cliente no relatório e registo de presenças da equipa.
