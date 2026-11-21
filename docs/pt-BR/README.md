# Modelo de tema para o 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · **[Português (Brasil)](README.md)** · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Este modelo de tema v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) permite personalizar toda a interface do [2FA](https://github.com/wuzf/2fa) 2.0.0 ou superior. Já vem pronto para instalar, com contas agrupadas ou em lista, busca, ordenação, filtro por serviço, cópia do código atual e do próximo, contagem regressiva, contadores HOTP com tratamento de erros, menus por conta, página **Gerenciar**, mensagens de status, versão e links do projeto. Oferece 15 idiomas, modos claro e escuro e navegação por teclado. O visual simples facilita a personalização.

## 1. Pré-requisitos

- [Node.js](https://nodejs.org/) 20 ou superior
- [git](https://git-scm.com/)

## 2. Crie seu repositório

No GitHub, selecione **Use this template → Create a new repository** ou clone o modelo.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

Em `LICENSE`, substitua o nome do titular em `Copyright (c) 2026 2FA Theme Contributors` pelo seu.

## 3. Instale as dependências

```sh
npm ci
```

## 4. Abra o ambiente de desenvolvimento

```sh
npm run dev
```

Abra <http://127.0.0.1:4201>. Se a porta estiver ocupada, use `PORT=4300 npm run dev`. O ambiente simula contas e relógio e apenas registra as chamadas, sem copiar ou salvar dados. Os textos do aplicativo principal aparecem só em inglês. Depois de ajustar o layout, teste em uma instância real na etapa 10.

Os links no topo ativam o modo escuro, o chinês e a visualização compacta. Também simulam carregamento, lista vazia, falha de leitura, sessão encerrada, login não confirmado, alterações offline pendentes, contas ocultas e HOTP a verificar. Você também pode acrescentar `?state=offline&scheme=dark&lang=zh-CN` à URL.

## 5. Estrutura e primeiros ajustes

| Caminho                 | Função                                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Comece aqui.** Manifesto com ID, nome, versão, autor, descrição, estilos e configurações.                           |
| `src/theme.js`          | Estrutura das páginas, cartões de conta, mensagens e eventos. Procure `Customise:`.                                   |
| `src/menu.js`           | Grupos, funções do aplicativo e ordem dos itens na página **Gerenciar**.                                              |
| `src/i18n.js`           | Textos do tema em 15 idiomas, chaves do aplicativo e alternativas em inglês.                                          |
| `src/hostAppearance.js` | Cores, cantos e fontes das caixas de diálogo, menus e avisos do aplicativo. Mantenha a consistência com `tokens.css`. |
| `src/styles/tokens.css` | Variáveis de cor, fonte e espaçamento dos modos claro e escuro.                                                       |
| `src/styles/theme.css`  | Layout e componentes.                                                                                                 |
| `dev/`                  | Ambiente de desenvolvimento excluído do pacote.                                                                       |
| `scripts/`              | Scripts de build, servidor de desenvolvimento, validação e testes.                                                    |
| `tests/`                | Testes.                                                                                                               |

1. Altere `id`, `name`, `author`, `description` em `theme.config.js` e defina `version` inicialmente como `0.1.0`. O `id` identifica a série do tema e deve permanecer igual após a publicação.
2. Troque `#/theme/my-2fa-theme/` por `#/theme/<id>/` em `src/theme.js` e atualize `name` em `package.json`.
3. Ajuste as cores nos dois arquivos (`src/styles/tokens.css` + `src/hostAppearance.js`). Um teste compara os valores.
4. Se trocar o prefixo `tpl-`, atualize o JS, o CSS e os testes juntos.

## 6. Regras para validar e usar o tema

- **Não calcule os códigos.** Mostre apenas `otp.current` / `otp.next` do snapshot. No mesmo clique, chame `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` sem `await` entre as chamadas. Devolva o ticket intacto, sem armazenar, clonar ou montar outro.
- Para adicionar, editar, excluir, importar, exportar, configurar, entrar e sair, abra os diálogos do aplicativo com `sdk.host.open()`. Não acesse `/api/` diretamente.
- **Não repita operações HOTP automaticamente.** Se o resultado for incerto ou exigir conferência, mostre o estado e deixe o usuário selecionar **Verificar contador** (`sdk.otp.reconcile()`).
- Empacote todas as dependências. Não carregue CDNs, fontes, imagens, CSS ou JS remotos. Só são permitidos JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 e TXT em `licenses/`. Exclua HTML, SVG e mapas de código-fonte.
- Os arquivos publicados são públicos. Não inclua chaves, tokens nem dados pessoais.
- Restrinja os estilos a `.tpl-theme` para preservar os diálogos do aplicativo. Use `:hover` apenas em `@media (hover: hover)` e adicione `:active` ao mesmo seletor em `@media (hover: none)`. Mantenha `[hidden] { display: none !important }` e um `:focus-visible` perceptível.
- Traduza os textos próprios para os 15 idiomas. Obtenha os nomes das funções do aplicativo com `sdk.i18n.t(key)`.
- Na v2 cada configuração tem um rótulo fixo. Combine chinês e inglês como em `"信息密度 / Density"`.
- Use apenas `#/theme/<id>/...`. Não registre Service Worker nem limpe caches. Para recarregar, use `sdk.lifecycle.requestReload()` em vez de `location.reload()`.
- Mostre a opção de login adequada quando a sessão estiver encerrada ou o login ainda não tiver sido confirmado. Não simule o estado real com dados de exemplo.

## 7. Testes

```sh
npm test
```

`npm test` executa cada arquivo de `tests/` em sequência, em processos separados com limites individuais de 512 MB e 180 segundos. Evite `node --test tests/`. Se uma comparação do DOM falhar, o Node imprime todo o grafo de objetos do happy-dom e pode esgotar a memória. Filtre por nome mantendo os mesmos limites com o comando abaixo.

```sh
npm test -- menu-order
```

Para executar um único arquivo, mantenha o limite de memória.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Compare elementos do DOM com `assert.ok(a === b)` e evite `assert.equal(a, b)`. Sem `HOST_ROOT`, os testes que exigem o projeto principal são ignorados (etapa 9). Confira a formatação com `npm run format:check` e ajuste com `npm run format`.

## 8. Geração do pacote

```sh
npm run build
```

O pacote, a soma de verificação e o manifesto são gerados em `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`, respectivamente. O build lista os arquivos e calcula tamanhos e hashes SHA-256 com base nos bytes reais. As mesmas fontes geram o mesmo ZIP. Todo o conteúdo de `src/` é incluído. Coloque fontes e imagens em `assets/` e suas licenças em `licenses/`. O arquivo `LICENSE` entra como `licenses/LICENSE.txt`.

## 9. Validação com o projeto principal

Clone o 2FA ao lado do modelo e instale as dependências.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Valide o pacote com o importador real do 2FA e execute os testes com o script do aplicativo.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Se passar, `test:host` exibe o ID do tema e `packageId` (hash do conteúdo).

## 10. Teste na sua instância

Na sua instância, abra **Aparência e temas → Importar tema** e selecione `dist/2fa-theme.zip`. Após instalar, veja a prévia com dados de exemplo (válida por cinco minutos), clique em **Aplicar aparência** e confira os itens abaixo.

- Larguras de 320 / 390 / 768 / 1440, modos claro e escuro, nomes longos e vários idiomas.
- Contas agrupadas e em lista, todas as ordenações, busca e filtro por serviço.
- Cópia dos códigos atual e seguinte, cópia de HOTP e verificação do contador.
- Menus das contas, todas as opções de **Gerenciar**, teclado e retorno do foco após fechar um diálogo.
- Salvar alterações, aviso de sincronização pendente offline, sair e entrar novamente.
- Se algo der errado, `https://your-domain/?safeMode=1` desativa o tema temporariamente.

## 11. Publicação

- **Catálogo próprio.** Em um repositório público do GitHub, coloque `catalog.json` na raiz da branch `main` e o pacote em `themes/<id>/2fa-theme.zip`. Gere o índice com `npm run catalog` do catálogo oficial. Para instalar, adicione `owner/repository` em **Aparência e temas → Catálogos de temas**.
- **Catálogo oficial da comunidade.** Siga o `CONTRIBUTING.md` de [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) e envie um PR com `2fa-theme.zip`, `theme.json`, `LICENSE` em `themes/<id>/`.

## 12. Atualização do tema

Mantenha o `id`, aumente `version` em `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), gere o pacote de novo e importe-o ou atualize o catálogo. O mesmo ID substitui a versão instalada. Preserve `key` e o tipo de cada configuração para manter as preferências. Adicionar `capabilities` interrompe as atualizações automáticas do tema.

## 13. Referências

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) descreve montagem, formato do pacote, snapshot e métodos do SDK, pontos de entrada do aplicativo e verificações antes da publicação.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) aborda instalação, catálogos, atualizações automáticas e modo de segurança.

## Licença

O modelo usa a licença [MIT](../../LICENSE). Coloque seu nome em `LICENSE` e guarde as licenças de fontes, imagens e demais recursos de terceiros em `licenses/`.
