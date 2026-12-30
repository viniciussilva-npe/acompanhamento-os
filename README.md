# Acompanhamento das OS

Tela em que o gestor justifica os indicadores do mês e a Performance valida. Ela abre dentro do painel de resultados, no BI Explorer.

| Arquivo | Para que serve |
|---|---|
| `index.html` | A tela de acompanhamento |
| `entrar.html` | O login com a conta Microsoft |

**Como funciona:** a tela chama um fluxo do Power Automate, que confere a sessão, busca os indicadores no modelo do painel e lê e grava na lista de comentários do SharePoint. O gestor vê as OS em que o e-mail dele está na CTT. A Performance vê todas.

**Regras deste repositório**
- Ele é público, porque o GitHub Pages precisa disso. Não coloque aqui dados, endereços de fluxo, chaves ou senhas. O endereço do fluxo chega pela medida do Power BI.
- Não ligue runners próprios a este repositório. Em repositório público, um pull request de fora poderia rodar código na máquina do runner.

**Para ver a tela sem login:** abra `index.html?demo`. Os dados são inventados e nada é gravado.

## Se o fluxo for refeito

O `entrar.html` só aceita o endereço do fluxo atual, comparado por um resumo SHA-256 (constante `FLUXO`). Se o fluxo ganhar outro endereço, atualize essa constante. O endereço em si nunca entra neste repositório.
