# EDIÇÃO MAGNÉTICA

Editor de vídeo com IA do curso de edição da **Rayssa Academy**. As alunas usam junto com o Claude Code ou o Codex para editar vídeos falados para Reels, TikTok e YouTube: tirar erros e pausas, legendar, aplicar modelos de edição e exportar.

Este repositório guarda só as versões publicadas. Cada versão traz:

- `EDICAO-MAGNETICA.zip`: o programa completo, em Python legível, com os instaladores e as instruções da IA;
- `atualizacao.json`: a versão e o SHA-256 do zip, com assinatura digital (Ed25519).

## Como instalar

Quem comprou o curso recebe o guia de instalação. Em resumo: a aluna cola uma mensagem no Claude Code ou no Codex, a IA baixa o zip numa pasta temporária, lê o instalador, conta para ela o que ele faz e instala depois do sim dela.

## O que o instalador faz

- Mede o computador e para sem instalar nada se ele não atender aos requisitos.
- Baixa o `uv` (gerenciador de bibliotecas Python da Astral) da página oficial no GitHub, numa versão fixa, e confere o SHA-256.
- Copia o programa para `Edicao-Magnetica/programa`, na pasta pessoal, e instala as bibliotecas do PyPI pela lista travada em `app/uv.lock`.
- Copia as instruções da IA para a pasta de skills do Claude Code e do Codex.
- Baixa o modelo de voz Whisper (Hugging Face) e faz um teste com um vídeo curto gerado na hora.

Não usa `sudo` nem administrador, não muda configurações do sistema e não envia vídeos para fora do computador. Para remover: `bash instalar.sh --remover` no Mac ou `instalar.ps1 -Remover` no Windows. Nenhum vídeo é apagado.

## Atualizações

Só acontecem quando a aluna pede ("me atualize") e confirma. O programa baixa a versão nova daqui, confere o SHA-256 e a assinatura com a chave pública que já vem dentro dele, e testa antes de trocar. Se o teste falhar, volta para a versão anterior.

Várias versões podem sair no mesmo dia: cada melhoria pedida pelas alunas vira uma versão pequena.

## Licença

Para as alunas do curso usarem nos vídeos delas e de clientes. Não é permitido revender, redistribuir nem publicar o programa. As bibliotecas e recursos de terceiros, com as licenças de cada um, estão listados em `AVISOS-DE-TERCEIROS.md`, dentro do zip.

## Contato

suporte.rayssaacademy@gmail.com
