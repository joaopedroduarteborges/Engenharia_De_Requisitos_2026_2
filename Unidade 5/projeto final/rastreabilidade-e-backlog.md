# Análise de rastreabilidade e backlog — PK Estética Automotiva

**Repositórios analisados:** [Engenharia_De_Requisitos_2026_2](https://github.com/joaopedroduarteborges/Engenharia_De_Requisitos_2026_2) e [pk-estetica-automotiva](https://github.com/joaopedroduarteborges/pk-estetica-automotiva).  
**Escopo:** arquivos e documentação disponíveis nos repositórios. Os PDFs da Unidade 5 foram identificados no índice, mas seu conteúdo não foi extraído nesta análise.  
**Data:** 7 de dezembro de 2026.

## Conclusão

**Há rastreabilidade parcial, mas não uma cadeia formal e completa.** O projeto relaciona problemas e necessidades a funcionalidades, telas e módulos do código. Também registra comportamentos que podem servir como critérios de aceitação e aponta entregas de software. Porém, a documentação consultada não apresenta identificadores estáveis de requisitos, histórias de usuário formalizadas, critérios de aceitação organizados por história nem uma matriz que ligue cada item às entregas e testes.

Assim, a tabela abaixo é uma **rastreabilidade inicial reconstruída** a partir das fontes. Os IDs `RF-*`, `HU-*` e `CA-*` foram criados para organizar esta análise; **não são IDs originais do grupo**. Os critérios foram sintetizados/inferidos da documentação existente e precisam ser validados pelo grupo e pelo responsável da disciplina.

## Fontes originais

### Repositório Engenharia de Requisitos — Unidade 5

- [Especificação — Sistema de Gestão para Estética Automotiva (PDF)](../SISTEMA%20DE%20GEST%C3%83O%20PARA%20EST%C3%89TICA%20AUTOMOTIVA.pdf)
- [Atividade prática — Do requisito ao diagrama de casos de uso (PDF)](../Atividade_Pr%C3%A1tica_-__Do_Requisito_ao_Diagrama_de_Casos_de_Uso.pdf)
- [Diagrama de casos de uso (PDF)](../Diagrama%20-%20caso%20de%20uso.pdf)
- [Product Vision Canvas (PDF)](../Product%20Vision%20Canvas.pdf)
- [Lean Canvas (PDF)](../Lean%20Canvas.pdf)
- [Apresentação da estética (PDF)](../apresenta%C3%A7%C3%A3o_estetica.pdf)
- [Perguntas sobre especificação de requisitos e modelagem (PDF)](../Perguntas%20sobre%20especifica%C3%A7%C3%A3o%20de%20requisitos%20e%20modelagem.pdf)
- [README deste diretório](README.md)

### Repositório do produto — PK Estética Automotiva

- [README e funcionalidades gerais](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/README.md)
- [Mapa de funcionalidades, rubrica e problemas atendidos](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/docs/funcionalidades.md)
- [Product Vision Canvas](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/docs/product-vision-canvas.md)
- [Regras do algoritmo de recomendação](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/docs/algoritmo-recomendacao.md)
- [Responsabilidades dos arquivos e módulos](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/docs/descricao-arquivos.md)
- [Implementação do fluxo de diagnóstico](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/servicos.js)
- [Implementação do agendamento](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/agenda.js)
- [Implementação de check-in](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/checkin.js)
- [Implementação de atendimento e acompanhamento](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/acompanhamento.js)
- [Implementação de histórico, NPS e métricas](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/historico.js)
- [Implementação de veículos](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/src/js/veiculos.js)
- [Tela principal e estrutura das páginas](https://github.com/joaopedroduarteborges/pk-estetica-automotiva/blob/main/index.html)

## Avaliação da rastreabilidade existente

| Elo | Situação observada | Fonte / lacuna |
|---|---|---|
| Problema → necessidade → funcionalidade → tela | **Sim, parcial e útil.** Há uma tabela explícita com oito problemas e suas soluções. | `docs/product-vision-canvas.md`; não atribui IDs nem aponta casos de teste. |
| Requisito → funcionalidade | **Parcial.** A tabela funcionalidade/requisito de `docs/funcionalidades.md` relaciona comportamento a problemas; o documento também mapeia rubrica a funcionalidades. | Não há catálogo de requisitos numerado, prioridade ou estado por requisito. |
| História de usuário → requisito | **Não formalizado nas fontes consultadas.** A perspectiva do cliente e da equipe aparece nas descrições, mas não em histórias padronizadas. | Este documento propõe histórias `HU-*` para preencher a lacuna. |
| Critério de aceitação → história | **Parcial.** Existem regras mensuráveis, como horário de funcionamento, limite de fotos, regras do diagnóstico e metas de negócio. | Critérios estão espalhados entre funcionalidades, algoritmo e roteiro de testes; não estão ligados por ID a cada história. |
| Requisito → entrega de software | **Parcial.** `docs/descricao-arquivos.md` lista módulos e responsabilidades; o README enumera páginas. | Não há ligação sistemática entre requisitos e commits/releases/builds. |
| Critério → evidência de teste | **Parcial.** O algoritmo afirma que 768 combinações foram testadas; o guia de navegação contém roteiro manual e o README informa auditorias. | Não foi localizado, no inventário examinado, relatório/versionamento de execução de testes ligado a cada requisito. |

## Matriz inicial de rastreabilidade

| Requisito proposto | História de usuário proposta | Critério de aceitação sintetizado | Entrega / implementação indicada | Origem do requisito |
|---|---|---|---|---|
| RF-01 — Consultar serviços e preços | HU-01: Como cliente, quero comparar serviços e preços pelo porte do meu veículo para escolher sem surpresas. | CA-01.1 Os cards exibem preço para o porte selecionado. CA-01.2 Alterar o porte atualiza preços e comparativo. CA-01.3 Filtros e busca permitem localizar serviços. | Página Serviços; `src/js/app.js`, `src/js/servicos.js`, `index.html`. | Canvas, problema de transparência; funcionalidades, vitrine e comparativo. |
| RF-02 — Receber recomendação personalizada | HU-02: Como cliente, quero responder perguntas sobre meu veículo, objetivo e limites para receber opções justificadas. | CA-02.1 O formulário valida as cinco respostas. CA-02.2 Recomenda até três opções com motivo, preço e tempo. CA-02.3 Pintura riscada/opaca não recebe recomendação de proteção isolada. CA-02.4 Há de uma a três opções para as combinações válidas. | Página Diagnóstico; `src/js/servicos.js`, `src/js/app.js`; algoritmo e verificação declarada das 768 combinações. | Canvas; funcionalidades; `docs/algoritmo-recomendacao.md`. |
| RF-03 — Cadastrar e manter veículos | HU-03: Como cliente, quero cadastrar meu veículo uma vez para reutilizá-lo nos agendamentos. | CA-03.1 Seleção de marca/modelo/ano usa FIPE quando disponível. CA-03.2 Falha da API permite cadastro manual. CA-03.3 A placa antiga e Mercosul são aceitas quando válidas. | Página Meus Veículos; `src/js/veiculos.js`, `src/js/api.js`, `src/js/storage.js`. | Canvas, cadastro trabalhoso; funcionalidades, FIPE e plano B. |
| RF-04 — Agendar serviço | HU-04: Como cliente, quero escolher serviço, veículo, data e horário disponíveis e ver o total antes de confirmar. | CA-04.1 Não oferecer domingo ou horário indisponível. CA-04.2 Respeitar expediente: seg-sex 8h–18h, sáb 8h–13h; serviço longo ocupa dias inteiros. CA-04.3 Mostrar preço, taxa de leva e traz (R$ 30, quando escolhida), horário e previsão antes da confirmação. CA-04.4 Revalidar conflito no envio. | Página Agendar; `src/js/agenda.js`, `src/js/api.js`, `src/js/storage.js`. | Canvas, transparência/conveniência; funcionalidades e regras em `agenda.js`. |
| RF-05 — Registrar condição do veículo na entrada | HU-05: Como atendente, quero registrar fotos e avarias para documentar o estado do veículo; como cliente, quero conferir o registro. | CA-05.1 Permitir no máximo seis fotos, reduzidas a até 1024 px. CA-05.2 Registrar avarias no mapa e dados do veículo. CA-05.3 Cliente consegue consultar o relatório e confirmar ciência. | Atendimento e Acompanhamento; `src/js/checkin.js`, `src/js/acompanhamento.js`. | Canvas, receio de danos; funcionalidades, check-in e rastreio. |
| RF-06 — Acompanhar execução | HU-06: Como cliente, quero ver etapas, progresso e previsão para saber a situação do serviço. | CA-06.1 Mostrar estado e etapas do serviço. CA-06.2 Atualizar dados entre abas. CA-06.3 Exibir aviso quando ficar pronto, se o navegador permitir. | Página Acompanhamento; `src/js/acompanhamento.js`, `src/js/storage.js`. | Canvas; funcionalidades, acompanhamento digital. |
| RF-07 — Gerenciar atendimento | HU-07: Como atendente, quero avançar o serviço do check-in à entrega para manter o cliente atualizado. | CA-07.1 Permitir check-in dos agendamentos. CA-07.2 Fluxo permite recebido → em execução → pronto → entregue. CA-07.3 Registrar foto da etapa em execução. | Página Atendimento; `src/js/acompanhamento.js`, `src/js/checkin.js`. | Funcionalidades, atendimento; diagrama de casos de uso (PDF da Unidade 5, validar atores/fluxo). |
| RF-08 — Fidelizar e avaliar clientes | HU-08: Como cliente, quero acumular procedimentos, resgatar benefício e avaliar o atendimento. | CA-08.1 Serviço entregue elegível concede carimbo. CA-08.2 Cinco carimbos liberam Polimento de Refino a R$ 0,00. CA-08.3 Após entrega, permitir avaliação NPS de 0 a 10. | Páginas Fidelidade/Histórico; `src/js/fidelidade.js`, `src/js/historico.js`, `src/js/acompanhamento.js`. | Canvas, recorrência; funcionalidades, fidelidade e NPS. |
| RF-09 — Consultar histórico e métricas | HU-09: Como cliente, quero rever serviços e agendar novamente; como gestor, quero acompanhar indicadores para tomar decisões. | CA-09.1 Filtrar histórico por veículo/status. CA-09.2 Permitir repetir agendamento e mostrar lembrete de manutenção quando aplicável. CA-09.3 Painel calcula NPS, recorrência, ticket, serviços mais vendidos e participação premium. | Páginas Histórico/Painel; `src/js/historico.js`, `src/js/agenda.js`. | Canvas, manutenção e métricas; funcionalidades, histórico e painel. |
| RF-10 — Usar interface acessível e responsiva | HU-10: Como pessoa usuária, quero navegar por teclado e dispositivos diferentes para completar tarefas com autonomia. | CA-10.1 Controles têm rótulos e foco visível. CA-10.2 Navegação e formulários funcionam por teclado. CA-10.3 Preferência de movimento reduzido é respeitada. CA-10.4 Layout suporta celular e desktop. | `index.html`, `src/css/style.css`, `src/js/ui.js`, `src/js/rotas.js`; auditorias descritas no README. | Funcionalidades, acessibilidade; README e heurísticas. |

> A matriz indica cobertura documental/código com base nos documentos consultados; não equivale a uma execução independente de testes nem confirma aderência integral aos PDFs da disciplina.

## Backlog proposto

Itens classificados por prioridade recomendada. Prioridade, estimativa, responsável e estado devem ser confirmados pela equipe; **não são compromissos já aprovados**.

| ID | Prioridade | Item / resultado esperado | Critérios de aceite (resumo) | Dependências / rastreio |
|---|---|---|---|---|
| BL-01 | P0 | Criar catálogo oficial de requisitos com IDs, tipo, descrição, prioridade, origem e estado. | Cada requisito tem ID único e fonte original citada; não duplicar requisitos equivalentes. | Base para RF-01…RF-10; consultar especificação e atividades em PDF. |
| BL-02 | P0 | Converter requisitos priorizados em histórias de usuário e associar critérios de aceitação. | Cada HU referencia RF(s); critérios são verificáveis e cobrem fluxo principal e exceções. | Esta matriz é rascunho; validação pelo grupo/docente. |
| BL-03 | P0 | Criar e manter matriz de rastreabilidade requisito → HU → critério → caso de teste → entrega. | Toda linha tem IDs e links; cobertura ausente aparece como pendência; atualizar a cada entrega. | Unidade 5 + docs e código do repositório PK. |
| BL-04 | P1 | Definir testes de aceitação para serviços e diagnóstico. | Cobrir porte/preço, filtros, entradas inválidas, limites de orçamento/tempo e proteção precedida de correção; guardar evidência de execução. | RF-01/RF-02; `servicos.js`, `app.js`, algoritmo. |
| BL-05 | P1 | Definir testes de aceitação do cadastro de veículo e APIs. | Testar FIPE disponível/indisponível, entrada manual, validação de placa e dados incompletos. | RF-03; `veiculos.js`, `api.js`. |
| BL-06 | P1 | Testar disponibilidade e confirmação do agendamento. | Cobrir horários, domingo, serviço longo, conflito simultâneo, leva e traz, taxa e previsão; verificar persistência após recarga. | RF-04; `agenda.js`, `storage.js`. |
| BL-07 | P1 | Testar ponta a ponta o ciclo do serviço. | Criar agendamento, fazer check-in, avançar estados, consultar atualização do cliente, entregar e abrir avaliação; dados exibidos correspondem ao estado salvo. | RF-05…RF-08; `checkin.js`, `acompanhamento.js`, `historico.js`. |
| BL-08 | P1 | Validar metas do painel e fidelidade com dados controlados. | Confirmar cálculo de NPS, recorrência, ticket e carimbos em cenários conhecidos; dados de demonstração são identificáveis e removíveis sem apagar dados reais. | RF-08/RF-09; `historico.js`, `fidelidade.js`. |
| BL-09 | P2 | Consolidar evidências de acessibilidade e responsividade. | Registrar resultados por página/tema e correções; testar teclado, leitor de tela, celular, contraste e movimento reduzido. | RF-10; CSS/HTML/README. |
| BL-10 | P2 | Relacionar entregas às versões e evidências. | Cada release/entrega aponta requisitos incluídos, commit/build, testes executados e limitações conhecidas. | README, `docs/roteiro-capturas.md`, `docs/roteiro-video.md` e histórico Git. |

## Recomendações para manter a rastreabilidade

1. Validar esta matriz contra os PDFs originais da Unidade 5, especialmente a especificação e o diagrama de casos de uso.
2. Adotar IDs estáveis (por exemplo `RF-04`, `HU-04`, `CA-04.1`, `CT-04.1`) e registrar os mesmos IDs nos testes e nas entregas.
3. Separar **requisito** (o que o sistema deve fazer), **critério de aceitação** (como demonstrar que atende) e **teste/evidência** (resultado observado).
4. Manter estado e prioridade visíveis no backlog (rascunho, aprovado, em andamento, concluído, bloqueado), com responsável e versão de entrega.
5. Não considerar uma funcionalidade descrita como automaticamente testada: vincular cada critério à evidência de execução correspondente.
