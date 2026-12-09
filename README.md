## Teste de persistência

Para verificar a persistência das mensagens:

1. Inicie o servidor com `npm start`.
2. Acesse `http://localhost:3000/gravar-mensagem-correta` para registrar uma mensagem de exemplo.
3. Acesse `http://localhost:3000/mensagens` para consultar as mensagens armazenadas.
4. Encerre o servidor utilizando `Ctrl + C`.
5. Inicie novamente com `npm start`.
6. Consulte novamente `http://localhost:3000/mensagens`.

**Resultado esperado:** a mensagem registrada permanece armazenada no arquivo `data/mensagens.json`, mesmo após o encerramento e a reinicialização do servidor.
