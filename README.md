# Rota Própria — Quiz

Landing page mobile-first com quiz diagnóstico para pessoas que desejam
construir uma renda própria antes de sair da CLT.

## O que está incluído

- Tela de abertura com ilustração original
- Quiz com 7 perguntas e avanço automático
- 4 diagnósticos possíveis
- Resultado imediato, sem formulário de nome ou e-mail
- Oferta integrada ao diagnóstico
- Demonstração interativa de Número, Rota e Plano
- FAQ, garantia e CTAs de compra
- Layout responsivo com prioridade para celular
- Imagens utilizadas na página dentro de `public/`

## Requisitos

- Node.js 22.13 ou superior
- npm

## Instalação

```bash
npm install
```

## Executar localmente

```bash
npm run dev
```

Depois, abra o endereço informado pelo terminal.

## Build

```bash
npm run build
```

## Onde editar a página

- Conteúdo, perguntas, pontuação e lógica: `app/page.tsx`
- Cores, layout e responsividade: `app/globals.css`
- Título e descrição da página: `app/layout.tsx`
- Imagens: `public/hero-route.png` e `public/bridge-transition.png`

## Conectar o checkout

Abra `app/page.tsx` e localize:

```ts
const CHECKOUT_URL = "";
```

Coloque a URL do checkout entre as aspas:

```ts
const CHECKOUT_URL = "https://seu-checkout.com";
```

Todos os botões de compra utilizam essa mesma constante. Os parâmetros UTM e
o diagnóstico são preservados ao enviar o visitante ao checkout.

## Rastreamento

A página já dispara estes eventos no `dataLayer`:

- `quiz_started`
- `quiz_completed`
- `diagnosis_viewed`
- `offer_viewed`
- `initiate_checkout`

Para utilizar Meta Pixel ou Google Tag Manager, adicione os scripts globais no
arquivo `app/layout.tsx`.

## Publicar no GitHub

1. Crie um repositório vazio no GitHub.
2. Extraia este ZIP.
3. Abra a pasta extraída no terminal.
4. Execute:

```bash
git init
git add .
git commit -m "Primeira versão do quiz Rota Própria"
git branch -M main
git remote add origin URL_DO_SEU_REPOSITORIO
git push -u origin main
```

Não envie a pasta `node_modules`. Ela já está ignorada pelo `.gitignore`.

## Observação

O produto é apresentado como ferramenta de planejamento. A página não promete
renda nem garante a saída da CLT.
