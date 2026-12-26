# Complementos do Multitelas

Loja de complementos do app Multitelas. O app lê `index.json`, confere a assinatura
(`index.json.sig`, Ed25519) com a chave pública que ele traz e só instala pacotes cujo SHA-256 bate
com o índice.

Não edite estes arquivos à mão: eles são gerados por `node tools/addons.mjs pack` e
`node tools/addons.mjs index` no repositório do app, com a chave de assinatura (que nunca vem para
cá). Qualquer mudança no `index.json` sem nova assinatura faz o app recusar a loja inteira.

| Complemento     | Versão | O que faz                                              |
| --------------- | ------ | ------------------------------------------------------ |
| Lembretes       | 1.0.0  | Avisos com hora marcada, mesmo com o app na bandeja    |
| Vigia de contas | 1.0.0  | Avisa quando uma conta cai, trava ou fica sem internet |
