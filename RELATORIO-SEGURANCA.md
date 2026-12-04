# Combustível por Perto 6.3 — Relatório de auditoria e cibersegurança

**Data:** 20/11/2026 · **Auditoria inicial:** versão 5.6, corrigida para 5.7 · **Reauditorias:** versões 5.13, 6.0, 6.1, 6.2 e **6.3** (actualização a enviar à equipa de IT)
**Âmbito:** servidor Node.js (`server.js`, `armazem.js`, `postos.js`), página web (`public/index.html`), scripts de administração, dependências e configuração.

## 1. Resumo

| Resultado | |
|---|---|
| Dependências (`npm audit`) | **0 vulnerabilidades** (express 5.3, jsonwebtoken 9.0, bcryptjs 2.4, cookie-parser 1.4, dotenv 16) |
| Teste de segurança automático | **137 de 137** verificações passaram (6.2) |
| Teste de integridade das confirmações | **67 de 67** verificações passaram (6.2) |
| Teste no navegador (XSS e CSP) | nenhum código injectado executou; nenhuma violação de CSP; mapa e QR Code funcionam com a CSP activa |
| Constatações corrigidas na auditoria inicial | **17** (nenhuma crítica; 6 de risco médio, 11 de risco baixo) |
| Reauditoria da 5.13 | sem constatações novas (ver secção 3-A) |
| Reauditoria da 6.0 (contas por email, primeiro acesso, visualizador, importação) | sem constatações novas (ver secção 3-B) |
| Reauditoria da 6.1 (filtros do Estado da Rede, editar, eliminar e pesquisar contas) | sem constatações novas (ver secção 3-C) |
| Reauditoria da 6.2 (criar posto, mensagens ao cliente) | 1 melhoria de integridade aplicada (ver secção 3-D) |
| Vulnerabilidades abertas conhecidas | **nenhuma** |

## 2. Método

1. **Revisão de código** de todas as rotas da API, da gestão de sessões, do controlo de acessos, da validação de dados e da página web.
2. **Testes automáticos** (`scripts/teste-seguranca.js`): cabeçalhos HTTP, exposição de ficheiros, sessões e cookies, falsificação de sessões, CSRF, matriz de acessos por perfil, injecção SQL e HTML, limites de tamanho, força bruta, enumeração de contas, ligações de tempo real, armazenamento de senhas, registo de auditoria e configuração HTTPS.
3. **Teste no navegador**: dados maliciosos gravados directamente na base, ou seja, sem passar pelas validações do servidor (`<img onerror>`, `<script>`) em nomes de contas, responsáveis, momentos, postos e auditoria. Percorreram-se todos os ecrãs, à procura de execução de código e de violações da CSP.
4. **Análise de dependências** com `npm audit`.

## 3. Constatações e correcções

