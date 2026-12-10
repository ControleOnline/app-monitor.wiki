# app-monitor

Painel do **C3PO**, o monitor da Controle Online. É um fork do [app-community](https://github.com/ControleOnline/app-community) (React Native/Expo web) com as telas de gestão do monitor: empresas, usuários, configuração da empresa (banco do cliente, monitores, IAs, canais, política de alertas) e serviços com status.

## Instalação

- Build web (`expo export --platform web`) servido em `/admin` no mesmo host da API ([api-monitor](https://github.com/ControleOnline/api-monitor)), que responde em `/`.
- O código do upstream é mantido pelo remote `upstream` (`https://github.com/ControleOnline/app-community.git`).

## Configuração

- URL da API e domínio do app em `config/env.js`/`config/env.local.js`, como no app-community.

## Links

- Wiki principal relacionada: https://github.com/ControleOnline/app-community/wiki
- Origem do pedido: https://github.com/ControleOnline/monitor-service/issues/40
