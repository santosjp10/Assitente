# Assistente Acadêmico

Aplicativo web (PWA) para o professor gerir disciplinas, cronogramas, prazos e avisos aos alunos.

**Acesse:** https://santosjp10.github.io/Assitente/

## Modo simples (padrão)

Pensado para quem quer o mínimo de passos:

1. Importar o plano da disciplina (planilha .xlsx ou .csv).
2. Responder quando começam as aulas e em que dia da semana elas acontecem.
3. Na tela inicial, tocar em **Enviar no WhatsApp** em cada aviso do dia e escolher o grupo da turma.

Em **Ajustes**: tamanho da letra, cores, importar outro plano, mudar datas, cópia de segurança e acesso ao modo completo. A **Ajuda do Claude** abre o Claude com o pedido já escrito (escrever um aviso ou tirar uma dúvida).

## Modo completo

- Cadastro de disciplinas, com plano de ensino, cronograma semanal, atividades, avaliações e prazos.
- Cálculo automático das datas das aulas a partir do início do semestre e dos dias das aulas.
- Avisos programados para o semestre: boas-vindas, véspera de aula, prova, prazo na véspera e no dia.
- Mensagens prontas e envio pelos links oficiais do WhatsApp, Telegram e Signal, com histórico.
- Importação e exportação em .xlsx, .csv e .json, diário em .html e calendário .ics com alarmes.
- Layout para celular e cinco padrões de cores: Natural, Futurista, Clássica, Minimalista e P&B.

## Instalação

- **Android (Chrome):** menu ⋮ → *Instalar app*.
- **iPhone (Safari):** Compartilhar → *Adicionar à Tela de Início*.
- **Computador (Chrome ou Edge):** ícone de instalar na barra de endereço.

Depois de instalado, funciona sem internet. Os dados ficam no próprio aparelho: use *Importar / Exportar → Tudo (.json)* para fazer cópias de segurança e levar os dados para outro aparelho.

## Arquivos

- `index.html`: o aplicativo inteiro (HTML, CSS e JavaScript).
- `manifest.json`, `sw.js`, `icons/`: instalação e uso offline.

Aberto dentro do Claude (como artefato), o mesmo `index.html` guarda os dados na conta e ativa o assistente Claude integrado.
