# Meu Financeiro — PWA para Android

## O que está incluído
- Painel mensal com saldo, despesas, investimentos e orçamento por categoria.
- Lançamentos de despesas, receitas e aportes, com edição e exclusão.
- Orçamento mensal editável.
- Acompanhamento da meta de R$ 13.000 em aportes entre dezembro/2026 e dezembro/2027.
- Exportação e importação de backup JSON.
- Armazenamento local no navegador e funcionamento offline após a primeira abertura.

## Orçamento inicial de dezembro/2026
Salário líquido R$ 2.600; transporte R$ 0; alimentação R$ 100; faculdade R$ 600; celular R$ 30; investimentos R$ 1.000; relacionamento R$ 300; compras pessoais R$ 300; outros/reserva R$ 270.

## Como instalar no Android
A instalação PWA exige que os arquivos sejam servidos por HTTPS (ou localhost). Não basta abrir o `index.html` diretamente.

1. Publique o conteúdo desta pasta em uma hospedagem estática HTTPS de sua preferência (por exemplo, GitHub Pages ou Netlify).
2. Abra o endereço HTTPS no Chrome do Android.
3. No menu do navegador, escolha **Instalar app** ou **Adicionar à tela inicial**.
4. Abra pelo ícone Meu Financeiro.

## Privacidade e cuidados
Os dados financeiros ficam no armazenamento local do navegador/dispositivo. Não há integração com Mercado Pago, banco ou nuvem. Exportar backup regularmente é importante: limpar os dados do navegador, trocar de aparelho ou desinstalar pode remover os dados locais. O arquivo JSON exportado contém informações financeiras; guarde-o em local privado.

## Observação
O saldo do painel é calculado como salário mensal menos despesas e aportes registrados no mês selecionado. Registre os gastos efetivos; o orçamento planejado não é automaticamente considerado gasto. O cartão voucher não é somado ao salário, pois é um benefício separado.
