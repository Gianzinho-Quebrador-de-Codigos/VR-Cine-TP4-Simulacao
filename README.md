# VR Cine — simulação simples

Abra `VRCineSimulacao.sln` no Visual Studio e pressione **Ctrl+F5**. Requer .NET 10 e Razor Pages. O endereço é `http://localhost:5190`.

São cinco páginas, cada uma com seu próprio `.cshtml.cs`: Cinema, Conta, Pedido, Atendimento e Gerencia. O projeto mantém as 12 classes, com campos privados, construtores com parâmetros, propriedades e métodos curtos. `Program.cs` tem apenas a configuração básica do Razor Pages.

`DadosSimulacao.cs` prepara os objetos. Não há banco de dados, CSV, contas reais, senhas, e-mail, cobrança ou QR Code real. A simulação é compartilhada entre todos os visitantes enquanto o programa está aberto. Reiniciar o programa devolve os dados ao início.

## Entrega final

[Relatório final em PDF](docs/Entrega_Final/Gianlucca_Palma_PB_Entrega_Final.pdf) e [versão editável em Word](docs/Entrega_Final/Gianlucca_Palma_PB_Entrega_Final.docx), revisados em 01/12/2026. Descrevem exclusivamente a simulação entregue: requisitos, atores, casos de uso com passos numerados, mapeamento, classes, dicionário, sequências, métodos e evidências de execução.

Os [arquivos Mermaid dos diagramas](docs/Entrega_Final/Diagramas_Mermaid) acompanham a documentação para edição. Esta entrega documental preserva o código da simulação.
