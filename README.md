# LeafDeliveryHub

Aplicativo Windows oficial do [Leaf Delivery](https://leafdelivery.com.br) para impressão automática de pedidos, alertas operacionais e PDV offline. Este repositório distribui somente o instalador; o código-fonte é privado.

## Download

**[Baixar o LeafDeliveryHub (versão mais recente)](https://github.com/ramosbezzu/leafdelivery-hub/releases/latest/download/LeafDeliveryHub-Setup.exe)**

Todas as versões ficam na página de [Releases](https://github.com/ramosbezzu/leafdelivery-hub/releases).

### Verificação de integridade (v1.9.4)

| Arquivo | SHA-256 |
| --- | --- |
| `LeafDeliveryHub-Setup-1.9.4.exe` | `bc80ff9851de2bd61bdbbb84826dac8a1085c4fecc5b3429af9208264a2a7460` |
| `LeafDeliveryHub.exe` (dentro do pacote) | `e8d826bc4b17aee13c073f677e588752e78afaac046f2e513d5bfbbc7959750a` |

Para conferir no PowerShell:

```powershell
Get-FileHash .\LeafDeliveryHub-Setup.exe -Algorithm SHA256
```

## O que o aplicativo faz

- Imprime a comanda da cozinha automaticamente assim que o pedido chega, direto no spooler do Windows.
- Toca alertas sonoros de novo pedido, mensagem de WhatsApp e atendimento, mesmo com a janela fechada.
- Mantém um PDV offline embutido: o caixa continua vendendo em dinheiro e cartão presencial durante uma queda de internet, e as vendas sincronizam quando a conexão volta.
- Fica na bandeja do Windows, perto do relógio, e inicia junto com o sistema.

## Requisitos

- Windows 10 22H2 ou Windows 11;
- .NET Framework 4.8.1;
- Microsoft Edge WebView2 Runtime (necessário para o PDV offline);
- driver da impressora térmica instalado e fila visível em `Configurações > Impressoras e scanners`;
- bobina térmica de 58 ou 80 mm;
- conta Leaf com acesso à loja.

O instalador não exige privilégio de administrador: a instalação é feita por usuário. O aplicativo não instala drivers de impressora; use o driver do fabricante.

## Instalação

1. Baixe o `LeafDeliveryHub-Setup.exe` pelo link acima.
2. Execute o instalador e conclua o assistente.
3. Abra o LeafDeliveryHub, informe o endereço da sua loja (por exemplo `https://sualoja.leafdelivery.com.br`) e conecte a conta pelo login do Leaf.
4. Selecione a fila da impressora, faça o teste de impressão e aprove a comanda no papel.
5. Pronto: a impressão automática e os alertas ficam ativos na bandeja do Windows.

## Impressoras compatíveis

Presets para KNUP KP-IM609, Epson TM-T20X/TM-T20II/TM-T88V/TM-T88VII, Elgin i9 Full/i8/i7 Plus, Bematech MP-4200 TH, Gertec G250/G250W, Sweda SI-300S/SI-2500, Control iD Print iD, Xprinter XP-Q200 e GoldenSky GS-T80E, além de fallback genérico ESC/POS em 58 e 80 mm.

## Segurança

- Login por OAuth (Authorization Code + PKCE); a senha nunca passa pelo aplicativo.
- Tokens protegidos por DPAPI no perfil do usuário do Windows.
- O token de impressão não tem permissão para alterar pedidos, pagamentos, caixa ou catálogo.
- Logs locais redigidos, sem token nem conteúdo de pedido.
- O dispositivo pode ser desconectado no próprio app ou revogado pelo painel da loja.

## Desinstalação

Use `Aplicativos instalados > LeafDeliveryHub > Desinstalar`. Os dados de diagnóstico ficam em `%LOCALAPPDATA%\Leaf\LeafDeliveryHub` e podem ser removidos manualmente depois.

## Suporte e licença

Suporte pelo canal oficial do Leaf Delivery. Software proprietário Leaf; a distribuição por este repositório destina-se apenas a clientes e parceiros do Leaf Delivery.