| # | Constatação | Risco | Correcção na 5.7 |
|---|---|---|---|
| S1 | Sem Content-Security-Policy | Médio | CSP estrita: só recursos do próprio portal; o script da página é autorizado pelo seu hash SHA-256; sem `unsafe-inline` nem `unsafe-eval` nos scripts; `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'self'` |
| S2 | Mudar ou repor uma senha não terminava as sessões abertas | Médio | A sessão leva uma «versão» da senha: ao mudá-la, todas as sessões dessa conta terminam; quem mudou a própria senha recebe uma sessão nova |
| S3 | Força bruta limitada só por IP; contava entradas bem-sucedidas; memória sem limpeza | Médio | Bloqueio de 15 min após **5 senhas erradas por conta** ou **20 por IP**; só contam as falhas; limpeza periódica |
| S4 | Sem limite de ligações de tempo real (negação de serviço) | Médio | Máximo de 50 ligações por visitante e 5000 no total |
| S5 | Sem registo de auditoria das acções administrativas | Médio | Novo **registo de auditoria** (entradas, falhas, bloqueios, saídas, contas, perfis, senhas, confirmação da rede, alterações de dados, acções na consola), visível só ao admin; não se apaga pelo portal |
| S6 | Atrás do túnel ou do proxy, todos os visitantes pareciam ter o mesmo IP (os limites bloqueariam toda a gente) | Médio | `TRUST_PROXY=loopback`: confia no endereço do visitante só quando o proxy está na própria máquina; um cliente remoto não o consegue falsificar |
| S7 | Tempo de resposta revelava se uma conta existia | Baixo | Verificação contra um hash falso quando a conta não existe |
| S8 | Algoritmo da sessão (JWT) não fixado | Baixo | HS256 fixo na assinatura e na verificação (recusa `none` e outros) |
| S9 | Página carregava fontes do Google (privacidade e dependência externa) | Baixo | Removido; o portal usa as fontes do sistema |
| S10 | Atributo `onclick` na página | Baixo | Substituído por um gestor de eventos |
| S11 | Gravações do admin (lista de postos, configuração) sem validação; colecções antigas com escrita | Baixo | Validação estrita (campos permitidos, tamanhos, sem `<` `>`, coordenadas dentro de Angola); colecções antigas só de leitura |
| S12 | Nomes com HTML aceites (já eram mostrados de forma segura) | Baixo | Recusados no servidor, como defesa adicional |
| S13 | Senhas com mais de 72 bytes eram truncadas pelo bcrypt | Baixo | Limite de 10 a 72 caracteres |
| S14 | JSON mal formado devolvia erro 500 | Baixo | 400 ou 413, sem pormenores internos; rotas inexistentes da API devolvem 404 em JSON |
| S15 | Cookie sem prefixo `__Host-`; sem HSTS no servidor | Baixo | Em HTTPS: cookie `__Host-sessao` com `Secure`, e `Strict-Transport-Security` |
| S16 | Respostas da API podiam ficar em cache | Baixo | `Cache-Control: no-store` em toda a API |
| S17 | Sem limite geral de escritas | Baixo | 120 escritas por minuto por visitante (configurável: `LIMITE_ESCRITAS_MIN`) |

## 3-A. Reauditoria da versão 5.13

Entre a 5.7 e a 5.13, as alterações foram só na página de consulta:
- novos textos de abertura;
- nota de salvaguarda (discreta, por cima do QR Code) e caixas de dicas por cima de «Onde há combustível?»;
- caixas de dicas;
- mapa com Luanda, Benguela, Huambo e Huíla;
- QR Code no fim da página;
- «Loja de Conveniência»;
- remoção das designações COCO e COFO.

| Verificação | Resultado |
|---|---|
| Revisão do código alterado | os textos novos são fixos; os nomes de províncias e postos continuam a ser escapados; sem `eval`, sem atributos de evento em linha, sem recursos externos |
| `npm audit` | 0 vulnerabilidades |
| Teste de segurança automático | 92 de 92 |
| Teste de integridade | 62 de 62 |
| Teste no navegador com dados maliciosos (incluindo a nova pesquisa por província do mapa) | nenhum código executou; nenhuma violação de CSP |

**Manutenção:** existem versões principais mais recentes de `bcryptjs` (3.x) e de `dotenv` (18.x), sem vulnerabilidades conhecidas nas versões usadas. Actualizar numa manutenção futura, testando antes.

## 3-B. Reauditoria da versão 6.0 — contas por email e primeiro acesso

| Funcionalidade nova | Controlo verificado |
|---|---|
| Utilizador = email | Validação do formato; comparação sem distinção de maiúsculas; a mesma resposta para «email inexistente» e «senha errada» |
| Código de primeiro acesso | ≈50 bits aleatórios (`crypto.randomBytes`); guardado só como hash bcrypt; de uso único; expira ao fim de 30 dias; bloqueio após 5 códigos errados por conta (e 20 por IP); resposta igual para email inexistente, código errado e código expirado |
| Conta à espera do primeiro acesso | Não entra com nenhuma senha; a sua sessão não é aceite |
| «Repor acesso» pelo admin | A senha anterior deixa de funcionar e as sessões abertas terminam; o admin nunca conhece a senha da pessoa |
| Importação da folha «Perfis de Acesso» | Só o admin; nunca altera contas existentes; valida email, tipo, nome e posto; até 1000 linhas por pedido |
| Ficheiro de códigos (`copias/codigos-acesso-*.csv`) | Criado só com leitura do dono (permissões 600); deve ser apagado depois de entregues os códigos |
| Perfil Visualizador | Lê como o gestor; o servidor recusa as confirmações (403), mesmo por pedidos directos |
| Auditoria | Novos eventos: contas importadas, código gerado, primeiro acesso e primeiro acesso falhado; os códigos nunca são registados |

