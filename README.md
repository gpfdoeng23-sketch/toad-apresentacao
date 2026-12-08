# TOAD · site de apresentação

Site de apresentação do **TOAD**, projeto da Trilha C (Eficiência Energética) do Projeto Seldon.

- **Site:** https://gpfdoeng23-sketch.github.io/toad-apresentacao/
- **Código do app:** https://github.com/devgabrielbenayon/Toad

## Como editar

O site é uma página só, em HTML, CSS e JavaScript puros, sem build:

| Arquivo | O que tem |
|---|---|
| `index.html` | Todo o site: estilos (`<style>` antes de cada seção), textos e o script no fim |
| `img/` | Prints das telas, exportados do Figma |

- **Textos das seções:** direto no HTML, cada seção começa com um comentário de estilo e um `<section id="...">`.
- **Equipe, dados, regras, situações, referências e limitações:** nas listas do `<script>` no fim do arquivo (`team`, `dados`, `rules`, `sits`, `lims`, `refs`, `lims2`). Mude a lista e a página se monta sozinha.
- **Cores:** variáveis no topo (`--sun`, `--red`, `--band`...). Cada uma tem o valor do modo claro e do noturno em `light-dark(claro, noturno)`.
- **Modo noturno:** botão ☾/☀ no menu; a escolha fica salva no navegador. Na noite, o amarelo vira marrom-terra e o vermelho continua forte.

Para ver localmente, abra o `index.html` no navegador. Ao fazer push na `main`, o GitHub Pages atualiza o site em cerca de 1 minuto.

Os números da seção de resultados são do simulador do app (`docs/testes.md`, seção 5), não de medições reais.
