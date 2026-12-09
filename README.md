# Gabriel Oficina Mecânica

Sistema web inicial para cadastro de clientes e veículos, montagem de orçamentos, catálogo local de peças e histórico.

## Executar
Abra `index.html` em um navegador moderno. Não precisa instalar dependências.

## Funcionalidades desta primeira versão
- Orçamento com dados do cliente e veículo.
- Peças com preço de custo e acréscimo opcional de 30% ou percentual personalizado.
- Mão de obra informada individualmente por serviço.
- Desconto, validade, condição de pagamento e observações.
- Impressão / salvar em PDF pelo navegador.
- Cadastro local de clientes, peças e histórico.

## Limitações importantes
Esta versão salva dados apenas no navegador e dispositivo utilizados (localStorage). Ainda não há login, banco de dados compartilhado, sincronização entre dispositivos ou integração automática com a Loja Nova. Os preços devem ser informados após a cotação real com o fornecedor.

## Próximas etapas
1. Validar o fluxo de orçamento no celular e computador.
2. Implementar backend e autenticação.
3. Sincronizar clientes, peças e orçamentos entre dispositivos.
4. Adicionar permissões de usuários e relatórios financeiros.