Resultados: **115 de 115** no teste de segurança, **62 de 62** no teste de integridade, **0** vulnerabilidades nas dependências, nenhum código injectado executou no navegador.

**Recomendações adicionais:**
- entregar cada código só à pessoa respectiva (pessoalmente ou por canal interno seguro) e apagar o ficheiro dos códigos depois;
- o ficheiro `perfis-acesso.csv` contém nomes e emails de colaboradores: tratá-lo como dados pessoais e não o publicar;
- numa fase seguinte, considerar o envio automático dos códigos por email institucional e a autenticação de dois factores para administradores.

## 3-C. Reauditoria da versão 6.1 — Estado da Rede e gestão de contas

| Funcionalidade nova | Controlo verificado |
|---|---|
| Filtro e segmentos do Estado da Rede | Só no navegador, sobre dados que o perfil já recebia; o cliente não tem acesso a este ecrã |
| Quadro geral com data, hora, responsável e tipo | O nome do responsável só chega a quem já o podia ver (gestor, visualizador e admin; o posto, só no seu posto) |
| Editar conta (email, nome, perfil, posto) | Só o admin; email validado e único; nome sem `<` `>`; o admin não muda o seu próprio perfil; nunca fica sem admin activo; a senha e o id mantêm-se; mudar o perfil ou o posto termina as sessões dessa conta |
| Eliminar conta | Só o admin; nunca a própria conta nem o último admin activo; a sessão da conta eliminada termina de imediato; fica no registo de auditoria |
| Pesquisa e agrupamento de contas | Só no navegador, sobre a lista que o admin já recebia |
| Auditoria | Novos eventos: conta editada (com os valores antes e depois) e conta eliminada |

Resultados: **130 de 130** no teste de segurança, **62 de 62** no teste de integridade, **0** vulnerabilidades nas dependências. Actualização a partir da 6.0 testada sobre uma base com as 113 contas: **contas idênticas antes e depois**.

## 3-D. Reauditoria da versão 6.2 — criar posto

| Funcionalidade | Controlo verificado |
|---|---|
| Criar posto novo | Só o admin; código único (letras, números, `-` ou `_`); nome, província e município obrigatórios e sem `<` `>`; coordenadas obrigatórias e dentro de Angola; registado na auditoria |
| Primeira gravação na lista de postos | Se a rede ainda usava a lista incluída no portal, ela é copiada para a base **na mesma transacção** em que o posto novo é gravado, para a rede nunca ficar reduzida a um posto |
| **Melhoria de integridade** | A arrumação das confirmações depois de mudar a lista de postos passou a ser feita 5 segundos depois da última mudança. Assim, uma substituição da lista em várias gravações seguidas (Gestão › lista de postos) já não apaga a meio as confirmações de postos que continuam na lista |
| Mensagens ao cliente | O cliente deixa de ver qualquer indicação de renovação ou reconfirmação automática; vê só a hora da última confirmação do posto |

Resultados: **137 de 137** no teste de segurança, **67 de 67** no teste de integridade (com 5 verificações novas sobre a criação de postos: as confirmações dos outros postos ficam exactamente iguais), **0** vulnerabilidades nas dependências.

## 3-E. Versão 6.3

Alterações só na página: o cliente deixa de ver qualquer data ou hora de confirmação (vê apenas o estado de cada combustível), e o Estado da Rede passa a filtrar por província e por nome do posto. Sem alterações no servidor nem nos dados. Testes repetidos: **137 de 137** (segurança) e **67 de 67** (integridade).

