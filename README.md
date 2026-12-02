# Amigo Secreto da Família

Sorteio de amigo secreto com restrições ("fulano não pode tirar ciclano") e envio do resultado pelo WhatsApp. No modo segredo, cada pessoa recebe um link curto com o próprio nome e só ela vê quem tirou.

Endereço: https://letsgodesigner-user.github.io/Amigo-secreto-natal/

## Como publicar

1. Crie um repositório público chamado `Amigo-secreto-natal`.
2. Envie os arquivos `index.html` e `og.png` para a raiz do repositório.
3. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Em um ou dois minutos a página fica no ar no endereço acima.

Se usar outro nome de repositório, troque `Amigo-secreto-natal` nas tags `og:url` e `og:image` do `index.html` (são elas que montam a prévia do link no WhatsApp).

## Observações

- A lista de participantes e o resultado do sorteio ficam salvos só no navegador de quem organiza. Nada vai para o servidor.
- O código no link embaralha o nome sorteado para quem só olha a mensagem, mas não é criptografia forte. Quem abrir o link vê o resultado.
