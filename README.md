# Meu Financeiro 2.1

Aplicativo PWA de controle financeiro pessoal, com armazenamento local no dispositivo.

## Recursos
- Dashboard com saldo do orçamento, despesas, investimentos e indicadores.
- Lançamentos de receitas, despesas e aportes.
- Compras parceladas: gera as parcelas futuras automaticamente.
- Orçamento mensal por categoria.
- Contas recorrentes com vencimento e registro de pagamento.
- Acompanhamento de aportes e meta de R$ 13.000 até dezembro de 2027.
- Relatórios mensais, gráficos simples e exportação CSV.
- Patrimônio informado manualmente.
- Backup e restauração em JSON.
- Funciona offline após o primeiro acesso.

## Atualizar uma instalação existente no GitHub Pages
1. Faça um backup pelo app antigo em **Dados e ajustes > Exportar backup**.
2. No repositório GitHub, substitua os arquivos pelos arquivos desta versão (incluindo `index.html`, `sw.js`, manifest e ícones).
3. Faça commit das alterações e aguarde o GitHub Pages publicar.
4. Abra o endereço do app no celular com internet e atualize a página. Se o conteúdo antigo continuar aparecendo, feche o app completamente e abra novamente; o cache offline foi atualizado para v2.
5. Os dados existentes são mantidos porque a versão 2.0 continua usando a chave local `meuFinanceiro.v1` e acrescenta os novos campos sem remover os anteriores.

## Dados e privacidade
Os dados são salvos no `localStorage` do navegador. Não há login, sincronização em nuvem ou conexão automática com bancos/carteiras. O patrimônio é um valor manual. Faça backups periódicos e não publique arquivos de backup no repositório GitHub.

## Publicação
Envie o conteúdo desta pasta para a raiz do repositório GitHub e habilite **Settings > Pages > Deploy from a branch > main > /(root)**.


Versão 2.1: inclui cadastro de cartões, controle de faturas mensais, compras parceladas e acompanhamento das parcelas futuras. Os dados novos são armazenados junto ao estado local existente; a atualização mantém os lançamentos e orçamentos já salvos.