## 4. Controlos verificados

- **Sessões:** cookie `HttpOnly`, `SameSite=Strict` e `Secure` com `__Host-` em HTTPS, válido 12 h. Sessões alteradas, assinadas com outra chave, expiradas ou com `alg: none` são recusadas. Uma conta desactivada ou com o perfil alterado perde a sessão de imediato.
- **CSRF:** todas as escritas exigem um cabeçalho próprio do portal e cookie `SameSite=Strict`; pedidos de formulário são recusados.
- **Controlo de acessos:** 16 combinações de perfil e rota testadas: cliente, posto, gestor e admin só acedem ao que lhes cabe. As confirmações só se escrevem pela rota própria, com validação, nem mesmo pelo admin por outra via.
- **Injecção:** consultas SQL sempre parametrizadas; identificadores validados por expressão regular; nomes de tabelas de uma lista fechada. Tentativas de injecção SQL recusadas, e a base continua íntegra (`integrity_check`).
- **XSS:** todo o texto vindo de dados é escapado antes de ser mostrado. A CSP impede a execução de código, mesmo que um dia algo escape a essa protecção.
- **Ficheiros:** só a pasta `public/` é servida. `.env`, `dados/`, código do servidor, `package.json` e `node_modules` não se descarregam, incluindo tentativas com `../` codificado.
- **Senhas:** bcrypt com custo 12; nunca guardadas nem registadas em texto; ausentes das sessões, da lista de contas e do registo de auditoria.
- **Informação ao cliente:** o cliente nunca recebe «Indisponível» nem os nomes de quem confirmou; o histórico e a auditoria exigem conta.

## 5. Riscos residuais e recomendações para a equipa de IT

1. **HTTPS obrigatório em produção**, com `COOKIE_SECURE=true`. Sem ele, os telemóveis não dão a localização e o cookie não tem `Secure`.
2. **Proteger o ficheiro `.env`** (permissões 600), que contém a chave das sessões. Mudar `JWT_SECRET` termina todas as sessões.
3. **Base de dados e cópias:** o SQLite não está cifrado. Recomenda-se disco cifrado no servidor e cópias de segurança guardadas com acesso restrito: contêm hashes de senhas, nomes e o registo de auditoria.
4. **Limites em memória:** os contadores de tentativas e de ligações reiniciam quando o serviço reinicia. Para protecção adicional, pode aplicar-se limitação de pedidos também no Nginx ou IIS.
5. **Autenticação de dois factores** para o admin não está implementada. Recomenda-se para uma fase seguinte, ou acesso ao separador Gestão só a partir da rede interna.
6. **Retenção:** por requisito funcional, o histórico de confirmações guarda só as 5 últimas por posto e combustível. O registo de auditoria guarda as 20 000 acções mais recentes. Se a política da Pumangol exigir mais, ajusta-se.
7. **Endereço temporário da Cloudflare** (trycloudflare.com): só para testes. Em produção, usar o domínio da Pumangol.
8. **Actualizações:** correr `npm audit` periodicamente e aplicar as versões corrigidas das dependências.
9. **Senha da base `pumangolprd`:** foi partilhada durante o desenvolvimento das versões anteriores. Esta versão já não usa essa base, mas a senha deve ser alterada, se ainda não o foi.
10. **Integridade da informação ao cliente:** por decisão funcional, no arranque toda a rede aparece com «Disponibilidade confirmada». Recomenda-se que os postos façam a primeira confirmação logo no início; o cartão «Postos que não confirmaram manualmente» mostra quais faltam.

## 6. Como repetir os testes

```
node scripts/teste-seguranca.js      (ou dois cliques em «Teste de seguranca.bat»)
node scripts/teste-integridade.js    (ou «Teste de integridade.bat»)
npm audit --omit=dev
```

Os testes usam ficheiros de dados temporários e portas próprias (3997, 3998 e 3999); não tocam nos dados reais.
