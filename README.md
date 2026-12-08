# Convite de casamento — Amanda & Gabriel

Site do convite (landing page) do casamento de Amanda e Gabriel, em 08 de outubro de 2028, na Igreja do Santíssimo Sacramento — Condomínio Espiritual Uirapuru, Fortaleza (CE).

## O que tem

- **Abertura animada**: o desenho da igreja se forma traço a traço, os nomes se escrevem e a câmera entra pela porta até o convite. Tem botão "Pular abertura" e dá para rever pelo rodapé.
- **Home**: desenho da igreja, nomes, data, local e atalhos para confirmar presença e ver no mapa.
- **Programação**: contagem regressiva (dias, horas, minutos, segundos), horários do dia e botões para salvar na agenda (Google, Outlook e .ics).
- **Confirmação de presença**: nome, se vai, quantas pessoas e WhatsApp. Depois de enviar, mostra a resposta em verde (vai) ou vermelho (não vai).
- **Lista de presentes**: itens para a casa e "ajuda nas contas" via Pix, com a mensagem pronta para colar no comentário do Pix.
- **Mensagem**: formulário para os convidados escreverem aos noivos.

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | Conteúdo das seções |
| `style.css` | Visual (cores do enxoval no início do arquivo) |
| `script.js` | Contagem, formulários, presentes, agenda e a abertura animada |
| `igreja.png` / `igreja-light.png` | Desenho da igreja (bordô e versão clara para o modo escuro) |
| `logo.png` / `logo-light.png` | Monograma AG |

## Configurar

No início do `script.js`, no bloco `CONFIG`:

- `emailNoivo` — e-mail que recebe confirmações e mensagens (hoje é fictício)
- `pix` — chave Pix (hoje é fictícia)
- `formEndpoint` — endereço de um serviço de formulários (ex.: `https://formsubmit.co/ajax/SEU_EMAIL`). Enquanto estiver vazio, o envio é apenas simulado.
- `date` — data e horário do casamento

Na parte da abertura do `script.js`: `DRAW_MS` (duração do traçado) e `DOOR` (ponto da porta onde o zoom termina).

## Ver no computador

Abra o `index.html` no navegador, ou rode um servidor simples na pasta:

```bash
python3 -m http.server 8000
```

## Publicar no GitHub Pages

No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`. O site fica em `https://<usuario>.github.io/<repositorio>/`.
