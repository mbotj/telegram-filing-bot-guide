# Telegram Bot de registo · Guia de utilização

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · **Português** · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gerencie limites de relatórios, funcionários e pedidos por grupo. Visualize e publique relatórios, obtenha a confirmação do cliente e acompanhe a conclusão ou o cancelamento por ambas as partes. Os limites são apenas registros contábeis. Nenhum fundo é retido ou transferido.

[Página do produto](https://krgbot.com/intl/pt/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_pt) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos os bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/pt.md)

## Funcionalidades

- Defina o número do grupo, moeda, método de liquidação, limite e status de ativação. Verifique as quantidades usadas e disponíveis.
- Gerencie membros de grupo, administradores Telegram e permissões de relatórios por grupo.
- Insira cliente UID, valor, vencimento, representante do grupo, projeto e regras adicionais. Visualize antes de publicar.
- Acompanhe a confirmação do cliente, conclusão ou cancelamento por ambas as partes, recusa em cancelar e revisões mútuas de acordo com o status do pedido.
- Veja detalhes, filtre por status, revise estatísticas e exporte registros. O arquivamento preserva a história. Verifique a visualização antes de excluir.
- Nunca diminua o limite abaixo da quantidade em uso. Verifique os relatórios abertos e reconcilie o uso antes de redefinir.

## Guia de utilização

### 1. Operações diárias

Crie uma instância de registos pelo bot principal e entre com a respetiva chave. Funcionamento, Token e chaves são geridos no centro pessoal do bot principal; os acessos são separados. Adicione o bot como administrador, envie “公群报备”, escolha o grupo, verifique permissões e guarde; introduza o ID se não aparecer. Confira número, moeda, liquidação, ativação e capacidade. Autorize pessoal e administradores Telegram por grupo. Contas só de leitura não publicam nem configuram; todos respeitam o seu âmbito.

### 2. Mensagens e definições

UID do cliente obrigatório, nome de utilizador opcional. Indique montante, validade ou duração, parte do grupo, projeto e regras adicionais, como entrega e aceitação de design. Confira grupo, cliente, moeda, montante e prazo antes de publicar. Publicar não é confirmação do cliente. Acompanhe confirmação e conclusão ou cancelamento de ambas as partes nos detalhes. Conclusão, cancelamento, recusa e avaliações mútuas dependem do estado e identidade; uma ação unilateral não termina o processo.

### 3. Verificação e permissões

A capacidade regista utilização, sem custódia, garantia ou transferência. Não pode ficar abaixo da utilização; mantém o histórico. Filtre grupo e estado, veja detalhes, estatísticas e exporte. Arquivar mantém encomendas e estatísticas de montantes. Reposição segura: liste e resolva cada registo aberto, confira utilização zero e cálculos coerentes, depois pré-visualize e confirme. Não cancela em massa nem apaga utilização em curso. Eliminar retira das consultas normais, estatísticas e exportações, cancela pendentes e liberta capacidade. Auditoria e cópias mantêm-se; ações de mensagens antigas expiram. Confira a pré-visualização; eliminar configuração de grupo vazio difere de arquivar encomendas.

## Perguntas frequentes

### Posso fazer login com a chave para o bot tudo-em-um?

Use a própria chave de gerenciamento do bot de relatórios na página de login de relatórios dedicada.

### Como faço para conectar um grupo?

Adicione esse bot como administrador de grupo e abra relatórios de grupo público no grupo. Escolha o grupo nas configurações, verifique as permissões e salve. Insira o grupo ID se o grupo estiver ausente.

### Um nome de usuário do cliente pode substituir o UID?

Não. O cliente UID é obrigatório e o nome de usuário é opcional. Verifique a identidade, o valor, a moeda e a validade antes de publicar.

### Como faço para concluir ou cancelar um relatório?

Solicitar a conclusão ou cancelamento nos detalhes do pedido. Verifique as confirmações de ambas as partes de acordo com o status e as permissões do pedido. Iniciar o processo não confirma o acordo.
