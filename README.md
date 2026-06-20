# Sonic.me — dump para preservação

Este repositório é um **dump estático, sem fins lucrativos**, do minigame gratuito **Sonic.me**
(criador de avatar do 35º aniversário do Sonic), originalmente publicado em
[sonic-me.com](https://sonic-me.com).

O objetivo é **exclusivamente a preservação de software**: manter acessível um conteúdo gratuito
e por tempo limitado, que pode sair do ar a qualquer momento. Não há qualquer intenção
comercial, monetização ou ganho financeiro envolvido.

## Sobre o conteúdo

- Todo o conteúdo (código, imagens, áudio, marcas e personagens) pertence à **SEGA** e/ou aos
  seus respectivos detentores de direitos.
- Sonic, Sonic the Hedgehog e logos relacionados são marcas registradas da **SEGA CORPORATION**.
- Este projeto **não** é afiliado, patrocinado nem endossado pela SEGA.
- A cópia foi modificada apenas para funcionar offline: as referências de arquivos foram
  apontadas para os assets locais e os scripts de analytics/tracking/cookies foram removidos.

## Como rodar localmente

Por usar ES Modules, não funciona abrindo o arquivo direto (`file://`). Sirva por HTTP:

```bash
python3 -m http.server 8000
```

Depois acesse: `http://localhost:8000/www.sonic-me.com/index.html`

(Na raiz, `index.html` redireciona automaticamente para o jogo.)

## Aviso / Takedown

Se você é detentor dos direitos e deseja que este material seja removido, **basta entrar em
contato** que farei a remoção imediatamente. Sem burocracia.

> If you are a rights holder and want this content taken down, just get in touch and I will
> remove it right away.
