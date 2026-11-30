# Changelog

As mudanças deste repositório ficam registradas aqui. O histórico de antes da separação
(2026-11-26) está no CHANGELOG.md da família.

## [Não lançado]

### Corrigido
- O pé da barra lateral passa a ser o da família (`Barra::mostrar_com_pe`, família v0.2.2), no lugar dos painéis feitos no app.
- Na ideia que vem do UTSim Ambiental, o investimento sai como dinheiro no formato da língua ("R$ 25.000,00") e a vida útil de um ano sai no singular ("1 ano").

### Alterado
- Usa a família pela tag v0.2.2 (era a v0.1.1).

### Adicionado
- O UTSim LSS lê o pedido `nova_oportunidade` do UTSim Ambiental (`--utsim-pedido`, contrato em `docs/troca_ambiental.md` do Ambiental): a janela "Nova oportunidade do UTSim Ambiental" mostra o resumo do cenário e pede a carteira; a ideia entra no banco de ideias com a origem, as alavancas, as diferenças de CO₂e, energia, água e custo para o Base, o investimento, a linha ambiental do mapa de fluxo de valor e os testes da redução, e o arquivo dos cenários anexado com o hash conferido. Outra ação, um resumo que falta ou um arquivo mudado são recusados com a mensagem na barra de baixo. O ganho ambiental não vira ganho financeiro (decisão A25).

### Alterado
- Repositório próprio, separado do monorepo da família UTSim; usa a família pela tag v0.1.0.
- Usa a família pela tag v0.1.1 (as fontes da família entram no `install` comum).
- A oportunidade do UTSim Ambiental abre num quadro modal, como o de "Salvar como" e os da abertura (era uma janela solta com texto monoespaçado): título no corpo, texto na fonte comum e "Criar a ideia na carteira" como botão principal.

### Corrigido
- O botão "Refazer" da barra de baixo mostrava a frase "Os aprovadores pediram para refazer parte de {$fase}…", nas cinco línguas: duas mensagens usavam a mesma chave. O botão ganhou a chave própria.
- "Menos telas", no pé da barra lateral, mostrava um quadrado no lugar da seta; as duas setas ("▶ Mais telas", "▼ Menos telas") agora existem na fonte.
