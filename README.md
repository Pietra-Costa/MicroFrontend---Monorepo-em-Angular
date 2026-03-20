# Microfrontend Exemplo (Angular 17 + Module Federation)

Este repositório demonstra um cenário real de microfrontend com Angular 17 usando Module Federation.

Objetivo do projeto:
- Host app em http://localhost:4200
- Remote app (MFE) em http://localhost:4300
- Navegação do host para o módulo remoto Profile em rota lazy

Stack principal:
- Angular 17
- @angular-architects/module-federation
- ngx-build-plus

## 1) Estrutura do projeto

Monorepo Angular com dois apps:

- projects/host-app
	- App container (casca principal)
	- Rota local em /
	- Carrega o módulo remoto Profile em /profile

- projects/mfe-app
	- Remote que expõe o módulo ProfileModule
	- Disponibiliza remoteEntry.js

Arquivos importantes:
- projects/host-app/webpack.config.js
- projects/mfe-app/webpack.config.js
- projects/host-app/src/app/app-routing.module.ts
- projects/mfe-app/src/app/profile/profile.module.ts
- angular.json

## 2) Como Module Federation está configurado aqui

### Host (consumer)

No host, o webpack aponta para o remoto em 4300:

- remotes: mfe-app -> mfeApp@http://localhost:4300/remoteEntry.js

No roteamento do host, o módulo remoto é carregado de forma lazy:

- Rota local: path '' -> HomeComponent
- Rota remota: path 'profile' -> loadRemoteModule(...)

Importante: neste projeto o carregamento dinâmico está com:

- type: 'module'
- remoteEntry: http://localhost:4300/remoteEntry.js
- exposedModule: ./ProfileModule

Isso é essencial para evitar erro com import.meta (explicado na seção de troubleshooting).

### Remote (provider)

No MFE:

- name: mfe-app
- exposes:
	- ./ProfileModule -> ./projects/mfe-app/src/app/profile/profile.module.ts

Dentro de ProfileModule, a rota filha está:

- path '' -> ProfileComponent

## 3) Pré-requisitos

- Node.js LTS (recomendado 18+)
- npm

## 4) Instalação

Na raiz do projeto:

1. npm install

## 5) Como iniciar o ambiente

Você pode iniciar de duas formas.

### Opção A: comando único (recomendado)

1. npm run run:all

Esse comando usa o mf-dev-server para subir host e remote.

### Opção B: subir manualmente (útil para debug)

Em terminais separados:

1. ng serve host-app -o
2. ng serve mfe-app

URLs esperadas:
- Host: http://localhost:4200
- Remote: http://localhost:4300
- Remote entry: http://localhost:4300/remoteEntry.js

## 6) Fluxo de navegação

No host existem botões para:
- / -> Home local
- /profile -> tela remota do MFE

Quando você entra em /profile:

1. O host baixa remoteEntry.js do MFE
2. Carrega o módulo exposto ./ProfileModule
3. Renderiza ProfileComponent

## 7) Troubleshooting real (erros que aconteceram e como resolver)

Esta seção foi escrita com base nos erros reais vistos durante o desenvolvimento.

### Erro 1

Mensagem:
- Failed to load resource: net::ERR_CONNECTION_REFUSED (remoteEntry.js)

Causa:
- Host tentando carregar o remoto em porta errada ou remoto não iniciado.

Correção aplicada:
- Ajustado remoteEntry para http://localhost:4300/remoteEntry.js
- Confirmado que mfe-app está configurado para porta 4300 em angular.json
- Garantido que o remote está rodando junto do host

Checklist rápido:
- Abra no navegador: http://localhost:4300/remoteEntry.js
- Se não abrir, o remote não subiu corretamente

### Erro 2

Mensagem:
- Uncaught SyntaxError: Cannot use 'import.meta' outside a module

Causa:
- O remoteEntry gerado está sendo tratado como módulo ES, mas estava sendo carregado como script tradicional.

Correção aplicada:
- No loadRemoteModule do host, usar type: 'module'

Exemplo (conceito):
- loadRemoteModule({ type: 'module', remoteEntry: 'http://localhost:4300/remoteEntry.js', exposedModule: './ProfileModule' })

### Erro 3

Mensagem:
- TypeError: Cannot read properties of undefined (reading 'init')
- TypeError: Cannot read properties of undefined (reading 'get')
- TypeError: Cannot read properties of undefined (reading 'ɵmod')

Causa provável:
- O container remoto não carregou corretamente por falha anterior (porta/tipo) ou o módulo exposto não foi resolvido.

Correção aplicada:
- Resolver primeiro os erros de carregamento do remoteEntry
- Confirmar exposedModule exatamente como ./ProfileModule
- Confirmar que ProfileModule existe e está exportado corretamente

Observação:
- Esses erros de init/get/ɵmod normalmente são efeito cascata após falha no carregamento inicial do remoto.

### Erro 4

Mensagem/sintoma:
- Botões/rota não funcionavam como esperado no host

Causa:
- Configuração de rotas inconsistentes (ex.: uso indevido de barra em path dentro de Routes em versões anteriores da configuração).

Correção aplicada:
- Home configurada diretamente em path ''
- Botão de home apontando para /
- Rota profile em path 'profile'

## 8) Configuração atual esperada (resumo)

Host:
- / -> Home local
- /profile -> carrega ProfileModule remoto

Remote:
- expõe ./ProfileModule
- serve em 4300

## 9) Comandos úteis

Na raiz do projeto:

- npm run run:all
- ng serve host-app
- ng serve mfe-app
- ng test
- ng build host-app
- ng build mfe-app

## 10) Dicas para evitar dor de cabeça com microfrontend

1. Sempre teste o remoteEntry.js direto no navegador.
2. Mantenha as portas fixas e documentadas.
3. Se usar remoteEntry ESM, carregue com type: 'module'.
4. Se quebrar /profile, valide primeiro rede (remoteEntry), depois exposedModule.
5. Evite mudar nome de remote sem alinhar host e remote ao mesmo tempo.

## 11) Passo a passo de debug quando /profile quebra

1. Verifique se host e remote estão rodando.
2. Abra http://localhost:4300/remoteEntry.js.
3. Confira no host se remoteEntry aponta para 4300.
4. Confira se loadRemoteModule usa type: 'module'.
5. Confira exposedModule: './ProfileModule'.
6. Confira se ProfileModule está em projects/mfe-app/src/app/profile/profile.module.ts.
7. Só depois investigue erros de Angular (ɵmod etc.).

## 12) Próximos aprendizados recomendados

- Compartilhar libs com controle fino no shared (singleton, strictVersion)
- Estratégias de fallback para remote indisponível
- Versionamento e contrato entre host e remotes
- Observabilidade para erros de carregamento de remotes

---

Se quiser, na próxima etapa eu também posso adicionar:
- Script de health-check que valida remoteEntry antes de abrir o host
- Página de erro amigável para quando o MFE estiver offline
- Um diagrama visual da arquitetura (host x remote x rotas)
