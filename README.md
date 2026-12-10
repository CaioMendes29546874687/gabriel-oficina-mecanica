# Gabriel Oficina Mecânica

Painel web responsivo para gestão de clientes, veículos, orçamentos, peças e movimentações financeiras.

## Publicação
Site: https://caiomendes29546874687.github.io/gabriel-oficina-mecanica/

O GitHub Pages publica automaticamente após cada atualização na branch principal.

## Banco e autenticação
- Supabase project: `hqfubrvpfavggcykwflb` (região São Paulo).
- O frontend usa a chave pública **publishable** do projeto; nenhuma chave secreta/service-role é enviada ao navegador.
- Login por e-mail e senha, com criação de conta pelo formulário inicial.
- Clientes, veículos, peças, orçamentos, itens e movimentações financeiras são armazenados no Supabase.
- As tabelas possuem Row Level Security (RLS) e políticas por usuário autenticado.

## Funcionalidades no painel
- Login, criação de conta e saída segura.
- Dashboard com totais de clientes e orçamentos.
- Orçamento com peças, custo, acréscimo de 0%, 30% ou percentual personalizado.
- Mão de obra individual por serviço, desconto, validade e condição de pagamento.
- Cadastro de clientes, veículos durante a criação de orçamento e catálogo de peças.
- Histórico com atualização de status: aguardando aprovação, aprovado, em execução, concluído ou cancelado.
- Registro de entradas e despesas e cálculo do saldo das movimentações.
- Impressão pelo navegador para salvar orçamento em PDF.

## Primeiro acesso
1. Abra o site e selecione **Criar primeiro acesso**.
2. Cadastre o e-mail e uma senha com pelo menos 6 caracteres.
3. Se a confirmação de e-mail estiver habilitada no Supabase, confirme pelo link recebido.
4. Entre com o mesmo e-mail e senha.

## Observações importantes
- A chave publishable/anon é própria para uso público no frontend; a segurança dos dados depende das políticas RLS no banco.
- O cadastro de conta está habilitado no Supabase Auth. As políticas isolam os registros pelo usuário autenticado; a tela não cria permissões de funcionários.
- A integração de WhatsApp ainda não envia mensagens automaticamente. O PDF é gerado pela impressão do navegador.
- A consulta de preços da Loja Nova Distribuidora não é automática: o custo deve ser informado manualmente após cotação.
- O financeiro registra movimentações informadas manualmente. Ainda não é conciliação bancária nem apuração contábil.
- Antes de usar com dados reais, faça um teste de cadastro, login, orçamento e saída em celular e computador.
